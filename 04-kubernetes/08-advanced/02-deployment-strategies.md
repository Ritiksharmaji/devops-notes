# Deployment strategies

> Part of **Advanced Kubernetes** (GeeksforGeeks Kubernetes tutorial, section 8). Notes are in my own words.

## The question

Version 1 runs and users are on it. How do you bring in version 2? Each strategy is a different trade between **downtime**, **cost** and **risk**.

| Strategy | Idea | Built in? |
|---|---|---|
| **Recreate** | Stop all old Pods, then start new ones | Yes, Deployment `strategy` |
| **Rolling update** | Replace Pods a few at a time | Yes, the default |
| **Blue/green** | Run both fully, switch all traffic at once | No: two Deployments and a Service switch |
| **Canary** | Send a small part of the traffic to the new version first | No: two Deployments, or a traffic-splitting tool |

A test client for this session. Each app below answers with its version.

```bash
kubectl create namespace adv-deploy
kubectl run client -n adv-deploy --image=busybox:1.37 --restart=Never --command -- sleep 3600
kubectl wait -n adv-deploy --for=condition=Ready pod/client --timeout=60s
```

## Recreate

```yaml
# file: recreate.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: report
spec:
  replicas: 2
  strategy:
    type: Recreate
  selector:
    matchLabels: {app: report}
  template:
    metadata:
      labels: {app: report}
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          env:
            - {name: VERSION, value: v1}
          command: ["sh", "-c", "echo report $VERSION > /usr/share/nginx/html/index.html; exec nginx -g 'daemon off;'"]
          resources:
            requests: {cpu: 20m, memory: 32Mi}
            limits: {memory: 64Mi}
```

```bash
kubectl apply -n adv-deploy -f recreate.yaml
kubectl rollout status -n adv-deploy deployment/report --timeout=80s
kubectl set env -n adv-deploy deployment/report VERSION=v2
kubectl rollout status -n adv-deploy deployment/report --timeout=80s
```

During the second rollout there is a gap with **no Pod at all**. Use it only when two versions must never run together: a volume that one Pod can mount, a license for one copy, or a schema change that breaks the old code.

## Rolling update

New Pods start, become **Ready**, and only then old Pods go away.

```yaml
# file: rolling.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 4
  minReadySeconds: 3           # a new Pod must stay Ready this long to count
  progressDeadlineSeconds: 60  # report failure if there is no progress (default 600)
  revisionHistoryLimit: 5      # old ReplicaSets kept for undo (default 10)
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1              # at most 1 extra Pod
      maxUnavailable: 0        # never below 4 available Pods
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          env:
            - {name: VERSION, value: v1}
          command: ["sh", "-c", "echo web $VERSION > /usr/share/nginx/html/index.html; exec nginx -g 'daemon off;'"]
          ports:
            - {name: http, containerPort: 80}
          readinessProbe:
            httpGet: {path: /, port: http}
            periodSeconds: 2
          resources:
            requests: {cpu: 20m, memory: 32Mi}
            limits: {memory: 64Mi}
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: {app: web}
  ports:
    - {port: 80, targetPort: http}
```

```bash
kubectl apply -n adv-deploy -f rolling.yaml
kubectl rollout status -n adv-deploy deployment/web --timeout=80s
kubectl exec -n adv-deploy client -- wget -qO- http://web
```

```bash
kubectl set env -n adv-deploy deployment/web VERSION=v2
kubectl rollout status -n adv-deploy deployment/web --timeout=80s
kubectl exec -n adv-deploy client -- wget -qO- http://web
kubectl rollout history -n adv-deploy deployment/web
```

**The two numbers.** Both default to **25%**. `maxSurge` rounds **up**, `maxUnavailable` rounds **down**.

| Replicas | Settings | Fewest available | Most Pods in total |
|---|---|---|---|
| 4 | default 25% / 25% | 3 | 5 |
| 10 | default 25% / 25% | 8 | 13 |
| 4 | surge 1, unavailable 0 | 4 | 5 |
| 4 | surge 0, unavailable 1 | 3 | 4 (needs no spare room) |

They can't both be 0, because then nothing could move.

### A bad release stops itself

The new image does not exist, so the new Pod never becomes Ready, and the old Pods keep serving.

```bash
kubectl set image -n adv-deploy deployment/web web=nginx:1.29-no-such-tag
kubectl rollout status -n adv-deploy deployment/web --timeout=15s || true
kubectl get pods -n adv-deploy -l app=web
kubectl exec -n adv-deploy client -- wget -qO- http://web
```

Four Pods still run and the page still says `web v2`. Go back:

```bash
kubectl rollout undo -n adv-deploy deployment/web
kubectl rollout status -n adv-deploy deployment/web --timeout=80s
```

Kubernetes stops a bad rollout, but it does **not** undo it for you. And this safety needs a **readiness probe**: without one, a Pod counts as Ready as soon as its container starts.

## Blue/green

Two full copies run. The Service selector decides which one is live.

```text
            Service shop  (selector: app=shop, slot=blue)
                 |
   users ------->+--> blue  (v1)   live
                      green (v2)   running, tested through Service shop-preview
```

```yaml
# file: bluegreen.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-blue
spec:
  replicas: 2
  selector:
    matchLabels: {app: shop, slot: blue}
  template:
    metadata:
      labels: {app: shop, slot: blue}
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          command: ["sh", "-c", "echo shop v1 blue > /usr/share/nginx/html/index.html; exec nginx -g 'daemon off;'"]
          readinessProbe:
            httpGet: {path: /, port: 80}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-green
spec:
  replicas: 2
  selector:
    matchLabels: {app: shop, slot: green}
  template:
    metadata:
      labels: {app: shop, slot: green}
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          command: ["sh", "-c", "echo shop v2 green > /usr/share/nginx/html/index.html; exec nginx -g 'daemon off;'"]
          readinessProbe:
            httpGet: {path: /, port: 80}
---
apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  selector: {app: shop, slot: blue}     # the switch
  ports:
    - {port: 80}
---
apiVersion: v1
kind: Service
metadata:
  name: shop-preview
spec:
  selector: {app: shop, slot: green}    # for testers only
  ports:
    - {port: 80}
```

```bash
kubectl apply -n adv-deploy -f bluegreen.yaml
kubectl rollout status -n adv-deploy deployment/shop-blue --timeout=60s
kubectl rollout status -n adv-deploy deployment/shop-green --timeout=60s
kubectl exec -n adv-deploy client -- wget -qO- http://shop
kubectl exec -n adv-deploy client -- wget -qO- http://shop-preview
```

Green passed its tests, so switch. The loop waits until the change has reached the node's network rules.

```bash
kubectl patch service shop -n adv-deploy -p '{"spec":{"selector":{"app":"shop","slot":"green"}}}'
for i in $(seq 20); do
  kubectl exec -n adv-deploy client -- wget -qO- http://shop | grep green && break
  sleep 1
done
```

Rollback is the same command with `blue`, and it takes seconds because blue still runs. Delete blue only when you are sure. Connections that are already open can stay on blue for a while, so don't delete it right after the switch.

## Canary

A few users get the new version first. If errors stay low, give it more.

The simple way needs no extra tool: one Service selects **both** Deployments, and the **number of Pods** decides the share.

```yaml
# file: canary.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-stable
spec:
  replicas: 4
  selector:
    matchLabels: {app: api, track: stable}
  template:
    metadata:
      labels: {app: api, track: stable}
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          command: ["sh", "-c", "echo api v1 > /usr/share/nginx/html/index.html; exec nginx -g 'daemon off;'"]
          readinessProbe:
            httpGet: {path: /, port: 80}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-canary
spec:
  replicas: 1
  selector:
    matchLabels: {app: api, track: canary}
  template:
    metadata:
      labels: {app: api, track: canary}
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          command: ["sh", "-c", "echo api v2 > /usr/share/nginx/html/index.html; exec nginx -g 'daemon off;'"]
          readinessProbe:
            httpGet: {path: /, port: 80}
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: {app: api}      # no "track": both match
  ports:
    - {port: 80}
```

```bash
kubectl apply -n adv-deploy -f canary.yaml
kubectl rollout status -n adv-deploy deployment/api-stable --timeout=60s
kubectl rollout status -n adv-deploy deployment/api-canary --timeout=60s
kubectl exec -n adv-deploy client -- sh -c 'for i in $(seq 50); do wget -qO- http://api; done | sort | uniq -c'
```

About 1 in 5 answers is `api v2`; the exact count changes on each run. Then promote it step by step:

```bash
kubectl scale -n adv-deploy deployment/api-canary --replicas=4
kubectl rollout status -n adv-deploy deployment/api-canary --timeout=60s
kubectl scale -n adv-deploy deployment/api-stable --replicas=0
```

The limit: 1% of the traffic would need 100 Pods, and one user may see both versions. For real percentages, split at the HTTP layer. With the **Gateway API** (needs a gateway controller, and one Service per version):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: api
spec:
  parentRefs:
    - name: main-gateway
  rules:
    - backendRefs:
        - {name: api-stable, port: 80, weight: 95}
        - {name: api-canary, port: 80, weight: 5}
```

**Argo Rollouts** and **Flagger** automate the steps: raise the weight, read the metrics, go back if they are bad. Many old guides use the canary annotations of ingress-nginx; that project is retired, so don't start with it.

## Which one when

| | Downtime | Extra Pods | Rollback | Old and new together | Use for |
|---|---|---|---|---|---|
| Recreate | Yes | None | Slow: redeploy | No | Dev, single-writer apps |
| Rolling | No | A few | `rollout undo`, gradual | Yes | The normal choice |
| Blue/green | No | 100% more | Instant switch | Running yes, live no | Big releases, final checks in production |
| Canary | No | A few | Fast: canary to 0 | Yes | High traffic, risky changes, good metrics |

Two related words: **A/B testing** picks users by a rule (header, country) to compare a product idea, not to reduce risk. **Shadow** traffic copies real requests to the new version and throws its answers away.

## Common mistakes

- **No readiness probe.** A rolling update then replaces good Pods with broken ones.
- **Breaking database changes.** In every strategy except Recreate, old and new code share the database. Add the new column first, deploy, and remove the old one in a later release.
- **Using `latest`.** The Pod template does not change, so no rollout starts, and undo has nothing to return to.
- **Overlapping selectors.** Two Deployments must have different `matchLabels`. Only the Service may select both.
- **Undo versus Git.** After `kubectl rollout undo`, fix the file too, or the next `apply` brings the bad version back.

## Clean up

```bash
kubectl delete namespace adv-deploy
```

---

← [The Kubernetes API](01-kubernetes-api.md) | [Section overview](README.md) · [Quick view](notes.md) | [Static Pods](03-static-pods.md) →

# kubectl commands guide

> Part of **kubectl** (GeeksforGeeks Kubernetes tutorial, section 6). Notes are in my own words.

The commands of daily work, in the order you need them: **look, read logs, go inside, change**. All examples use this small app:

```yaml
# file: app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels: { app: web }
spec:
  replicas: 2
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web, tier: front }
    spec:
      containers:
        - name: nginx
          image: nginx:1.29-alpine
          ports:
            - { name: http, containerPort: 80 }
          readinessProbe:
            httpGet: { path: /, port: http }
          resources:
            requests: { cpu: 20m, memory: 32Mi }
            limits: { memory: 64Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: { app: web }
  ports:
    - { port: 80, targetPort: http }
```

```bash
kubectl create namespace guide
kubectl apply -n guide -f app.yaml
kubectl rollout status -n guide deployment/web --timeout=120s
```

## 1. get: what is there?

```bash
kubectl get pods -n guide -o wide
kubectl get deploy,rs,po,svc -n guide
kubectl get pods -n guide -l app=web,tier=front
kubectl get pods -n guide --show-labels
kubectl get pods -A --field-selector=status.phase!=Running
kubectl get pods -n guide --sort-by=.metadata.creationTimestamp
```

- `-l` filters by **label**, `--field-selector` by a few built-in fields, `-w` keeps watching.
- `kubectl get all` does **not** show all. ConfigMaps, Secrets, Ingresses and PVCs are missing.

How to read the Pod table:

| Column | Meaning |
|---|---|
| `READY 1/2` | 1 of 2 containers is ready |
| `STATUS` | A summary: `Running`, `Pending`, `CrashLoopBackOff` … |
| `RESTARTS 5 (2m ago)` | 5 restarts, the last one 2 minutes ago. Look at the logs |

## 2. describe and events: why?

`describe` shows one object for humans, with its **events** at the end. It is the first command when something does not start.

```bash
kubectl describe deployment web -n guide
kubectl events -n guide --types=Warning
kubectl events -n guide --for deployment/web
```

Events are kept only for a short time (1 hour by default), so look early.

## 3. logs: what does the app say?

```bash
POD=$(kubectl get pod -n guide -l app=web -o jsonpath='{.items[0].metadata.name}')
kubectl logs -n guide "$POD" --tail=5
kubectl logs -n guide deployment/web --since=10m --timestamps
kubectl logs -n guide -l app=web --prefix --tail=2
```

| Flag | Meaning |
|---|---|
| `-f` | Follow |
| `--previous` | Logs of the container **before the last restart**. The key flag for crashes |
| `-c NAME` | One container of the Pod |
| `--all-containers` | All of them |
| `--prefix` | Show which Pod wrote the line |

`logs deployment/web` reads only **one** Pod of the Deployment. Use `-l` for all of them.

## 4. exec and cp: go inside

```bash
kubectl exec -n guide deployment/web -- nginx -v
kubectl exec -n guide deployment/web -- sh -c 'env | grep SERVICE | head -3'
POD=$(kubectl get pod -n guide -l app=web -o jsonpath='{.items[0].metadata.name}')
kubectl cp -n guide "$POD":/etc/nginx/nginx.conf ./nginx.conf
wc -l nginx.conf
```

- Everything after `--` is the command in the container.
- For a shell: `kubectl exec -it -n guide deployment/web -- sh`.
- `cp` needs `tar` in the image.
- Changes made inside are **lost** with the Pod. Use `exec` to look, not to fix.

## 5. port-forward: open it on my laptop

```bash
kubectl port-forward -n guide service/web 8088:80 >/dev/null &
PF=$!
curl -s --retry 10 --retry-connrefused --retry-delay 1 http://localhost:8088 | grep '<title>'
kill $PF
```

`8088:80` means laptop port : remote port. It listens only on `localhost`, so it is a safe way to reach a database or an admin page. It connects to **one** Pod and stops when that Pod goes away. It is a debug tool, not a way to publish an app.

## 6. debug: when the image has no shell

Small images often have no shell and no `curl`. An **ephemeral container** adds tools to a running Pod, without a restart:

```bash
POD=$(kubectl get pod -n guide -l app=web -o jsonpath='{.items[0].metadata.name}')
kubectl debug -n guide "$POD" --image=busybox:1.37 --target=nginx -c tools -- \
  sh -c 'wget -qO- http://localhost | grep title; ps'
kubectl wait -n guide pod/"$POD" --timeout=60s \
  --for=jsonpath='{.status.ephemeralContainerStatuses[0].state.terminated.reason}'=Completed
kubectl logs -n guide "$POD" -c tools
```

`localhost` works because all containers of a Pod share the network. `--target=nginx` also shares the process list of that container. In real work you add `-it` and type commands yourself.

| Form | Use |
|---|---|
| `kubectl debug POD -it --image=busybox:1.37 --target=APP` | Look into a running Pod |
| `kubectl debug POD -it --copy-to=test --container=APP -- sh` | **Copy** of the Pod with another command; good when the app crashes at start |
| `kubectl debug node/NODE -it --image=busybox:1.37` | Look at a node; its files are under `/host` |

An ephemeral container can't be removed. It stays in the Pod's list until the Pod is deleted.

## 7. top: how much does it use?

```bash
# no-run  (needs metrics-server in the cluster)
kubectl top nodes
kubectl top pods -A --sort-by=memory
kubectl top pod -n guide --containers
```

## 8. Change things

```bash
kubectl scale -n guide deployment/web --replicas=3
kubectl set image -n guide deployment/web nginx=nginx:1.28-alpine
kubectl rollout status -n guide deployment/web --timeout=120s
kubectl rollout history -n guide deployment/web
kubectl rollout undo -n guide deployment/web
kubectl rollout status -n guide deployment/web --timeout=120s
kubectl rollout restart -n guide deployment/web
kubectl label deployment web -n guide owner=team-a
kubectl annotate deployment web -n guide note='practice only'
kubectl patch deployment web -n guide -p '{"spec":{"replicas":2}}'
```

`rollout restart` replaces all Pods slowly, for example after a ConfigMap change. For real systems, change the YAML in Git and use `kubectl apply` ([create vs apply](04-create-vs-apply.md)).

## 9. jsonpath: pick exact values

```bash
kubectl get pods -n guide -o jsonpath='{.items[*].metadata.name}{"\n"}'
kubectl get pods -n guide -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{" Ready="}{.status.conditions[?(@.type=="Ready")].status}{"\n"}{end}'
kubectl get pods -A -o jsonpath='{range .items[*].spec.containers[*]}{.image}{"\n"}{end}' | sort | uniq -c
```

| Piece | Meaning |
|---|---|
| `.items[*]` | Every element of a list |
| `[0]` | The first |
| `[?(@.type=="Ready")]` | Only elements that match |
| `{range …}…{end}` | Loop |
| `{"\n"}` | New line |
| `\.` | A dot inside a key: `{.data.tls\.crt}` |

Always use **single quotes** around it, so the shell does not touch `$` and `*`.

To read a Secret: `kubectl get secret NAME -o jsonpath='{.data.password}' | base64 -d`.

## 10. wait: for scripts

```bash
kubectl wait -n guide --for=condition=Available deployment/web --timeout=120s
kubectl wait -n guide --for=condition=Ready pod -l app=web --timeout=120s
```

Better than `sleep 30`: it ends as soon as it is ready, and fails if it never is.

## 11. Nodes

```bash
# no-run  (moves Pods away from a node)
kubectl cordon NODE                                              # no new Pods here
kubectl drain NODE --ignore-daemonsets --delete-emptydir-data    # move Pods away, before maintenance
kubectl uncordon NODE                                            # use it again
```

## Common mistakes

- Reading `logs` of the new container after a crash and seeing nothing. Use `--previous`.
- Forgetting `--` in `kubectl exec`, so the flags go to kubectl.
- `kubectl edit` in production. The change is in no file, and the next deploy removes it.
- Copying `kubectl get -o yaml` output into Git with `status`, `uid` and `resourceVersion` in it. Remove these.

## Clean up

```bash
kubectl delete namespace guide
```

---

← [What is kubectl?](01-what-is-kubectl.md) | [Section overview](README.md) · [Quick view](notes.md) | [kubectl delete](03-kubectl-delete.md) →

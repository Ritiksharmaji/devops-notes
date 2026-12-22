# Graceful shutdown and PodDisruptionBudgets (my addition)

> Part of **Advanced Kubernetes** (GeeksforGeeks Kubernetes tutorial, section 8). Notes are in my own words.

## Why this matters

Pods are stopped all the time: a new release, a scale-down, a node upgrade. Users should not notice. Two things are needed:

- **Graceful shutdown**: each Pod finishes its open requests before it exits.
- **PodDisruptionBudget (PDB)**: not too many Pods are taken away at the same time.

## What happens when a Pod is deleted

```text
                       delete
                         |
        +----------------+------------------+
        | on the node (kubelet)             | in the control plane, AT THE SAME TIME
        v                                   v
 1. preStop hook runs                 endpoint marked "not ready"
 2. SIGTERM to process 1              kube-proxy and ingress controllers
 3. app finishes its work             learn about it a bit later
 4. grace period over? SIGKILL
```

- The time limit is **`terminationGracePeriodSeconds`**, default **30**. The clock starts **before** the `preStop` hook, so hook + shutdown must fit in it.
- Native sidecars get SIGTERM only after the app containers have ended.

**The race.** Both sides run at the same time. If the app closes its port at once, some proxies still send requests to it for a moment, and users see `connection refused`. The fix looks strange but is standard: **wait a few seconds before you stop**.

## The recipe

1. A `preStop` sleep of about 5–10 seconds. The app still answers while the network learns.
2. The app catches **SIGTERM**: take no new connections, finish the open ones, close the database pool, exit.
3. A grace period longer than the sleep plus the slowest request.
4. A readiness probe and at least 2 replicas.

```yaml
# file: api.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-code
data:
  server.js: |
    const http = require('http');
    const server = http.createServer((req, res) => {
      if (req.url === '/readyz') return res.end('ok\n');
      setTimeout(() => res.end('answer\n'), 100);      // a request that takes some time
    });
    server.listen(3000, () => console.log('listening'));

    process.on('SIGTERM', () => {
      console.log('SIGTERM: finishing open requests');
      server.close(() => {                             // called when all connections are done
        console.log('bye');                            // close the database pool here
        process.exit(0);
      });
    });
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  strategy:
    rollingUpdate: {maxSurge: 1, maxUnavailable: 0}
  selector:
    matchLabels: {app: api}
  template:
    metadata:
      labels: {app: api}
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: api
          image: node:22-alpine
          command: ["node", "/app/server.js"]     # node is process 1 and gets the signal
          lifecycle:
            preStop:
              sleep: {seconds: 5}
          ports:
            - {name: http, containerPort: 3000}
          readinessProbe:
            httpGet: {path: /readyz, port: http}
            periodSeconds: 2
          volumeMounts:
            - {name: code, mountPath: /app}
          resources:
            requests: {cpu: 50m, memory: 64Mi}
            limits: {memory: 128Mi}
      volumes:
        - name: code
          configMap: {name: api-code}
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: {app: api}
  ports:
    - {port: 80, targetPort: http}
```

`preStop.sleep` is built in (stable since v1.34). Older guides use `exec: {command: ["sleep", "5"]}`, which fails in images without a `sleep` program.

### Prove it: a rollout under load

One client sends 150 requests while all Pods are replaced.

```bash
kubectl create namespace adv-stop
kubectl apply -n adv-stop -f api.yaml
kubectl run client -n adv-stop --image=busybox:1.37 --restart=Never --command -- sleep 3600
kubectl rollout status -n adv-stop deployment/api --timeout=80s
kubectl wait -n adv-stop --for=condition=Ready pod/client --timeout=60s
```

```bash
kubectl exec -n adv-stop client -- sh -c '
  ok=0; bad=0
  for i in $(seq 150); do
    if wget -q -T 5 -O /dev/null http://api/; then ok=$((ok+1)); else bad=$((bad+1)); fi
    sleep 0.1
  done
  echo "ok=$ok bad=$bad"' > result.txt &
LOAD=$!
kubectl rollout restart -n adv-stop deployment/api
kubectl rollout status -n adv-stop deployment/api --timeout=80s
wait $LOAD
cat result.txt
```

The goal is `bad=0`. As an experiment, remove the `lifecycle` block and the SIGTERM handler, and compare.

### Why does my app not get SIGTERM?

The signal goes to **process 1** of the container only.

| How the app starts | Process 1 | Gets SIGTERM? |
|---|---|---|
| `CMD ["node", "server.js"]` | node | Yes |
| `CMD node server.js` (shell form) | Often `sh` | May not reach node |
| `CMD ["npm", "start"]` | npm | Not reliable: npm and a shell stand in between |
| A start script | `sh` | Only if the last line is `exec node server.js` |

And process 1 has a special rule in Linux: without its **own handler**, SIGTERM is ignored. Then every stop takes the full 30 seconds and ends with SIGKILL (exit code 137). That is the sign to look for.

In Spring Boot, graceful shutdown is on by default since version 3.4; in older versions set `server.shutdown=graceful`. nginx stops gracefully on SIGQUIT, and its official image already asks for that signal with `STOPSIGNAL`.

## PodDisruptionBudget

There are two kinds of disruption:

| **Voluntary** (somebody decides) | **Involuntary** (it just happens) |
|---|---|
| `kubectl drain`, node upgrade, node autoscaler removes a node | Hardware failure, kernel crash, node out of memory |
| A PDB can **block** it | A PDB can't help. Use more replicas on different nodes |

A PDB says how many Pods must stay. Tools that respect it use the **Eviction API**, which asks "may I?" before deleting.

```yaml
# file: pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api
spec:
  minAvailable: 2          # or maxUnavailable: 1 (only one of the two)
  selector:
    matchLabels: {app: api}
```

```bash
kubectl apply -n adv-stop -f pdb.yaml
kubectl wait -n adv-stop --for=jsonpath='{.status.disruptionsAllowed}'=1 pdb/api --timeout=30s
kubectl get pdb -n adv-stop
```

3 healthy Pods, 2 must stay, so `ALLOWED DISRUPTIONS` is 1. Now ask to evict all three, one right after the other, as a node drain would do:

```bash
for POD in $(kubectl get pods -n adv-stop -l app=api -o jsonpath='{.items[*].metadata.name}'); do
  echo "{\"apiVersion\":\"policy/v1\",\"kind\":\"Eviction\",\"metadata\":{\"name\":\"$POD\",\"namespace\":\"adv-stop\"}}" > eviction.json
  kubectl create --raw /api/v1/namespaces/adv-stop/pods/$POD/eviction -f eviction.json || true
  echo
done
```

The first eviction is accepted. The next ones are refused with `Cannot evict pod as it would violate the pod's disruption budget.`, until the replacement Pod is Ready.

### Draining a node

```bash
# no-run  (needs a cluster with several nodes)
kubectl drain NODE_NAME --ignore-daemonsets --delete-emptydir-data   # cordon, then evict Pod by Pod
# ... upgrade or reboot the machine ...
kubectl uncordon NODE_NAME                                           # new Pods may come again
```

`drain` waits and tries again when a PDB says no.

### Good and bad budgets

| Setting | Effect |
|---|---|
| `maxUnavailable: 1` | Good default. Still right when you change `replicas` |
| `minAvailable: 50%` | Good for big Deployments. Percentages round **up** |
| `minAvailable` = `replicas`, or `maxUnavailable: 0` | **Nothing** may ever be evicted. The drain waits for ever |
| `minAvailable: 1` with 1 replica | The same problem |

If broken Pods (never Ready) block a drain, `unhealthyPodEvictionPolicy: AlwaysAllow` lets those be evicted anyway. The default, `IfHealthyBudget`, protects them while the app is below its budget.

A PDB does **not** limit `kubectl delete pod`, a Deployment rollout (use `maxUnavailable` there), or a scale-down.

## Common mistakes

- Handling SIGTERM but exiting at once with `process.exit(0)`. Open requests are cut.
- A `preStop` sleep that is as long as the grace period. The app then gets almost no time.
- Long jobs or WebSockets with the default 30 seconds. Raise the grace period, or let clients reconnect.
- One replica plus a PDB, and then wondering why the cluster upgrade hangs.
- `kubectl delete pod --force --grace-period=0` as a habit. It skips the shutdown, and for a StatefulSet it can lead to two Pods with one identity.
- All replicas on one node. Spread them; see [Scheduling](../03-scheduling/README.md).

## Clean up

```bash
kubectl delete namespace adv-stop
```

---

← [Autoscaling (my addition)](08-autoscaling.md) | [Section overview](README.md) · [Quick view](notes.md) | [Helm basics (my addition)](10-helm-basics.md) →

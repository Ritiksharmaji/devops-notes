# kubectl delete

> Part of **kubectl** (GeeksforGeeks Kubernetes tutorial, section 6). Notes are in my own words.

`kubectl delete` removes objects from the cluster. There is **no undo and no bin**. By default the command waits until the object is really gone.

## Ways to choose what to delete

| Form | Deletes |
|---|---|
| `kubectl delete pod web-1` | One object |
| `kubectl delete deploy/web svc/web` | Several types |
| `kubectl delete -f app.yaml` | Everything in the file. **Best habit** |
| `kubectl delete -k ./overlay` | Everything from a kustomization |
| `kubectl delete pods -l app=web` | By label |
| `kubectl delete pods --all -n test` | All Pods in one namespace |
| `kubectl delete namespace test` | The namespace **and everything in it** |

Three flags that protect you:

```bash
# no-run  (templates)
kubectl delete -f app.yaml --dry-run=server     # what would be deleted?
kubectl delete pods --all -n test --interactive # list, then ask me
kubectl delete -f app.yaml --ignore-not-found   # no error if already gone (scripts)
```

## Delete the owner, not the Pod

```yaml
# file: web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
        - name: nginx
          image: nginx:1.29-alpine
          resources:
            requests: { cpu: 20m, memory: 32Mi }
            limits: { memory: 64Mi }
```

```bash
kubectl create namespace del
kubectl apply -n del -f web.yaml
kubectl rollout status -n del deployment/web --timeout=120s
kubectl delete pods -n del -l app=web
kubectl rollout status -n del deployment/web --timeout=120s
kubectl get pods -n del
```

There are 2 Pods again, with new names. The ReplicaSet made them. To remove them for good, delete the **Deployment**, or scale it to 0.

## What happens when a Pod is deleted: grace period

```text
delete -> Pod marked "Terminating"  -> removed from Service endpoints   (at the same time as:)
       -> preStop hook, if any      -> SIGTERM to the main process
       -> wait up to terminationGracePeriodSeconds (default 30)
       -> still running? SIGKILL    -> Pod object removed
```

Your app should catch **SIGTERM**, finish open requests and exit. If it ignores the signal, every deploy takes 30 seconds longer and requests are cut.

| Command | Grace |
|---|---|
| `kubectl delete pod x` | The Pod's own value, default 30 s |
| `--grace-period=5` | 5 seconds |
| `--now` | 1 second |
| `--force` | The object is removed **at once**, with no check |

**Be careful with `--force`.** It removes the Pod only from the API. The process can still run on the node. With a StatefulSet database, two copies could then write to the same disk. Use it only when you know the node or process is really dead.

## Cascade: what happens to the children?

| `--cascade=` | Owner | Children (ReplicaSets, Pods) |
|---|---|---|
| `background` (default) | Deleted now | Cleaned up right after, by the garbage collector |
| `foreground` | Stays until the children are gone | Deleted first |
| `orphan` | Deleted now | **Stay**, without an owner |

```bash
kubectl delete deployment web -n del --cascade=orphan
kubectl get deploy,rs,pods -n del
```

The Deployment is gone, but the ReplicaSet and the Pods still run. Apply the same file again: the new Deployment **adopts** them, because the labels match.

```bash
kubectl apply -n del -f web.yaml
kubectl rollout status -n del deployment/web --timeout=120s
kubectl get deploy,rs,pods -n del
kubectl delete deployment web -n del --cascade=foreground
kubectl get deploy,rs,pods -n del
```

`orphan` is useful when you must recreate an owner, for example to change a field that can't be changed, without stopping the Pods.

## Stuck in "Terminating": finalizers

A **finalizer** is a note on an object that says: "don't remove me until some clean-up is done". A controller does the work and then deletes the note. If that controller is missing or broken, the object hangs forever.

We build such a case. No controller knows `example.com/hold`:

```yaml
# file: stuck.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: stuck
  finalizers:
    - example.com/hold
data:
  note: nobody removes this finalizer
```

```bash
kubectl apply -n del -f stuck.yaml
kubectl delete configmap stuck -n del --wait=false
kubectl get configmap stuck -n del -o jsonpath='{.metadata.deletionTimestamp}{" "}{.metadata.finalizers}{"\n"}'
```

It has a `deletionTimestamp`, but it is still there. Removing the finalizer by hand lets it go:

```bash
kubectl patch configmap stuck -n del --type=merge -p '{"metadata":{"finalizers":null}}'
kubectl wait -n del --for=delete configmap/stuck --timeout=30s
```

**This is the last step, not the first.** The finalizer was there for a reason: for example, to delete a cloud disk or a load balancer. Skip it, and you may keep paying for that disk. Find the controller first and repair it.

| Stuck object | Usual reason | Look at |
|---|---|---|
| Pod | Node is down, or the process ignores SIGTERM | `kubectl get nodes`, `kubectl describe pod` |
| PVC | Still used by a Pod (`kubernetes.io/pvc-protection`) | `kubectl describe pvc`: "Used By" |
| Namespace | Something inside can't be deleted, or an API service is down | `kubectl get ns NAME -o jsonpath='{.status.conditions}'` |
| Custom resource | Its operator was uninstalled first | Install the operator again, then delete |

For a stuck namespace, list what is left:

```bash
kubectl api-resources --verbs=list --namespaced -o name \
  | xargs -n 1 kubectl get -n del --ignore-not-found --show-kind --no-headers 2>/dev/null || true
```

## What is not deleted

- **PVCs of a StatefulSet** stay when you delete the StatefulSet. This protects your data. Delete them yourself.
- With a dynamic volume, deleting the **PVC** normally deletes the **disk** as well (`reclaimPolicy: Delete`). `Retain` keeps it.
- Deleting a namespace deletes its PVCs, so usually the data too.
- Deleting a CRD deletes **all** objects of that type in the whole cluster.

## Common mistakes

- `kubectl delete pod` to "stop" an app. The owner starts a new one.
- `kubectl delete ns` with the wrong context. Check `kubectl config current-context` first.
- Using `--force` because deleting is slow. Find out why the app ignores SIGTERM. Often the main process is `sh`, which does not pass the signal on: use `exec` in the script.
- Removing finalizers as a habit.

## Clean up

```bash
kubectl delete namespace del
```

---

← [kubectl commands](02-kubectl-commands.md) | [Section overview](README.md) · [Quick view](notes.md) | [create vs apply](04-create-vs-apply.md) →

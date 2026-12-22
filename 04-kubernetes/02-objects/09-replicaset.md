# ReplicaSet

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## What it is and why it exists

A **ReplicaSet** (`rs`) keeps a fixed number of equal Pods running. You say "3", and its controller compares again and again:

```text
        +-----------------------------+
        v                             |
  count Pods that match the selector  |
        |                             |
  fewer than 3?  -> create Pods       |
  more than 3?   -> delete Pods       |
        |                             |
        +-----------------------------+
```

This gives you two things a bare Pod does not have: **self-healing** and **scaling**.

You will almost never write one yourself. A [Deployment](11-deployments.md) creates ReplicaSets for you and adds updates and rollbacks. But when you debug a Deployment, you are looking at ReplicaSets, so you should know how they behave.

## The manifest

Three parts matter: **how many**, **which Pods are mine**, and **how to make a new one**.

```bash
kubectl create namespace obj-rs
```

```yaml
# file: rs.yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web
spec:
  replicas: 3                 # how many (default 1)
  selector:                   # which Pods are mine
    matchLabels:
      app: web
  template:                   # how to make a new one
    metadata:
      labels:
        app: web              # must match the selector
    spec:
      containers:
        - name: nginx
          image: nginx:1.28-alpine
          resources:
            requests: {cpu: 20m, memory: 32Mi}
```

```bash
kubectl apply -f rs.yaml -n obj-rs
kubectl wait --for=jsonpath='{.status.readyReplicas}'=3 rs/web -n obj-rs --timeout=80s
kubectl get rs,pods -n obj-rs
```

Output looks like this (example):

```text
NAME                  DESIRED   CURRENT   READY   AGE
replicaset.apps/web   3         3         3       12s

NAME            READY   STATUS    RESTARTS   AGE
pod/web-5xk2p   1/1     Running   0          12s
pod/web-9r7bd   1/1     Running   0          12s
pod/web-tq4hz   1/1     Running   0          12s
```

If the template labels don't match the selector, the API refuses the object.

## Self-healing

Delete a Pod, and a new one with a **new name and IP** takes its place:

```bash
POD=$(kubectl get pods -n obj-rs -l app=web -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD" -n obj-rs
kubectl wait --for=jsonpath='{.status.readyReplicas}'=3 rs/web -n obj-rs --timeout=80s
kubectl get pods -n obj-rs
```

Know who repairs what:

| Problem | Who acts | Result |
|---|---|---|
| The **process** in a container dies | kubelet | Restart in the **same** Pod |
| The **Pod** is deleted or evicted | ReplicaSet | A **new** Pod |
| The **node** dies | Control plane, then ReplicaSet | New Pods on other nodes, after some minutes |

## Scaling

```bash
kubectl scale rs/web --replicas=5 -n obj-rs
kubectl wait --for=jsonpath='{.status.readyReplicas}'=5 rs/web -n obj-rs --timeout=80s
kubectl scale rs/web --replicas=3 -n obj-rs
```

When it scales down, the controller picks Pods roughly in this order: Pods that are not running yet, then those on nodes that hold more copies, then the newest ones. Never depend on **which** Pod goes. An autoscaler (HPA) can also change the number for you.

## Ownership is only a label match

The Pods have a note about their owner:

```bash
kubectl get pods -n obj-rs -l app=web \
  -o jsonpath='{range .items[*]}{.metadata.name}{" <- "}{.metadata.ownerReferences[0].kind}/{.metadata.ownerReferences[0].name}{"\n"}{end}'
```

**Take a Pod out.** Change its label, and the ReplicaSet no longer counts it. It creates a new one, and the old Pod stays for you to study:

```bash
POD=$(kubectl get pods -n obj-rs -l app=web -o jsonpath='{.items[0].metadata.name}')
kubectl label pod "$POD" app=web-debug --overwrite -n obj-rs
kubectl wait --for=jsonpath='{.status.readyReplicas}'=3 rs/web -n obj-rs --timeout=80s
kubectl get pods -n obj-rs --show-labels          # 3 with app=web, 1 with app=web-debug
```

**Pods can be taken in, too.** If you create a bare Pod whose label matches, the ReplicaSet adopts it. If it already has enough, it **deletes** your Pod at once:

```bash
kubectl run stranger --image=nginx:1.28-alpine --labels=app=web -n obj-rs
kubectl wait --for=delete pod/stranger -n obj-rs --timeout=60s
```

So keep labels unique per app.

## The big limit: no updates

Change the image in the template:

```bash
kubectl set image rs/web nginx=nginx:1.29-alpine -n obj-rs
kubectl get pods -n obj-rs -l app=web \
  -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.containers[0].image}{"\n"}{end}'
```

The running Pods **still use 1.28**. A ReplicaSet uses the template only for **new** Pods. You would have to delete the old ones by hand. A Deployment does this for you, step by step.

## Delete

| Command | Pods |
|---|---|
| `kubectl delete rs web` | Deleted too |
| `kubectl delete rs web --cascade=orphan` | Stay, without an owner |

```bash
kubectl delete rs web --cascade=orphan -n obj-rs
kubectl get pods -n obj-rs -l app=web        # still there
```

A new ReplicaSet with the same selector would adopt them again.

## ReplicaSet and its relatives

| | Use it for |
|---|---|
| **Pod** | Tests only |
| **ReplicaSet** | Inside a Deployment |
| **Deployment** | Stateless apps: the normal choice |
| **DaemonSet** | One Pod per node |
| **StatefulSet** | Pods that need a fixed name and own disk |
| **Job** | Work that ends |

A ReplicaSet accepts only `restartPolicy: Always`, because its Pods should never end.

## Common mistakes

- Writing a ReplicaSet for an app, and later wondering why the new image isn't used.
- Scaling a ReplicaSet that belongs to a Deployment. The Deployment sets it back. Scale the **Deployment**.
- Deleting a Pod to "stop" the app. It comes back. Scale to 0 or delete the controller.
- One shared label such as `app: web` for two different apps in one namespace.

## Clean up

```bash
kubectl delete namespace obj-rs
```

---

← [Labels and selectors](08-labels-and-selectors.md) | [Section overview](README.md) · [Quick view](notes.md) | [ReplicationController (legacy) and how it differs from ReplicaSet](10-replicationcontroller.md) →

# ReplicationController (legacy) and how it differs from ReplicaSet

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## What it is

A **ReplicationController** (`rc`) is the first version of "keep N copies of this Pod running". It is **legacy**: ReplicaSet and Deployment took its place. The API still exists in current Kubernetes, so you may meet it in very old manifests, courses and interviews. **Don't use it for new work.**

```text
ReplicationController   ->   ReplicaSet          ->   Deployment
(first, v1)                  (better selectors)       (adds updates and rollback, uses ReplicaSets)
```

It works like a [ReplicaSet](09-replicaset.md): count the Pods that match the selector, create missing ones, delete extra ones.

## A short example, so you can read one

```bash
kubectl create namespace obj-rc
```

```yaml
# file: rc.yaml
apiVersion: v1                  # core group, not apps/v1
kind: ReplicationController
metadata:
  name: old-web
spec:
  replicas: 2
  selector:
    app: old-web                # a plain map: no matchLabels
  template:
    metadata:
      labels:
        app: old-web
    spec:
      containers:
        - name: nginx
          image: nginx:1.29-alpine
```

```bash
kubectl apply -f rc.yaml -n obj-rc
kubectl wait --for=jsonpath='{.status.readyReplicas}'=2 rc/old-web -n obj-rc --timeout=80s
kubectl get rc,pods -n obj-rc
```

It heals and scales, as expected:

```bash
kubectl delete pod -l app=old-web -n obj-rc
kubectl scale rc/old-web --replicas=3 -n obj-rc
kubectl wait --for=jsonpath='{.status.readyReplicas}'=3 rc/old-web -n obj-rc --timeout=80s
```

## The differences

| | ReplicationController | ReplicaSet |
|---|---|---|
| `apiVersion` | `v1` | `apps/v1` |
| Short name | `rc` | `rs` |
| Status | **Legacy** | Current |
| Selector | A plain map: `key: value` only | `matchLabels` **and** `matchExpressions` |
| Set-based selection (`In`, `NotIn`, `Exists`, `DoesNotExist`) | **No** | **Yes** |
| Selector left out | Allowed: copied from the template labels | Not allowed: you must write it |
| Used by Deployments | No | **Yes**, this is the main point |
| Rolling update | No | Not by itself; the Deployment does it |

The interview answer in one sentence: **both keep a number of Pods running, but a ReplicaSet supports set-based selectors and is what Deployments use; ReplicationController is the old one.**

The selector difference, side by side:

```yaml
# ReplicationController: only "equals"
selector:
  app: web
  env: prod
```

```yaml
# ReplicaSet: "equals" and more
selector:
  matchLabels:
    app: web
  matchExpressions:
    - {key: env, operator: In, values: [prod, staging]}
    - {key: canary, operator: DoesNotExist}
```

## How updates worked before

There was a command, `kubectl rolling-update`, that ran **on your laptop**: it created a second controller and moved Pods over one at a time. If your connection dropped, the update stopped halfway. Current kubectl no longer has this command. A Deployment does the same job **inside the cluster**, and it remembers old versions.

## Moving an old manifest to a Deployment

Four small changes:

1. `apiVersion: v1` → `apps/v1`
2. `kind: ReplicationController` → `Deployment`
3. Put the selector under `matchLabels`
4. Use a **new label value**, so the two controllers don't share Pods while both exist

```yaml
# file: deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.29-alpine
```

```bash
kubectl apply -f deployment.yaml -n obj-rc
kubectl rollout status deployment/web -n obj-rc --timeout=80s
# now point the Service selector to app=web, test, and then:
kubectl delete rc old-web -n obj-rc
kubectl get all -n obj-rc
```

## Common mistakes

- Copying an `rc` example from an old course into a new project.
- `kind: ReplicationController` with `apiVersion: apps/v1`: this kind does not exist there.
- Writing `matchLabels` in an `rc`. It is an unknown field for it.
- Mixing up the names: **replication** (copying a database) has nothing to do with this object.

## Clean up

```bash
kubectl delete namespace obj-rc
```

---

← [ReplicaSet](09-replicaset.md) | [Section overview](README.md) · [Quick view](notes.md) | [Deployments](11-deployments.md) →

# Priority classes and preemption (my addition)

> Part of **Scheduling** (GeeksforGeeks Kubernetes tutorial, section 3). Notes are in my own words.

## What it is and why it exists

When the cluster is full, who gets the place: the checkout API or a nightly report? Without priorities, all Pods are equal, and the checkout may have to wait.

A **PriorityClass** gives Pods a number. A higher number is more important. It has two effects:

1. **Queue**: waiting Pods with higher priority are tried first.
2. **Preemption**: if there is no room, the scheduler **evicts Pods with lower priority** to make room.

```text
node is full:  [report 100] [report 100] [api 100000]
new Pod:       checkout 100000, needs room
result:        [checkout]   [report 100] [api 100000]     one report was evicted
```

## Create classes

A PriorityClass is for the **whole cluster**, not for a namespace.

```yaml
# file: classes.yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: notes-low
value: 100
description: "Reports and other work that can wait."
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: notes-high
value: 100000
description: "Services that users need right now."
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: notes-high-polite
value: 100000
preemptionPolicy: Never            # goes first in the queue, but evicts nobody
description: "Important batch work."
```

```bash
kubectl apply -f classes.yaml
kubectl get priorityclass
```

| Field | Meaning |
|---|---|
| `value` | The number, up to 1,000,000,000 (one billion) for your own classes |
| `globalDefault: true` | Used for new Pods without a class. Only one class can have it. Otherwise the default is **0** |
| `preemptionPolicy` | `PreemptLowerPriority` (default) or `Never` |
| `description` | Tell your team when to use it |

Two classes are already there, for system Pods:

| Class | Value |
|---|---|
| `system-cluster-critical` | 2000000000 |
| `system-node-critical` | 2000001000 |

Don't use them for your apps. Names that start with `system-` are reserved.

## Preemption, live

Filling a node is different on each cluster, so we use a simpler shortage: **a host port**. Only one Pod per node can have port 18090.

```bash
kubectl create namespace sched-prio
kubectl wait --for=create serviceaccount/default -n sched-prio --timeout=30s
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl label node "$NODE" notes-demo=priority
```

```yaml
# file: report.yaml
apiVersion: v1
kind: Pod
metadata:
  name: report
spec:
  priorityClassName: notes-low
  terminationGracePeriodSeconds: 5
  nodeSelector: {notes-demo: priority}
  containers:
    - name: app
      image: nginx:1.29-alpine
      ports:
        - containerPort: 80
          hostPort: 18090
```

```yaml
# file: checkout.yaml
apiVersion: v1
kind: Pod
metadata:
  name: checkout
spec:
  priorityClassName: notes-high
  nodeSelector: {notes-demo: priority}
  containers:
    - name: app
      image: nginx:1.29-alpine
      ports:
        - containerPort: 80
          hostPort: 18090
```

```bash
kubectl apply -f report.yaml -n sched-prio
kubectl wait --for=condition=Ready pod/report -n sched-prio --timeout=80s
kubectl get pod report -n sched-prio -o jsonpath='{.spec.priority}{"\n"}'

kubectl apply -f checkout.yaml -n sched-prio
kubectl wait --for=condition=Ready pod/checkout -n sched-prio --timeout=80s
kubectl get pods -n sched-prio
kubectl get events -n sched-prio --field-selector reason=Preempted
```

`checkout` runs and `report` is gone. It was a bare Pod, so nobody creates it again. A Deployment would create a new one, and that would wait as `Pending`.

With the polite class, nothing is evicted, and the Pod waits:

```bash
sed -e 's/name: checkout/name: polite/' -e 's/notes-high/notes-high-polite/' checkout.yaml > polite.yaml
kubectl apply -f polite.yaml -n sched-prio
kubectl wait --for=condition=PodScheduled=false pod/polite -n sched-prio --timeout=60s
kubectl get pods -n sched-prio
```

(Here it could not evict `checkout` anyway, because their priority is the same. Only **lower** priority can be evicted.)

## In a Deployment

```yaml
# file: api.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 2
  selector:
    matchLabels: {app: api}
  template:
    metadata:
      labels: {app: api}
    spec:
      priorityClassName: notes-high        # in the Pod template
      containers:
        - name: api
          image: nginx:1.29-alpine
          resources:
            requests: {cpu: 20m, memory: 32Mi}
```

```bash
kubectl apply -f api.yaml -n sched-prio
kubectl rollout status deployment/api -n sched-prio --timeout=80s
```

If the class does not exist, the Pod is refused.

## Details that matter

- Evicted Pods get their normal **grace period**. So the new Pod may wait 30 seconds or more.
- **PodDisruptionBudgets are only a wish here.** The scheduler tries to respect them, but if there is no other way, it evicts anyway.
- It evicts only what is needed, and only on **one node**.
- While it waits, the new Pod shows the planned node in `status.nominatedNodeName`. It may still end up on another node.
- Changing or adding a class does not change Pods that already exist.

## Don't mix these up

| | Decides |
|---|---|
| **Priority** | Who is placed first, and who may be evicted **by the scheduler** |
| **Requests** | How much room a Pod needs |
| **QoS class** (`Guaranteed`, `Burstable`, `BestEffort`) | Set from requests and limits. Matters when a **node runs out of memory** |
| **PodDisruptionBudget** | How many Pods a **drain** may take at once |

## A simple plan for a team

| Class | Value | For |
|---|---|---|
| `critical` | 100000 | Checkout, login, payments |
| `standard` (`globalDefault`) | 10000 | Normal services |
| `batch` | 100 | Reports, CI jobs, dev Pods |

Three or four classes are enough. If everything is critical, nothing is.

**Protect it.** Anyone who may create Pods could choose the highest class and push others out. A ResourceQuota can limit a class per namespace:

```yaml
# file: quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: no-high-priority
spec:
  hard:
    pods: "0"
  scopeSelector:
    matchExpressions:
      - scopeName: PriorityClass
        operator: In
        values: [notes-high, notes-high-polite]
```

```bash
kubectl create namespace sched-prio-dev
kubectl wait --for=create serviceaccount/default -n sched-prio-dev --timeout=30s
kubectl apply -f quota.yaml -n sched-prio-dev
until kubectl get quota no-high-priority -n sched-prio-dev -o jsonpath='{.status.hard.pods}' | grep -q 0; do sleep 1; done
kubectl apply -f checkout.yaml -n sched-prio-dev || echo "refused, as planned"
```

## Common mistakes

- **`globalDefault: true` with a high value.** Then every forgotten Pod is important.
- **High priority for batch work.** One big Job can push out your web apps. Use a low class, or `preemptionPolicy: Never`.
- **Using priority instead of more nodes.** It only decides who loses.
- **`priorityClassName` at the wrong level.** It belongs to the Pod spec, not to the Deployment's `spec`.

## Clean up

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl label node "$NODE" notes-demo-
kubectl delete namespace sched-prio sched-prio-dev
kubectl delete priorityclass notes-low notes-high notes-high-polite
```

---

← [Topology spread constraints (my addition)](05-topology-spread.md) | [Section overview](README.md) · [Quick view](notes.md)

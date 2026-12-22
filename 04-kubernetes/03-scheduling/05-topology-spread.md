# Topology spread constraints (my addition)

> Part of **Scheduling** (GeeksforGeeks Kubernetes tutorial, section 3). Notes are in my own words.

## What it is and why it exists

You have 6 replicas and 3 zones. You want 2 + 2 + 2, not 5 + 1 + 0. If one zone fails, you then lose a third of the app and not almost all of it.

- Hard anti-affinity per zone allows only **one** per zone: 3 replicas, and no more.
- Soft anti-affinity is only a wish.
- **Topology spread constraints** say exactly: "the difference between the groups may be at most N".

## The four fields that matter

```yaml
topologySpreadConstraints:
  - maxSkew: 1                                  # allowed difference
    topologyKey: topology.kubernetes.io/zone    # what is a group
    whenUnsatisfiable: DoNotSchedule            # hard; ScheduleAnyway = soft
    labelSelector:                              # which Pods to count
      matchLabels: {app: web}
```

| Field | Meaning |
|---|---|
| **maxSkew** | Biggest allowed difference to the group with the **fewest** Pods. At least 1 |
| **topologyKey** | Node label that makes the groups (**domains**): zone, hostname … |
| **whenUnsatisfiable** | `DoNotSchedule` (default): the Pod waits. `ScheduleAnyway`: place it, but prefer the better group |
| **labelSelector** | The Pods that are counted. Normally the app's own label |

### How skew is calculated

**skew = Pods in this group (with the new one) − Pods in the smallest group**

Now: zone a has 2, zone b has 2, zone c has 1. `maxSkew: 1`. Where may the next Pod go?

| Put it in | Result | Skew | Allowed? |
|---|---|---|---|
| a | 3, 2, 1 | 3 − 1 = 2 | No |
| b | 2, 3, 1 | 3 − 1 = 2 | No |
| c | 2, 2, 2 | 2 − 2 = 0 | **Yes** |

## Example that runs on any cluster

Here the groups are the nodes. The constraint is in the Pod template of the Deployment.

```bash
kubectl create namespace sched-spread
```

```yaml
# file: web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 4
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: {app: web}
      containers:
        - name: nginx
          image: nginx:1.29-alpine
          resources:
            requests: {cpu: 10m, memory: 16Mi}
```

```bash
kubectl apply -f web.yaml -n sched-spread
kubectl rollout status deployment/web -n sched-spread --timeout=80s
kubectl get pods -n sched-spread -l app=web \
  -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort | uniq -c
```

The last command counts the Pods per node. On a one-node cluster, all 4 are on one line: with only one group, there is nothing to balance.

## See it with zones

Build a small cluster with kind, with one control plane and three workers in two made-up zones:

```yaml
# file: kind-zones.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
    labels: {topology.kubernetes.io/zone: zone-a}
  - role: worker
    labels: {topology.kubernetes.io/zone: zone-a}
  - role: worker
    labels: {topology.kubernetes.io/zone: zone-b}
```

```yaml
# file: zones.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop
spec:
  replicas: 4
  selector:
    matchLabels: {app: shop}
  template:
    metadata:
      labels: {app: shop}
    spec:
      topologySpreadConstraints:
        - maxSkew: 1                                    # zones: a hard rule
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels: {app: shop}
          matchLabelKeys: [pod-template-hash]           # count only this version
        - maxSkew: 1                                    # nodes: a wish
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: {app: shop}
      containers:
        - name: nginx
          image: nginx:1.29-alpine
```

```bash
# no-run  (needs Docker, kind and four nodes)
kind create cluster --name zones --config kind-zones.yaml
kubectl apply -f zones.yaml
kubectl rollout status deployment/shop
kubectl get pods -l app=shop -o wide        # 2 in zone-a, 2 in zone-b
kind delete cluster --name zones
```

Two constraints are combined with **AND**. "Zones hard, nodes soft" is a good default for production.

### Why `matchLabelKeys`?

During a rolling update, old and new Pods have the same `app` label, so both are counted. The new version may look balanced only because of old Pods, which then disappear. With `pod-template-hash`, each version is counted alone. The field is beta and on by default.

## More fields, when you need them

| Field | Use |
|---|---|
| `minDomains: 3` | Act as if there must be at least 3 groups. Only with `DoNotSchedule` |
| `nodeAffinityPolicy` | `Honor` (default): count only nodes that match the Pod's selector and node affinity |
| `nodeTaintsPolicy` | `Ignore` (default): also count nodes with taints the Pod does not tolerate. `Honor`: leave them out |

`minDomains` can be shown on one node. The smallest group counts as 0 as long as fewer groups exist than you asked for:

```yaml
# file: strict.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: strict
spec:
  replicas: 2
  selector:
    matchLabels: {app: strict}
  template:
    metadata:
      labels: {app: strict}
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          minDomains: 50                          # more nodes than we have
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels: {app: strict}
      containers:
        - name: nginx
          image: nginx:1.29-alpine
```

```bash
kubectl apply -f strict.yaml -n sched-spread
COUNT=$(kubectl get nodes --no-headers | wc -l)
kubectl scale deployment/strict --replicas=$((COUNT + 1)) -n sched-spread
until kubectl get events -n sched-spread --field-selector reason=FailedScheduling | grep -q "pod/strict"; do sleep 1; done
kubectl get pods -n sched-spread -l app=strict -o wide
```

Each node may hold only one Pod, so the extra one is `Pending`. With an autoscaler, this is how you make it add nodes.

## What you get without any setting

The scheduler has soft defaults for Pods that belong to a Service, ReplicaSet or StatefulSet: `maxSkew: 3` per node and `maxSkew: 5` per zone, both `ScheduleAnyway`. This is why replicas are usually spread a little, but not strictly.

## Limits

- It works **only when a Pod is placed**. Scaling down or a lost node can leave an uneven result. `kubectl rollout restart` or the **Descheduler** project balances it again.
- The scheduler knows only zones that have **at least one node** now.
- Nodes without the `topologyKey` label are skipped.

## Common mistakes

- **`labelSelector` doesn't match the Pod's own labels.** Then the new Pod isn't counted, and all Pods may land in one place.
- **`DoNotSchedule` on nodes with tainted nodes in the cluster.** A tainted node counts as an empty group with 0 Pods, so new Pods stay `Pending`. Set `nodeTaintsPolicy: Honor`.
- **Forgetting the requests.** A zone without free room blocks a hard rule.
- **Using only spread and no PodDisruptionBudget.** Spread protects from a failed zone, and a PDB from a drain that is too fast.

## Clean up

```bash
kubectl delete namespace sched-spread
```

---

← [Pod affinity and anti-affinity (my addition)](04-pod-affinity.md) | [Section overview](README.md) · [Quick view](notes.md) | [Priority classes and preemption (my addition)](06-priority-classes.md) →

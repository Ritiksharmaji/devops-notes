# Pod affinity and anti-affinity (my addition)

> Part of **Scheduling** (GeeksforGeeks Kubernetes tutorial, section 3). Notes are in my own words.

## What it is and why it exists

[Node affinity](03-node-affinity.md) looks at the labels of **nodes**. **Pod affinity** looks at the labels of **Pods that already run** there.

| | Says | Reason |
|---|---|---|
| **Pod affinity** | "Put me **near** these Pods" | Speed: the API next to its cache |
| **Pod anti-affinity** | "Keep me **away** from these Pods" | Safety: two replicas not on the same node |

## topologyKey: what does "near" mean?

"Near" can be the same node, zone or region. The **`topologyKey`** is the node label that decides it. Nodes with the same value are one group (a **domain**).

| `topologyKey` | "Near" means |
|---|---|
| `kubernetes.io/hostname` | The same node |
| `topology.kubernetes.io/zone` | The same zone |

```text
            zone a                    zone b
     +--------+--------+       +--------+--------+
     | node-1 | node-2 |       | node-3 | node-4 |
     | cache  |        |       |        |        |
     +--------+--------+       +--------+--------+

affinity to cache, key = hostname  -> node-1
affinity to cache, key = zone      -> node-1 or node-2
anti-affinity,     key = hostname  -> node-2, 3 or 4
anti-affinity,     key = zone      -> node-3 or node-4
```

Both kinds can be `required…` (hard) or `preferred…` (soft, with a weight), as in node affinity.

## Affinity: the API next to its cache

```bash
kubectl create namespace sched-pods
kubectl wait --for=create serviceaccount/default -n sched-pods --timeout=30s
```

```yaml
# file: cache.yaml
apiVersion: v1
kind: Pod
metadata:
  name: cache
  labels: {app: cache}
spec:
  containers:
    - name: redis
      image: redis:8-alpine
---
apiVersion: v1
kind: Pod
metadata:
  name: api
  labels: {app: api}
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels: {app: cache}              # near these Pods
          topologyKey: kubernetes.io/hostname      # near = same node
  containers:
    - name: api
      image: nginx:1.29-alpine
```

```bash
kubectl apply -f cache.yaml -n sched-pods
kubectl wait --for=condition=Ready pod/cache pod/api -n sched-pods --timeout=80s
kubectl get pods -n sched-pods -o wide            # both on the same NODE
```

The selector looks only in the **same namespace**. For others, add `namespaces: [shared]` or a `namespaceSelector`.

Is this really useful? Often not. If the node with the cache is full, a hard rule keeps the API `Pending`. Prefer the soft form, and often zone instead of node.

## Anti-affinity: replicas on different nodes

The Pods avoid Pods with **their own label**:

```yaml
# file: web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 1
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels: {app: web}
              topologyKey: kubernetes.io/hostname
      containers:
        - name: nginx
          image: nginx:1.29-alpine
```

```bash
kubectl apply -f web.yaml -n sched-pods
kubectl rollout status deployment/web -n sched-pods --timeout=80s
```

Now ask for **one replica more than there are nodes**. The last one has no place:

```bash
COUNT=$(kubectl get nodes --no-headers | wc -l)
kubectl scale deployment/web --replicas=$((COUNT + 1)) -n sched-pods
until kubectl get events -n sched-pods --field-selector reason=FailedScheduling | grep -q "pod/web"; do sleep 1; done
kubectl get pods -n sched-pods -l app=web -o wide
kubectl get events -n sched-pods --field-selector reason=FailedScheduling | tail -1
```

At least one Pod is `Pending`: the event speaks about **anti-affinity rules**.

### The rolling update trap

A hard rule can also block **updates**. With 3 replicas on 3 nodes, the rollout first wants to start a 4th Pod, and there is no free node. With the default settings and 3 replicas, no old Pod may stop before that. The rollout hangs.

Three ways out:

| Fix | Effect |
|---|---|
| Use `preferred…` | Best for most apps |
| `maxUnavailable: 1` | An old Pod goes first and makes room |
| `matchLabelKeys: [pod-template-hash]` | The rule counts only Pods of the **same version**. Stable since v1.33 |

### The soft form (what you usually want)

```yaml
# file: web-soft.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-soft
spec:
  replicas: 3
  selector:
    matchLabels: {app: web-soft}
  template:
    metadata:
      labels: {app: web-soft}
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:                     # one level deeper than in the hard form
                labelSelector:
                  matchLabels: {app: web-soft}
                topologyKey: kubernetes.io/hostname
      containers:
        - name: nginx
          image: nginx:1.29-alpine
```

```bash
kubectl apply -f web-soft.yaml -n sched-pods
kubectl rollout status deployment/web-soft -n sched-pods --timeout=80s
kubectl get pods -n sched-pods -l app=web-soft -o wide
```

All replicas run even on one node. With more nodes, they spread.

## Anti-affinity or topology spread?

| You want | Use |
|---|---|
| **At most one** per node, always (a database cluster) | Hard anti-affinity |
| An **even** number per node or zone | [Topology spread constraints](05-topology-spread.md) |
| Two different apps apart (a noisy batch job and the API) | Anti-affinity |

For simple "spread my replicas", topology spread is the newer and better tool.

## Good to know

- Allowed operators: `In`, `NotIn`, `Exists`, `DoesNotExist`.
- The rule is checked only when the Pod is placed. Running Pods don't move.
- Hard anti-affinity works **in both directions**: a new Pod is also kept away from a running Pod whose own hard rule excludes it.
- All nodes need the `topologyKey` label, or the result is strange.
- These rules cost the scheduler much work. The docs don't recommend them for clusters with more than several hundred nodes.

## Common mistakes

- **Hard anti-affinity with more replicas than nodes.**
- **Forgetting `podAffinityTerm`** in the soft form.
- **The selector doesn't match the Pod's own labels**, so replicas don't avoid each other.
- **Mixing up the two**: `podAffinity` brings together, `podAntiAffinity` keeps apart.

## Clean up

```bash
kubectl delete namespace sched-pods
```

---

← [Node affinity](03-node-affinity.md) | [Section overview](README.md) · [Quick view](notes.md) | [Topology spread constraints (my addition)](05-topology-spread.md) →

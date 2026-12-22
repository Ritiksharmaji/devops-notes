# Node affinity

> Part of **Scheduling** (GeeksforGeeks Kubernetes tutorial, section 3). Notes are in my own words.

## What it is and why it exists

**Node affinity** lets a Pod choose nodes by their labels, like `nodeSelector`, but with more words. `nodeSelector` can only say "this label must have this value". Node affinity can also say:

- "zone a **or** zone b",
- "**not** on spot machines",
- "**preferably** SSD, but anything will do".

| | `nodeSelector` | Node affinity |
|---|---|---|
| Logic | All labels must be equal | `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt` |
| Soft rules | No | **Yes**, with weights |
| OR | No | Yes |
| Easy to read | **Yes** | Longer |

If `nodeSelector` is enough, use it.

## The two types

The names are long, but each word has a meaning:

```text
required  DuringScheduling  IgnoredDuringExecution
preferred DuringScheduling  IgnoredDuringExecution
   |            |                    |
hard/soft   when placing      a later label change does not
            the Pod           move a running Pod
```

| Type | If no node matches |
|---|---|
| **`required…`** (hard) | The Pod stays `Pending` |
| **`preferred…`** (soft) | The Pod goes to another node |

There is no type that evicts running Pods. For that, use a `NoExecute` [taint](02-taints-and-tolerations.md).

## Hard rule

```bash
kubectl create namespace sched-node
kubectl wait --for=create serviceaccount/default -n sched-node --timeout=30s
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl label node "$NODE" example.com/disk=ssd example.com/generation=7
```

```yaml
# file: hard.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hard
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: example.com/disk
                operator: In
                values: [ssd, nvme]        # ssd OR nvme
              - key: example.com/spot
                operator: DoesNotExist     # AND not a spot node
  containers:
    - name: nginx
      image: nginx:1.29-alpine
```

```bash
kubectl apply -f hard.yaml -n sched-node
kubectl wait --for=condition=Ready pod/hard -n sched-node --timeout=80s
kubectl get pod hard -n sched-node -o wide
```

### AND and OR

| Place | Logic |
|---|---|
| Several `values` in one expression with `In` | OR |
| Several expressions in one `matchExpressions` | **AND** |
| Several entries in `nodeSelectorTerms` | **OR** |
| `nodeSelector` **and** node affinity in one Pod | AND |

One wrong dash turns an AND into an OR:

```yaml
nodeSelectorTerms:
  - matchExpressions:                               # term 1: ssd ...
      - {key: example.com/disk, operator: In, values: [ssd]}
  - matchExpressions:                               # ... OR term 2: zone a
      - {key: topology.kubernetes.io/zone, operator: In, values: [ap-south-1a]}
```

### Operators

| Operator | True when |
|---|---|
| `In` | The value is in the list |
| `NotIn` | It is not in the list. **Also true if the label is missing** |
| `Exists` | The label is there, any value |
| `DoesNotExist` | The label is not there |
| `Gt`, `Lt` | The label's number is greater / less. Write the value as one string: `values: ["5"]` |

`NotIn` and `DoesNotExist` keep Pods away from nodes. So there is no separate "node anti-affinity" field.

## Soft rule

Here nobody has the label `zone=mars`, but the Pod still runs:

```yaml
# file: soft.yaml
apiVersion: v1
kind: Pod
metadata:
  name: soft
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 80                       # 1 to 100
          preference:
            matchExpressions:
              - {key: example.com/zone, operator: In, values: [mars]}
        - weight: 20
          preference:
            matchExpressions:
              - {key: example.com/generation, operator: Gt, values: ["5"]}
  containers:
    - name: nginx
      image: nginx:1.29-alpine
```

```bash
kubectl apply -f soft.yaml -n sched-node
kubectl wait --for=condition=Ready pod/soft -n sched-node --timeout=80s
```

For each possible node, the scheduler adds the weights of all rules that match:

| Node | mars (80) | generation > 5 (20) | Extra points |
|---|---|---|---|
| A | No | Yes | 20 |
| B | Yes | No | 80 |
| C | No | No | 0 |

These points are then mixed with the other scores, such as free resources. So even weight 100 is a **wish**, not a promise.

The same wish as a hard rule waits forever:

```yaml
# file: mars.yaml
apiVersion: v1
kind: Pod
metadata:
  name: mars
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - {key: example.com/zone, operator: In, values: [mars]}
  containers:
    - name: nginx
      image: nginx:1.29-alpine
```

```bash
kubectl apply -f mars.yaml -n sched-node
kubectl wait --for=condition=PodScheduled=false pod/mars -n sched-node --timeout=60s
kubectl get pod mars -n sched-node -o jsonpath='{.status.conditions[?(@.type=="PodScheduled")].message}{"\n"}'
```

Give a node the label, and it starts:

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl label node "$NODE" example.com/zone=mars
kubectl wait --for=condition=Ready pod/mars -n sched-node --timeout=80s
```

## "Ignored during execution" in practice

Take the label away again. The running Pod stays:

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl label node "$NODE" example.com/zone-
kubectl get pod mars -n sched-node
```

But if it is replaced later (a rollout, a drain), the new Pod will be `Pending`. So a removed label is a problem that shows itself only later.

## A realistic mix

In a Deployment, the affinity goes into the Pod template: a hard rule for what the app **needs**, a soft rule for what is **nice**.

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
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:                  # the image exists for these CPUs
                  - {key: kubernetes.io/arch, operator: In, values: [amd64, arm64]}
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 50
              preference:
                matchExpressions:
                  - {key: example.com/disk, operator: In, values: [ssd]}
      containers:
        - name: api
          image: nginx:1.29-alpine
```

```bash
kubectl apply -f api.yaml -n sched-node
kubectl rollout status deployment/api -n sched-node --timeout=80s
```

## Safe labels

A kubelet can set some labels on its own node. If you use labels for **security** ("payment data only on these nodes"), use the prefix `node-restriction.kubernetes.io/`, for example `example.com.node-restriction.kubernetes.io/pci=true`. With the NodeRestriction admission plugin, a kubelet can't set these, so a hacked node can't attract such Pods.

## Common mistakes

- **A hard rule that only one node fulfils.** If it fails, the app is down. Prefer soft rules, or label several nodes.
- **`values: [5]` with `Gt`.** It must be a string.
- **Expecting affinity to keep others away.** Other Pods still come. That needs a taint.
- **Two entries in `nodeSelectorTerms`** when you meant AND.
- **Affinity at the wrong place** in a Deployment: it belongs under `spec.template.spec`.

## Clean up

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl label node "$NODE" example.com/disk- example.com/generation-
kubectl delete namespace sched-node
```

---

← [Taints and tolerations](02-taints-and-tolerations.md) | [Section overview](README.md) · [Quick view](notes.md) | [Pod affinity and anti-affinity (my addition)](04-pod-affinity.md) →

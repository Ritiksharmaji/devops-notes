# Taints and tolerations

> Part of **Scheduling** (GeeksforGeeks Kubernetes tutorial, section 3). Notes are in my own words.

## What it is and why it exists

With `nodeSelector`, a **Pod** chooses nodes. Sometimes you need the opposite: the **node** should refuse Pods.

- A **taint** is on a node: "keep out, unless you accept this".
- A **toleration** is on a Pod: "I accept this".

Think of a room with a "wet paint" sign. The sign keeps people out. Someone with work clothes may go in, but **nothing forces them** to go in. That is the most important point:

> **A toleration allows. It does not attract.**

Typical uses: control plane nodes, expensive GPU nodes, nodes reserved for one team, nodes that are sick.

## Syntax

```text
kubectl taint nodes NODE  key=value:Effect        add
kubectl taint nodes NODE  key=value:Effect-       remove (minus at the end)
```

The value is optional: `key:NoSchedule` works too.

### The three effects

| Effect | New Pods without toleration | Pods already running |
|---|---|---|
| **NoSchedule** | Not placed here | Stay |
| **PreferNoSchedule** | Avoided, but possible if there is no better node | Stay |
| **NoExecute** | Not placed here | **Evicted** |

## Try it

We mark a node, and we give it a label too, so the test Pod wants exactly this node.

```bash
kubectl create namespace sched-taints
kubectl wait --for=create serviceaccount/default -n sched-taints --timeout=30s
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl label node "$NODE" example.com/team=ml
kubectl taint nodes "$NODE" example.com/team=ml:NoSchedule
kubectl get node "$NODE" -o jsonpath='{.spec.taints}{"\n"}'
```

A Pod without toleration:

```yaml
# file: plain.yaml
apiVersion: v1
kind: Pod
metadata:
  name: plain
spec:
  nodeSelector:
    example.com/team: ml
  containers:
    - name: nginx
      image: nginx:1.29-alpine
```

```bash
kubectl apply -f plain.yaml -n sched-taints
kubectl wait --for=condition=PodScheduled=false pod/plain -n sched-taints --timeout=60s
kubectl get pod plain -n sched-taints -o jsonpath='{.status.conditions[?(@.type=="PodScheduled")].message}{"\n"}'
```

It stays `Pending`, and the message speaks about an **untolerated taint**. With a toleration it starts:

```yaml
# file: tolerant.yaml
apiVersion: v1
kind: Pod
metadata:
  name: tolerant
spec:
  nodeSelector:                    # brings it to the node
    example.com/team: ml
  tolerations:                     # lets it in
    - key: example.com/team
      operator: Equal
      value: ml
      effect: NoSchedule
  containers:
    - name: nginx
      image: nginx:1.29-alpine
```

```bash
kubectl apply -f tolerant.yaml -n sched-taints
kubectl wait --for=condition=Ready pod/tolerant -n sched-taints --timeout=80s
```

Remove the taint, and the first Pod starts as well:

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl taint nodes "$NODE" example.com/team=ml:NoSchedule-
kubectl wait --for=condition=Ready pod/plain -n sched-taints --timeout=80s
```

## How a toleration matches

| `operator` | Matches when |
|---|---|
| `Equal` (default) | Key, value and effect are the same |
| `Exists` | Key and effect are the same. Don't write a `value` |

Two shortcuts:

| Toleration | Tolerates |
|---|---|
| `key: x, operator: Exists`, no `effect` | All effects of the key `x` |
| Only `operator: Exists` | **Everything**. For node agents only |

**Several taints:** the Pod must tolerate **every** `NoSchedule` and `NoExecute` taint of the node. One that is missing is enough to keep it out.

(Newer versions also have the number operators `Gt` and `Lt`. They are alpha and off by default in v1.38.)

## Dedicated nodes need two things

You want: ML Pods **only** on ML nodes, and nobody else there.

| | Taint only | Label + affinity only | **Both** |
|---|---|---|---|
| Other Pods stay out | Yes | No | **Yes** |
| ML Pods stay on ML nodes | No, they may go elsewhere | Yes | **Yes** |

```yaml
# file: training.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: training
spec:
  replicas: 1
  selector:
    matchLabels: {app: training}
  template:
    metadata:
      labels: {app: training}
    spec:
      tolerations:
        - {key: example.com/team, operator: Equal, value: ml, effect: NoSchedule}
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - {key: example.com/team, operator: In, values: [ml]}
      containers:
        - name: app
          image: busybox:1.37
          command: ["sh", "-c", "echo training; exec sleep 3600"]
```

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl taint nodes "$NODE" example.com/team=ml:NoSchedule
kubectl apply -f training.yaml -n sched-taints
kubectl rollout status deployment/training -n sched-taints --timeout=80s
kubectl get pods -n sched-taints -o wide        # plain still runs: NoSchedule does not evict
```

A taint is not a security wall. Anyone who can create Pods can also write the toleration. If it matters, check it with an admission policy.

## NoExecute and tolerationSeconds

`NoExecute` also throws out running Pods.

| Pod | What happens |
|---|---|
| No toleration | Evicted at once |
| Toleration without a time | Stays |
| Toleration with `tolerationSeconds: 60` | Stays 60 seconds, then evicted |

```bash
# no-run  (on a one-node cluster this would also evict cluster DNS)
kubectl taint nodes NODE_NAME maintenance=true:NoExecute
kubectl taint nodes NODE_NAME maintenance=true:NoExecute-
```

To empty a node for an update, `kubectl drain` is better, because it respects PodDisruptionBudgets. A `NoExecute` taint does not.

## Taints that Kubernetes sets itself

When a node has a problem, the control plane adds a taint:

| Taint `node.kubernetes.io/…` | When | Effect |
|---|---|---|
| `not-ready` | The node is not Ready | NoExecute |
| `unreachable` | The node is silent | NoExecute |
| `memory-pressure`, `disk-pressure`, `pid-pressure` | Something is almost full | NoSchedule |
| `network-unavailable` | The network isn't set up | NoSchedule |
| `unschedulable` | `kubectl cordon` | NoSchedule |

Now look at any normal Pod. You will see tolerations you never wrote:

```bash
kubectl get pod plain -n sched-taints -o jsonpath='{range .spec.tolerations[*]}{.key}{"  "}{.effect}{"  "}{.tolerationSeconds}{"s\n"}{end}'
```

Output looks like this (example):

```text
node.kubernetes.io/not-ready  NoExecute  300s
node.kubernetes.io/unreachable  NoExecute  300s
```

So a Pod waits **5 minutes** on a lost node before it is replaced. For a stateless app you can make that shorter:

```yaml
tolerations:
  - {key: node.kubernetes.io/unreachable, operator: Exists, effect: NoExecute, tolerationSeconds: 30}
  - {key: node.kubernetes.io/not-ready, operator: Exists, effect: NoExecute, tolerationSeconds: 30}
```

Too short is risky: a small network problem then moves many Pods at once.

## The control plane taint

kubeadm puts `node-role.kubernetes.io/control-plane:NoSchedule` on control plane nodes, so your apps don't disturb the API server. The old key ended in `/master`; it is no longer used.

To let Pods run there, for example in a small lab with one kubeadm node:

```bash
# no-run  (only for a lab cluster)
kubectl taint nodes --all node-role.kubernetes.io/control-plane:NoSchedule-
```

kind and minikube do this for you when the cluster has one node.

## Taint or affinity?

| | Taint + toleration | Node affinity |
|---|---|---|
| Set on | Node (and Pod) | Pod |
| Says | "Stay away" | "I want to go there" |
| Works on Pods that know nothing about it | **Yes** | No |
| Can evict | Yes, `NoExecute` | No |

## Common mistakes

- Adding a toleration and expecting the Pod to go to that node. Add a selector or affinity too.
- A different `effect` in taint and toleration. Then it does not match.
- `operator: Exists` together with a `value`: refused.
- Tainting all nodes and forgetting DNS and other system Pods.
- `NoExecute` in production without thinking: running Pods go at once.
- Forgetting to remove the taint later. Look with `kubectl describe node NODE | grep -A3 Taints`.

## Clean up

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl taint nodes "$NODE" example.com/team=ml:NoSchedule-
kubectl label node "$NODE" example.com/team-
kubectl delete namespace sched-taints
```

---

← [The scheduler and manual scheduling](01-manual-scheduling.md) | [Section overview](README.md) · [Quick view](notes.md) | [Node affinity](03-node-affinity.md) →

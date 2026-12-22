# The scheduler and manual scheduling

> Part of **Scheduling** (GeeksforGeeks Kubernetes tutorial, section 3). Notes are in my own words.

## What scheduling is

**Scheduling** means choosing a node for a new Pod. The program that does it is **kube-scheduler**, on the control plane. It only chooses. The **kubelet** on that node then starts the containers.

```text
new Pod (nodeName empty)
   |
   v
1. FILTER   which nodes are possible?        5 nodes -> 3 nodes
   |            none left -> Pod stays Pending (or preemption, if it has priority)
   v
2. SCORE    which of them is best?           node-b: 82, node-d: 74, node-e: 51
   |            same score -> random
   v
3. BIND     write nodeName=node-b into the Pod
   |
   v
kubelet on node-b starts it
```

### Filter: hard rules

| Check | A node is out when |
|---|---|
| Resources | The Pod's **requests** don't fit in what is still free |
| Node selector, required affinity | The labels don't match |
| Taints | The Pod doesn't tolerate a `NoSchedule` taint |
| Cordon | The node is marked unschedulable |
| Host ports | The port is already used on the node |
| Volumes | The disk is in another zone, or the node has too many disks |
| Pod (anti-)affinity, topology spread | A hard rule would be broken |

### Score: soft wishes

By default the scheduler prefers nodes that have more free resources, a good balance of CPU and memory, the image already on disk, and few other copies of the same app. Your `preferred…` rules add points here.

Three facts that explain a lot:

- It uses **requests**, not the real usage. A Pod without requests looks like it needs nothing.
- It decides **once**. If a better node appears later, the Pod does not move.
- It takes Pods from a queue, and higher [priority](06-priority-classes.md) goes first.

## Watch it work

```bash
kubectl create namespace sched-manual
kubectl wait --for=create serviceaccount/default -n sched-manual --timeout=30s
kubectl run normal --image=nginx:1.29-alpine -n sched-manual
kubectl wait --for=condition=Ready pod/normal -n sched-manual --timeout=80s
kubectl get pod normal -n sched-manual -o jsonpath='{.spec.nodeName}{"\n"}'
kubectl get events -n sched-manual --field-selector reason=Scheduled
```

Now a Pod that fits nowhere:

```yaml
# file: huge.yaml
apiVersion: v1
kind: Pod
metadata:
  name: huge
spec:
  containers:
    - name: nginx
      image: nginx:1.29-alpine
      resources:
        requests:
          cpu: "1000"          # 1000 cores
```

```bash
kubectl apply -f huge.yaml -n sched-manual
kubectl wait --for=condition=PodScheduled=false pod/huge -n sched-manual --timeout=60s
kubectl get pod huge -n sched-manual -o jsonpath='{.status.conditions[?(@.type=="PodScheduled")].message}{"\n"}'
```

The message looks like this (example):

```text
0/3 nodes are available: 1 node(s) had untolerated taint(s), 2 Insufficient cpu. ...
```

Read it as a list: how many nodes failed, and **for which reason**. This one line solves most `Pending` problems.

## Ways to influence the choice

| Way | Strength | Use it when |
|---|---|---|
| Requests | – | Always |
| `nodeSelector` | Hard | "Only nodes with this label" |
| [Node affinity](03-node-affinity.md) | Hard or soft | The same, with more logic |
| [Taints and tolerations](02-taints-and-tolerations.md) | The **node** says no | Keep other Pods away |
| [Pod affinity / anti-affinity](04-pod-affinity.md) | Hard or soft | Near to, or away from, other Pods |
| [Topology spread](05-topology-spread.md) | Hard or soft | Even spread over nodes and zones |
| `nodeName` | Skips the scheduler | Almost never |

Start with nothing. The default is good. Add a rule only when you have a reason.

## nodeSelector: the simple way

The Pod goes only to nodes that have **all** the given labels.

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')      # any node; the last one in the list
kubectl label node "$NODE" example.com/disk=ssd
kubectl get nodes -L example.com/disk
```

```yaml
# file: ssd.yaml
apiVersion: v1
kind: Pod
metadata:
  name: needs-ssd
spec:
  nodeSelector:
    example.com/disk: ssd
  containers:
    - name: nginx
      image: nginx:1.29-alpine
```

```bash
kubectl apply -f ssd.yaml -n sched-manual
kubectl wait --for=condition=Ready pod/needs-ssd -n sched-manual --timeout=80s
kubectl get pod needs-ssd -n sched-manual -o wide
```

- If no node has the label, the Pod waits as `Pending`, and starts when a node gets it.
- If you remove the label later, the running Pod **stays**.

Labels that nodes usually have already:

| Label | Example |
|---|---|
| `kubernetes.io/hostname` | `worker-1` |
| `kubernetes.io/os`, `kubernetes.io/arch` | `linux`, `arm64` |
| `topology.kubernetes.io/zone`, `…/region` | `ap-south-1a` (set by cloud clusters) |
| `node.kubernetes.io/instance-type` | `m7g.large` (set by cloud clusters) |

## nodeName: real manual scheduling

`spec.nodeName` is the field that the scheduler normally fills in. If **you** fill it in, the scheduler ignores the Pod, and the kubelet of that node takes it directly.

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
cat > by-name.yaml <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: by-name
spec:
  nodeName: $NODE
  containers:
    - name: nginx
      image: nginx:1.29-alpine
EOF
kubectl apply -f by-name.yaml -n sched-manual
kubectl wait --for=condition=Ready pod/by-name -n sched-manual --timeout=80s
kubectl get events -n sched-manual --field-selector involvedObject.name=by-name
```

There is no `Scheduled` event, because no scheduler was involved.

What you lose:

| Problem | Result |
|---|---|
| The node does not exist | The Pod never runs, and may be deleted |
| Not enough resources | The Pod **fails** (`OutOfcpu`, `OutOfmemory`) and doesn't wait |
| Cordon and `NoSchedule` taints | Ignored |
| `nodeSelector` and affinity | Don't guide the choice any more |
| Node names in the cloud | Change all the time |

See the second one. The same huge Pod, but forced onto a node:

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
cat > forced.yaml <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: forced
spec:
  nodeName: $NODE
  containers:
    - name: nginx
      image: nginx:1.29-alpine
      resources:
        requests: {cpu: "1000"}
EOF
kubectl apply -f forced.yaml -n sched-manual
kubectl wait --for=jsonpath='{.status.phase}'=Failed pod/forced -n sched-manual --timeout=60s
kubectl get pod forced -n sched-manual -o jsonpath='{.status.reason}{"\n"}'
```

**When is `nodeName` right?** For your own scheduler, for a quick test on one exact node, or in a cluster whose scheduler is broken (a typical exam task). For "this Pod on that node", use `nodeSelector` with `kubernetes.io/hostname` instead: then all checks still happen.

## Moving a running Pod

You can't. `nodeName` can't be changed once it is set, and a Pod never moves. You **replace** it:

| Goal | Do |
|---|---|
| Move the Pods of one app | Change the rule in the Deployment. It rolls out new Pods |
| Empty a node | `kubectl drain`: see [Objects](../02-objects/README.md) |
| Spread again after adding nodes | `kubectl rollout restart deployment/NAME` |
| A single bare Pod | Export, change, delete, create |

## Good to know

- **`schedulerName`**: a cluster can run a second scheduler, and a Pod can choose it. If the name is wrong, the Pod stays `Pending` **without any event**.
- **`schedulingGates`**: a list in the Pod that says "don't schedule me yet". The status is `SchedulingGated` until a controller removes the gates. Queue systems use it.

## Pending: a checklist

1. `kubectl describe pod NAME`, read the last event.
2. `Insufficient cpu/memory`: lower the requests, remove something, or add a node.
3. `untolerated taint`: add a toleration, or choose another node.
4. `didn't match Pod's node affinity/selector`: compare with `kubectl get nodes --show-labels`.
5. `unbound immediate PersistentVolumeClaims`: it is a storage problem.
6. No event at all: is the scheduler running (`kubectl get pods -n kube-system`), and is `schedulerName` right?

## Common mistakes

- `nodeName` in a Deployment for production. When the node dies, the app can't go anywhere else.
- Requests far above the real need: nodes look full while they are idle.
- A typo in the label: `disktype` on the node, `diskType` in the Pod.

## Clean up

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl label node "$NODE" example.com/disk-
kubectl delete namespace sched-manual
```

---

[Section overview](README.md) · [Quick view](notes.md) | [Taints and tolerations](02-taints-and-tolerations.md) →

# Nodes

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## What it is

A **node** is one machine of the cluster, virtual or physical. Pods run on nodes.

| Kind | Runs |
|---|---|
| **Control plane node** (old name: master) | API server, scheduler, controllers, usually etcd |
| **Worker node** | Your Pods |

Every node has a **kubelet** (the agent that starts Pods), a **container runtime**, and usually **kube-proxy** (Service traffic; some network plugins replace it). See [Basics of Kubernetes](../01-basics/README.md) for the full picture.

Unlike a Pod, a node is not created by Kubernetes. You, kubeadm or the cloud make the machine. Its kubelet then **registers itself**, and a `Node` object appears.

## Look at nodes

```bash
kubectl get nodes -o wide
kubectl get nodes --show-labels
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')     # the last node in the list
kubectl describe node "$NODE" | sed -n '1,60p'
```

(`NODE=…` is used in many blocks below. A shell variable lives only in your current terminal.)

### ROLES

`ROLES` is only a label: `node-role.kubernetes.io/<role>`. Current clusters use **`control-plane`**. The old `master` label and taint are gone, so old scripts that look for them find nothing. Workers often show `<none>`, which is normal.

### STATUS

| STATUS | Meaning |
|---|---|
| `Ready` | Healthy, accepts Pods |
| `NotReady` | The kubelet reports a problem, or does not report at all |
| `Ready,SchedulingDisabled` | Healthy but **cordoned**: no new Pods |

### Conditions

| Condition | Bad when | Means |
|---|---|---|
| `Ready` | `False` / `Unknown` | Kubelet unhealthy / silent for about 50 s |
| `MemoryPressure` | `True` | Memory is almost full |
| `DiskPressure` | `True` | Disk is almost full, often by images and logs |
| `PIDPressure` | `True` | Too many processes |
| `NetworkUnavailable` | `True` | The node's network is not set up |

### Capacity and allocatable

**Capacity** is what the machine has. **Allocatable** is what Pods may use, after a part is kept for the system. The scheduler compares Pod **requests** with allocatable, not with the real usage.

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl get node "$NODE" -o jsonpath='capacity:    {.status.capacity}{"\n"}allocatable: {.status.allocatable}{"\n"}'
kubectl describe node "$NODE" | grep -A 8 "Allocated resources"
```

So a node can be "full" for the scheduler while its CPU is almost idle. `kubectl top node` shows the real usage, if metrics-server is installed.

## Heartbeats: how the cluster notices a dead node

1. Each kubelet renews a small **Lease** object in the namespace `kube-node-lease`.
2. If the node is silent for about **50 seconds**, its `Ready` condition becomes `Unknown`, and it gets the taint `node.kubernetes.io/unreachable`.
3. Normal Pods tolerate that taint for **300 seconds**. After that they are marked for deletion, and their controllers create new ones elsewhere.

So after a sudden crash it takes **about 6 minutes** until replacements start with the default settings. This is one reason to run more than one replica, on different nodes.

```bash
kubectl get leases -n kube-node-lease
```

## Cordon, drain, uncordon

This is how you take a node out for an update or a reboot.

| Command | Effect |
|---|---|
| `kubectl cordon NODE` | No **new** Pods. Running Pods stay |
| `kubectl drain NODE` | Cordon **and** move the Pods away (evict them) |
| `kubectl uncordon NODE` | Open the node again. Old Pods don't come back by themselves |

### Cordon

To test it on any cluster, we give one node a label and a Pod that wants only that label.

```bash
kubectl create namespace obj-nodes
kubectl wait --for=create serviceaccount/default -n obj-nodes --timeout=30s
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl label node "$NODE" notes-demo=nodes
kubectl cordon "$NODE"
```

```yaml
# file: pinned.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pinned
spec:
  nodeSelector:
    notes-demo: nodes
  containers:
    - name: nginx
      image: nginx:1.29-alpine
```

```bash
kubectl apply -f pinned.yaml -n obj-nodes
kubectl wait --for=condition=PodScheduled=false pod/pinned -n obj-nodes --timeout=60s
kubectl get nodes
kubectl get events -n obj-nodes --field-selector reason=FailedScheduling
```

The event says that a node was **unschedulable**. Open it again, and the waiting Pod starts:

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl uncordon "$NODE"
kubectl wait --for=condition=Ready pod/pinned -n obj-nodes --timeout=80s
```

### Drain

```bash
# no-run  (needs at least two nodes; NODE_NAME is a placeholder)
kubectl drain NODE_NAME --ignore-daemonsets --delete-emptydir-data
# ... update or reboot the machine ...
kubectl uncordon NODE_NAME
```

Drain stops with an error when it meets these, unless you add the flag:

| Drain finds | Flag | What you accept |
|---|---|---|
| DaemonSet Pods | `--ignore-daemonsets` | They stay. Their controller would recreate them anyway |
| Pods with `emptyDir` volumes | `--delete-emptydir-data` | That data is lost |
| Bare Pods without a controller | `--force` | They are deleted and **don't come back** |

Drain **evicts** Pods politely: it respects the grace period and the PodDisruptionBudgets. It moves nothing by itself: the Pods are removed, and their controllers create new ones on other nodes.

### PodDisruptionBudget: don't take all at once

A **PDB** tells drain how many Pods must stay up.

```yaml
# file: pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
spec:
  minAvailable: 1          # or maxUnavailable: 1
  selector:
    matchLabels:
      app: web
```

```bash
kubectl apply -f pdb.yaml -n obj-nodes
kubectl create deployment web --image=nginx:1.29-alpine --replicas=2 -n obj-nodes
kubectl rollout status deployment/web -n obj-nodes --timeout=80s
kubectl get pdb web -n obj-nodes         # ALLOWED DISRUPTIONS
```

- With 2 replicas and `minAvailable: 1`, one Pod may be evicted at a time.
- With **1 replica** and `minAvailable: 1`, nothing may be evicted, and **drain waits forever**. This is the usual reason for a stuck drain.
- A PDB protects only from planned evictions, not from a crash and not from `kubectl delete pod`.

## Add and remove nodes

```bash
# no-run  (kubeadm cluster; run on the machines named in the comments)
kubeadm token create --print-join-command      # on the control plane: prints the join command
sudo kubeadm join 10.0.0.10:6443 --token TOKEN --discovery-token-ca-cert-hash sha256:HASH   # on the new node

kubectl drain old-node --ignore-daemonsets --delete-emptydir-data
kubectl delete node old-node                   # removes the object, not the machine
```

In the cloud, use a **node group** (EKS, GKE, AKS) and change its size. An autoscaler such as Cluster Autoscaler or Karpenter can add nodes when Pods are `Pending`.

## Common mistakes

- **Rebooting without drain.** Pods go down without warning, and replacements come only after minutes.
- **Forgetting `uncordon`.** The node stays empty, and other nodes fill up.
- **Expecting balance after `uncordon`.** Kubernetes does not move running Pods. `kubectl rollout restart` spreads a Deployment again.
- **Using `--force` or `--disable-eviction` to get past a stuck drain.** First find the PDB that blocks it: `kubectl get pdb -A`.
- **`NotReady`? Don't only look at kubectl.** On the machine: `systemctl status kubelet`, `journalctl -u kubelet`, and check disk, runtime and network plugin.

## Clean up

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl uncordon "$NODE"
kubectl label node "$NODE" notes-demo-
kubectl delete namespace obj-nodes
```

---

← [Namespaces](06-namespaces.md) | [Section overview](README.md) · [Quick view](notes.md) | [Labels and selectors](08-labels-and-selectors.md) →

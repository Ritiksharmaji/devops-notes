# Kubernetes architecture

> Part of **Kubernetes basics** (GeeksforGeeks Kubernetes tutorial, section 1). Notes are in my own words.

A cluster has two parts: the **control plane** decides, the **nodes** (workers) run your containers.

```text
   kubectl / CI / dashboard
            |  HTTPS :6443
+-----------v------------------ control plane -------------------------+
|                      +----------------+          +---------------+   |
|   scheduler  <-----> | kube-apiserver | <------> | etcd (data)   |   |
|                      +----------------+          +---------------+   |
|   controller-manager <-----^   ^-----> cloud-controller-manager      |
+----------------------------|-----------------------------------------+
                             |  each kubelet watches the API server
        +--------------------+---------------------+
        v                                          v
+------------ node 1 ------------+  +------------ node 2 ------------+
| kubelet -> containerd -> Pods  |  | kubelet -> containerd -> Pods  |
| kube-proxy   network plugin    |  | kube-proxy   network plugin    |
+--------------------------------+  +--------------------------------+
```

**Everything goes through the API server.** The parts don't call each other directly, and only the API server talks to etcd.

## Control plane

| Part | Job | If it is down |
|---|---|---|
| **kube-apiserver** | The front door: an HTTP API. Checks who you are, what you may do and whether the object is valid, then stores it | No changes and no `kubectl`. Running containers keep running |
| **etcd** | Key-value database with **all** cluster state | The API server can't read or save. Lost without backup = cluster lost |
| **kube-scheduler** | Picks a node for each new Pod (free resources, taints, affinity). It only writes down the choice | New Pods stay `Pending` |
| **kube-controller-manager** | Runs the control loops: Deployment, ReplicaSet, Job, Node, EndpointSlice and more | Nothing is repaired or scaled |
| **cloud-controller-manager** | Talks to the cloud: load balancers, routes, node checks. Not present on a local or own-hardware cluster | No new cloud load balancers |

In production, run the control plane on several machines. etcd needs a **majority**, so use an odd number: 3 members survive 1 failure, 5 survive 2.

## Node

| Part | Job |
|---|---|
| **kubelet** | The agent on each node. Gets the Pods assigned to its node, asks the runtime to start them, runs probes, reports status |
| **Container runtime** | Pulls images and runs containers. **containerd** or **CRI-O**, through a standard interface called **CRI** |
| **kube-proxy** | Writes network rules so that a Service IP reaches a Pod. Optional: some network plugins (such as Cilium) do this work themselves |
| **Network plugin (CNI)** | Gives each Pod an IP and connects Pods across nodes: Calico, Cilium, Flannel |

**Add-ons** run as normal Pods in `kube-system`. **CoreDNS** (names for Services) is in practice always there. metrics-server is a common extra.

> **What changed:** older tutorials show Docker on every node. The built-in Docker support ("dockershim") was removed in v1.24. Nodes now use containerd or CRI-O directly. Images built with Docker still run, because the image format is a standard. Also, the *master* node is now called **control plane**, with the label `node-role.kubernetes.io/control-plane`.

## What happens after `kubectl apply`

You apply a Deployment with 3 replicas:

```text
 1. kubectl          reads kubeconfig, sends the object over HTTPS
 2. API server       authentication -> authorization (RBAC) -> admission -> validation
 3. etcd             object saved. kubectl prints "created" NOW. Nothing runs yet
 4. Deployment ctrl  sees a new Deployment    -> creates a ReplicaSet
 5. ReplicaSet ctrl  sees 0 of 3 Pods         -> creates 3 Pods (no node yet: Pending)
 6. scheduler        sees Pods without a node -> writes a node name into each
 7. kubelet          sees a Pod for its node  -> volumes, network (CNI), pull, start
 8. kubelet          runs probes, reports Running / Ready
 9. EndpointSlice    adds the Ready Pod to the Service, traffic starts
```

Two lessons:

- `created` means **saved**, not **running**. Always check with `kubectl rollout status`.
- Each part only **watches** the API server and does one small job. If one restarts, it reads the state again and goes on.

## See the parts

On a cluster made with kind, minikube or kubeadm, the control plane parts run as Pods, so you can list them. On EKS, GKE or AKS the provider hides them.

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
kubectl get --raw='/readyz?verbose'
```

Output of the third command looks like this (example, from kind):

```text
NAME                                         READY   STATUS    NODE
coredns-…                                    1/1     Running   kind-control-plane
etcd-kind-control-plane                      1/1     Running   kind-control-plane
kindnet-…                                    1/1     Running   kind-control-plane
kube-apiserver-kind-control-plane            1/1     Running   kind-control-plane
kube-controller-manager-kind-control-plane   1/1     Running   kind-control-plane
kube-proxy-…                                 1/1     Running   kind-control-plane
kube-scheduler-kind-control-plane            1/1     Running   kind-control-plane
```

The kubelet is not in the list. It runs directly on the node as a system service, because something must start the first Pods. It starts the control plane from files in `/etc/kubernetes/manifests` (**static Pods**).

## Follow the chain

```bash
kubectl create namespace arch
kubectl create deployment web -n arch --image=nginx:1.29-alpine --replicas=2
kubectl rollout status -n arch deployment/web --timeout=120s
kubectl get deployment,replicaset,pod -n arch
kubectl events -n arch
```

In the events you can read the steps: `ScalingReplicaSet` (Deployment controller), `SuccessfulCreate` (ReplicaSet controller), `Scheduled` (scheduler), `Pulling`, `Created`, `Started` (kubelet).

Each object also stores its **owner**:

```bash
kubectl get pods -n arch -o custom-columns='POD:.metadata.name,OWNER:.metadata.ownerReferences[0].kind,NODE:.spec.nodeName'
kubectl get rs -n arch -o custom-columns='RS:.metadata.name,OWNER:.metadata.ownerReferences[0].kind'
```

The chain is Pod → ReplicaSet → Deployment. That is why deleting the Deployment also removes the Pods.

## When a node dies

The kubelet stops reporting, and the node becomes `NotReady`. By default Pods stay bound to it for about **5 minutes** before they are evicted and replaced on other nodes. Traffic stops going to them earlier, because they are no longer Ready. This is why you run **more than one replica, on more than one node**.

## Common mistakes

- Running important apps on the control plane node. A normal kubeadm cluster stops this with a taint.
- No etcd backup, or a backup nobody has tried to restore.
- Two control plane machines "for safety". With 2 etcd members a majority is still 2, so one failure stops it. Use 3.
- Opening the API server (6443) or etcd (2379) to the whole internet.

## Clean up

```bash
kubectl delete namespace arch
```

---

← [Physical servers vs VMs vs containers](02-servers-vms-containers.md) | [Section overview](README.md) · [Quick view](notes.md) | [Installation methods](04-installation-methods.md) →

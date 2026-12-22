# Installation methods

> Part of **Kubernetes basics** (GeeksforGeeks Kubernetes tutorial, section 1). Notes are in my own words.

There is one Kubernetes, but many ways to get a cluster. Choose by the question: **is this for learning, for a small real server, or for production?**

## Quick decision

```text
Learning or testing on my laptop?
   |-- want add-ons and a dashboard, simple commands ...... minikube
   |-- want speed, many nodes, CI pipelines ............... kind
Real, but small (one VPS, edge device, home lab)? ......... k3s
Production in a cloud? .................................... EKS / AKS / GKE
Own machines, full control, or CKA exam practice? ......... kubeadm
```

## Comparison

| Tool | What it is | Nodes are | Good for | Not good for |
|---|---|---|---|---|
| **minikube** | Local cluster with many add-ons | A container or a VM | Learning | Production |
| **kind** | "Kubernetes in Docker" | Docker containers | CI, multi-node tests | Production |
| **Docker Desktop** | Kubernetes switch in the settings | Managed by Docker Desktop | Trying quickly | Production |
| **k3s** | Small, certified Kubernetes from Rancher | Linux machines | One VPS, edge, Raspberry Pi | People who want no server work at all |
| **kubeadm** | Official tool that builds a standard cluster | Linux machines | Own hardware, learning the inside | Small teams without operations time |
| **EKS / AKS / GKE** | The cloud runs the control plane | Cloud VMs, or serverless | Most production clusters | Tiny budgets |

All of them give you the same API, so the same YAML and the same `kubectl` work. What differs is **around** the cluster: storage, load balancers, network plugin, ingress.

## minikube and kind

Both need only Docker on a laptop. See the [next topic](05-local-cluster-minikube-kind.md) for both, step by step.

```bash
# no-run  (creates a cluster on your laptop)
minikube start
kind create cluster
```

## k3s

k3s puts Kubernetes in one small program. containerd, a network plugin, DNS, a Traefik ingress controller and simple local storage come with it. A single server uses SQLite instead of etcd by default.

```bash
# no-run  (Linux host with systemd, changes the machine)
curl -sfL https://get.k3s.io | sh -
sudo k3s kubectl get nodes
```

Add a second machine as an agent, with the token from the first server (`/var/lib/rancher/k3s/server/node-token`):

```bash
# no-run  (run on the second Linux machine)
curl -sfL https://get.k3s.io | K3S_URL=https://SERVER_IP:6443 K3S_TOKEN=TOKEN_FROM_SERVER sh -
```

`curl | sh` runs a script from the internet as root. Read it first on machines that matter.

## kubeadm

kubeadm does one job: it turns prepared Linux machines into a standard cluster (`kubeadm init`, `kubeadm join`). You do the rest: container runtime, network plugin, upgrades, backups, load balancer, storage. Full steps in [Install on Ubuntu with kubeadm](06-install-on-ubuntu-kubeadm.md).

## Managed: EKS, AKS, GKE

The provider runs and repairs the control plane and etcd. You bring your workloads and choose how nodes work.

| | EKS (AWS) | AKS (Azure) | GKE (Google) |
|---|---|---|---|
| You manage nodes | Managed node groups | Node pools | Standard mode |
| Provider manages nodes | EKS Auto Mode, Fargate | AKS Automatic | Autopilot |
| Pod permissions for the cloud | EKS Pod Identity, IRSA | Microsoft Entra Workload ID | Workload Identity Federation |

```bash
# no-run  (needs cloud accounts and costs money)
eksctl create cluster --name demo --region ap-south-1
az aks create --resource-group demo-rg --name demo --node-count 2 --generate-ssh-keys
gcloud container clusters create-auto demo --region asia-south1
```

"Managed" does **not** mean "nothing to do". You still own: your YAML, access rules (RBAC), node sizes, network policy, backups of your data, and moving to new versions in time.

**Cost:** you may pay per cluster-hour for the control plane, and always for nodes, load balancers, disks and traffic. Check the price page first, and delete test clusters the same day.

## Versions

- A new minor release (v1.37, v1.38) comes about three times a year. The project supports the **latest three**, each for about 1 year of patches plus a short maintenance time.
- `kubectl` may be **one minor version** older or newer than the API server.
- The kubelet must never be **newer** than the API server. It may be up to three minor versions older.
- Upgrade **one minor version at a time**, control plane first, then nodes.

```bash
kubectl version
kubectl get nodes -o custom-columns=NODE:.metadata.name,VERSION:.status.nodeInfo.kubeletVersion,RUNTIME:.status.nodeInfo.containerRuntimeVersion
```

> **What changed:** the tutorial mentions Play with Kubernetes, VirtualBox for minikube, and the old `apt.kubernetes.io` packages. Today minikube normally uses the Docker driver, and packages come from `pkgs.k8s.io`.

## Common mistakes

- Running production on minikube or kind. They are made for testing.
- Building your own production cluster with kubeadm when a managed one would do. The first install is easy; the upgrades and the broken etcd at night are the work.
- Learning only with a managed cluster and forgetting to delete it.
- Staying on a version that no longer gets security fixes.

---

← [Kubernetes architecture](03-kubernetes-architecture.md) | [Section overview](README.md) · [Quick view](notes.md) | [Local cluster with minikube and kind](05-local-cluster-minikube-kind.md) →

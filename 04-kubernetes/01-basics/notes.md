# Kubernetes basics — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Introduction](01-introduction-to-kubernetes.md) | You declare the desired state; controllers keep making it true |
| 2 | [Servers, VMs, containers](02-servers-vms-containers.md) | VMs have their own kernel; containers share the host's |
| 3 | [Architecture](03-kubernetes-architecture.md) | Control plane decides, nodes run; everything goes through the API server |
| 4 | [Installation methods](04-installation-methods.md) | minikube/kind to learn, k3s for small, managed for production |
| 5 | [Local cluster](05-local-cluster-minikube-kind.md) | A real cluster on the laptop with one command |
| 6 | [Ubuntu with kubeadm](06-install-on-ubuntu-kubeadm.md) | containerd → kubeadm init → network plugin → join |

## Cheat sheet

```bash
# no-run  (templates)
# local clusters
minikube start --driver=docker        # stop | delete | dashboard | addons list
minikube image load my-app:1.0
kind create cluster --name dev --config kind-config.yaml
kind load docker-image my-app:1.0 --name dev
kind delete cluster --name dev

# look around
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -n kube-system
kubectl version

# kubeadm
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
kubectl apply -f NETWORK_PLUGIN.yaml
kubeadm token create --print-join-command
sudo kubeadm reset
```

## Who does what

| Part | Where | One job |
|---|---|---|
| **kube-apiserver** | Control plane | Front door; checks and stores every change |
| **etcd** | Control plane | Database with all the state |
| **kube-scheduler** | Control plane | Chooses a node for a new Pod |
| **controller-manager** | Control plane | Runs the control loops |
| **cloud-controller-manager** | Control plane, cloud only | Load balancers, routes, nodes in the cloud |
| **kubelet** | Every node | Starts Pods, runs probes, reports |
| **containerd / CRI-O** | Every node | Pulls images, runs containers |
| **kube-proxy** | Every node (optional) | Service IP → Pod rules |
| **CNI plugin** | Every node | Pod IPs and Pod network |
| **CoreDNS** | Add-on | Names of Services |

## `kubectl apply` in one line

```text
kubectl -> API server (authn, authz, admission) -> etcd -> Deployment ctrl -> ReplicaSet ctrl
        -> scheduler -> kubelet -> containerd -> Ready -> EndpointSlice -> traffic
```

## Which cluster when

| Need | Use |
|---|---|
| Learn on a laptop | minikube |
| CI pipeline, multi-node test | kind |
| One VPS, edge, home lab | k3s |
| Production in a cloud | EKS / AKS / GKE |
| Own hardware, deep learning | kubeadm |
| One small app | No Kubernetes: Compose or a PaaS |

## Server, VM or container

| | Physical | VM | Container |
|---|---|---|---|
| Kernel | One | One **each** | **Shared** |
| Start | Slow | Tens of seconds | About a second |
| Isolation | None between apps | Strong | Medium |

## Traps to remember

- "created" means saved in etcd, **not running**. Use `kubectl rollout status`.
- Bare Pods are not replaced when a node dies. Use a Deployment.
- dockershim is gone since v1.24. Nodes use **containerd** or CRI-O; Docker images still work.
- It is `control-plane` now, not `master`. Packages are at `pkgs.k8s.io`, images at `registry.k8s.io`.
- A new kubeadm node is `NotReady` until you install a **network plugin**.
- A locally built image must be **loaded** into kind or minikube. Avoid the tag `latest`.
- etcd: 3 members survive 1 failure. 2 members survive none.
- Upgrade one minor version at a time, control plane first.

### One line to remember

**Write what you want; controllers compare it with what is there and fix the difference, again and again.**

## Practice questions

**1. What does "desired state" mean? Give an example.**

<details><summary>Answer</summary>

It is the result you want, saved in the cluster. Example: "3 replicas of nginx:1.29". Controllers compare it with the real state all the time. If one Pod dies there are 2, so a controller creates one more. You don't give steps, only the goal.

</details>

**2. The API server is down for 10 minutes. What happens to your website?**

<details><summary>Answer</summary>

Running Pods keep running and Services keep working with the last known rules. But nothing can change: no deploys, no scaling, no replacement Pods on other nodes, and `kubectl` fails.

</details>

**3. Who chooses the node, and who starts the container?**

<details><summary>Answer</summary>

The scheduler chooses the node and writes its name into the Pod. The kubelet on that node sees the Pod and asks the container runtime (containerd) to start it.

</details>

**4. "Kubernetes dropped Docker." Is it true?**

<details><summary>Answer</summary>

Only the built-in support for Docker Engine as a **runtime** was removed, in v1.24. Clusters use containerd or CRI-O. Images from `docker build` follow the OCI standard, so they run as before.

</details>

**5. After `kubeadm init`, the node is `NotReady` and CoreDNS is `Pending`. What is missing?**

<details><summary>Answer</summary>

A Pod network plugin (CNI), such as Flannel or Calico. Install one, and make sure its Pod range matches `--pod-network-cidr`.

</details>

**6. Your image works with `docker run`, but in kind the Pod shows `ImagePullBackOff`. Why?**

<details><summary>Answer</summary>

The kind node has its own image store. Run `kind load docker-image my-app:1.0`, and use a fixed tag. With `latest` the pull policy becomes `Always`, so Kubernetes still tries a registry.

</details>

**7. Why 3 etcd members and not 2 or 4?**

<details><summary>Answer</summary>

etcd needs a majority to write. With 2 the majority is 2, so one failure stops it. With 3 it is 2, so one failure is fine. With 4 it is 3, so it still survives only one failure and costs more.

</details>

**8. A friend has one Node.js app on one server and wants Kubernetes. Your advice?**

<details><summary>Answer</summary>

Probably not. Docker Compose, a PaaS or a managed container service is simpler and cheaper. Kubernetes pays off with many services, several teams, or real scaling and availability needs.

</details>

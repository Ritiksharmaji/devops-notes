# Install Kubernetes on Ubuntu with kubeadm

> Part of **Kubernetes basics** (GeeksforGeeks Kubernetes tutorial, section 1). Notes are in my own words.

**kubeadm** is the official tool that builds a cluster from Linux machines. Here: one control plane and one or more workers, on Ubuntu 22.04 or 24.04, with Kubernetes **v1.38**.

All blocks on this page change a Linux server, so they are templates, not run by me.

## The plan

```text
 every machine                         control plane only        each worker
 1 swap off, network settings
 2 containerd                    -->   4 kubeadm init     -->   6 kubeadm join
 3 kubeadm, kubelet, kubectl           5 network plugin
```

## Before you start

- 2 GB RAM or more per machine; **2 CPUs or more** on the control plane.
- A different host name, MAC address and `product_uuid` on each machine. Cloned VMs often break this rule.
- All machines reach each other. Open these ports between them (**not** to the internet):

| Port | Where | For |
|---|---|---|
| 6443 | Control plane | API server |
| 2379–2380 | Control plane | etcd |
| 10250 | All | kubelet |
| 10257, 10259 | Control plane | controller-manager, scheduler |
| 30000–32767 | Workers | NodePort Services |
| 8472/udp | All | Flannel (VXLAN); other network plugins use other ports |

## Step 1: prepare the system (every machine)

The kubelet by default refuses to start when swap is on.

```bash
# no-run  (Linux host)
sudo swapoff -a
sudo sed -i '/\sswap\s/s/^/#/' /etc/fstab       # keep it off after a reboot

cat <<'EOF' | sudo tee /etc/modules-load.d/k8s.conf
br_netfilter
EOF
sudo modprobe br_netfilter

cat <<'EOF' | sudo tee /etc/sysctl.d/k8s.conf
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sudo sysctl --system
sysctl net.ipv4.ip_forward
```

- `ip_forward` lets the machine pass packets between Pods and other machines. Kubernetes needs it.
- `br_netfilter` is needed by **Flannel**, the plugin used below. Other plugins may not need it. kubeadm no longer checks it, so forgetting it gives strange network errors later.

## Step 2: containerd (every machine)

Docker Engine is **not** needed. Kubernetes talks to containerd directly. This uses the `containerd.io` package from Docker's repository, which is newer than Ubuntu's own:

```bash
# no-run  (Linux host)
sudo apt-get update
sudo apt-get install -y ca-certificates curl gpg
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update
sudo apt-get install -y containerd.io
```

Now the config. The packaged file **turns off** the part that Kubernetes needs (CRI), so write a full default file and switch on the systemd cgroup driver:

```bash
# no-run  (Linux host)
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
grep -n 'SystemdCgroup' /etc/containerd/config.toml     # must show: true
sudo systemctl restart containerd
sudo systemctl enable containerd
```

**Why:** Ubuntu's init system is systemd, which manages cgroups itself. The runtime and the kubelet must use the same driver, otherwise the node becomes unstable. If `grep` shows nothing, set it by hand under the `runc.options` section.

## Step 3: kubeadm, kubelet, kubectl (every machine)

```bash
# no-run  (Linux host)
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.38/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.38/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

- Each minor version has **its own repository**. To upgrade to v1.39 later, change the URL first.
- `apt-mark hold` stops a normal `apt upgrade` from updating Kubernetes by accident.
- The kubelet now restarts every few seconds. That is normal: it waits for kubeadm.

> **What changed:** old guides use `apt-key` and `apt.kubernetes.io`. That repository was frozen in 2023. Old guides also install Docker as the runtime; since v1.24 that needs an extra program (`cri-dockerd`).

## Step 4: start the control plane (one machine)

```bash
# no-run  (Linux host, control plane only)
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

`10.244.0.0/16` is the Pod range that Flannel expects. It must **not overlap** with your real network. If you may add more control plane machines later, also pass `--control-plane-endpoint=k8s-api.example.internal:6443` now; kubeadm can't change this afterwards.

The command makes the certificates, starts etcd, API server, scheduler and controller-manager as static Pods, and prints a `kubeadm join` line. **Save that line.**

Give your normal user access:

```bash
# no-run  (Linux host, control plane only)
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
kubectl get nodes
```

The node is `NotReady` and CoreDNS is `Pending`. This is expected: there is no Pod network yet.

## Step 5: network plugin (one time)

```bash
# no-run  (Linux host, control plane only)
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
kubectl wait --for=condition=Ready node --all --timeout=180s
kubectl get pods -A
```

| Plugin | Choose it when |
|---|---|
| **Flannel** | You want the simplest one. By default it does **not** enforce NetworkPolicy |
| **Calico** | You need NetworkPolicy and routing options |
| **Cilium** | You want eBPF, network visibility, and to replace kube-proxy |

Install only **one**.

## Step 6: add workers

On each worker, run the saved line with `sudo`:

```bash
# no-run  (Linux host, each worker)
sudo kubeadm join CONTROL_PLANE_IP:6443 --token TOKEN \
  --discovery-token-ca-cert-hash sha256:HASH
```

Tokens expire after 24 hours by default. Make a new line on the control plane:

```bash
# no-run  (Linux host, control plane only)
kubeadm token create --print-join-command
kubectl get nodes -o wide
```

**Only one machine?** The control plane has a taint that keeps normal Pods away. For a one-node test cluster, remove it (the `-` at the end means remove):

```bash
# no-run  (Linux host, control plane only)
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

## Step 7: test it

```bash
# no-run  (on the new cluster)
kubectl create deployment web --image=nginx:1.29-alpine --replicas=2
kubectl expose deployment web --type=NodePort --port=80
kubectl rollout status deployment/web
kubectl get service web            # note the port after 80:
curl http://NODE_IP:NODE_PORT
```

What a kubeadm cluster still does **not** have: a storage class, a load balancer, an ingress or gateway controller, metrics-server, backups. You add them.

## Problems

| Message or symptom | Reason and fix |
|---|---|
| `running with swap on is not supported` | Step 1: swap off |
| `unknown service runtime.v1.RuntimeService` | CRI is off in containerd. Repeat the config part of step 2 |
| `/proc/sys/net/ipv4/ip_forward contents are not set to 1` | Step 1: sysctl |
| Node stays `NotReady` | No network plugin, or its Pods crash: `kubectl get pods -A` |
| CoreDNS stays `Pending` | Same reason |
| Control plane containers restart again and again | Often the cgroup driver. Check `SystemdCgroup`, then `sudo crictl ps -a` and `journalctl -u kubelet` |
| `kubeadm join` fails with a token error | Token expired. Create a new one |

## Start again

```bash
# no-run  (Linux host, destroys the cluster on this machine)
kubectl drain WORKER --ignore-daemonsets --delete-emptydir-data   # on the control plane, for a worker
sudo kubeadm reset                                                # on the machine itself
sudo rm -rf /etc/cni/net.d
kubectl delete node WORKER                                        # on the control plane
```

## Common mistakes

- Copying `admin.conf` to everyone. It is full admin access, and hard to take back. Give each person their own identity and RBAC rights.
- Mixing versions: the kubelet must not be newer than the API server.
- Upgrading by changing packages only. Use `kubeadm upgrade plan` and `kubeadm upgrade apply`, one minor version at a time.
- No etcd backup on a single control plane machine. If its disk dies, the cluster is gone.

---

← [Local cluster with minikube and kind](05-local-cluster-minikube-kind.md) | [Section overview](README.md) · [Quick view](notes.md)

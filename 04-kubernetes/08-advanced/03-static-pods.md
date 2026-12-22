# Static Pods

> Part of **Advanced Kubernetes** (GeeksforGeeks Kubernetes tutorial, section 8). Notes are in my own words.

## What it is and why it exists

Normally the API server stores a Pod, the scheduler picks a node, and the kubelet there starts it. A **static Pod** skips all of this: you put a Pod manifest **in a folder on the node**, and the kubelet of that node runs it directly.

Why? A chicken-and-egg problem. The API server itself runs as a Pod in many clusters. Who starts it, when there is no API server yet? The kubelet, from a file.

```text
normal Pod:  kubectl -> API server -> scheduler -> kubelet -> container
static Pod:  /etc/kubernetes/manifests/x.yaml  -> kubelet -> container
                                                     |
                                                     +-> mirror Pod in the API (read-only view)
```

Clusters made with **kubeadm** (also kind and minikube, which use it) run four static Pods on each control plane node with a local etcd:

| File in `/etc/kubernetes/manifests/` | Runs |
|---|---|
| `etcd.yaml` | The cluster database |
| `kube-apiserver.yaml` | The API server |
| `kube-controller-manager.yaml` | The built-in controllers |
| `kube-scheduler.yaml` | The scheduler |

## Mirror Pods

For each static Pod the kubelet creates a **mirror Pod** in the API, so that you can see it. Its name is `<pod name>-<node name>`.

```bash
kubectl get pods -n kube-system -o custom-columns='NAME:.metadata.name,SOURCE:.metadata.annotations.kubernetes\.io/config\.source,OWNER:.metadata.ownerReferences[0].kind'
```

Output looks like this (example, from a kind cluster):

```text
NAME                                         SOURCE   OWNER
coredns-…                                    api      ReplicaSet
etcd-kind-control-plane                      file     Node
kube-apiserver-kind-control-plane            file     Node
kube-proxy-…                                 api      DaemonSet
```

`file` means static, `api` means a normal Pod. The owner is the **Node**, not a controller. On a managed cluster (EKS, GKE, AKS) you don't see the control plane at all, because the provider runs it.

The mirror is only a picture. If you delete it, the kubelet creates it again and the real container is not touched. To change or stop a static Pod you must change **the file on the node**.

## Create one

The folder is the `staticPodPath` field in the kubelet config file. kubeadm sets it to `/etc/kubernetes/manifests`. The old flag `--pod-manifest-path` is deprecated.

```yaml
# file: static-web.yaml
apiVersion: v1
kind: Pod
metadata:
  name: static-web
  labels: {app: static-web}
spec:
  containers:
    - name: web
      image: nginx:1.29-alpine
      ports:
        - containerPort: 80
      resources:
        requests: {cpu: 20m, memory: 32Mi}
        limits: {memory: 64Mi}
```

On a kind cluster the "node" is a Docker container, so this is easy to try:

```bash
# no-run  (needs access to the node; "kind-control-plane" is kind's default node name)
docker exec kind-control-plane grep staticPodPath /var/lib/kubelet/config.yaml
docker cp static-web.yaml kind-control-plane:/etc/kubernetes/manifests/static-web.yaml
kubectl get pods                                      # static-web-kind-control-plane
kubectl delete pod static-web-kind-control-plane      # it comes back
docker exec kind-control-plane rm /etc/kubernetes/manifests/static-web.yaml   # now it really goes
```

On a real server:

```bash
# no-run  (run on the node, as root)
grep staticPodPath /var/lib/kubelet/config.yaml
cp static-web.yaml /etc/kubernetes/manifests/
crictl ps --name web          # look at containers without the API server
```

The kubelet scans the folder again and again, so there is no need to restart it when a file changes. Restart it only if you changed the kubelet config itself.

## The limits

- A static Pod can't use other API objects: no ConfigMap, Secret or ServiceAccount. That is why `kube-apiserver.yaml` mounts certificates with `hostPath`.
- No scheduler: it is bound to that node for ever. If the node dies, the Pod is gone.
- No rolling update, scaling or rollback.
- The kubelet does restart the container when it crashes, and liveness probes work.

## Static Pod or DaemonSet?

Both can put a Pod on every node.

| | Static Pod | DaemonSet |
|---|---|---|
| Managed by | The kubelet of one node | The control plane |
| Needs the API server | No | Yes |
| New node gets it | Only if you put the file there | Automatically |
| Update | Edit files on each node | `kubectl apply`, rolling update |
| `kubectl delete pod` | Mirror comes back, container keeps running | A new Pod is created |
| Use for | Control plane parts | Log agents, node monitoring, network plugins |

For your own apps the answer is almost never "static Pod".

## Debugging the control plane

This is the practical reason to know the topic (and a favourite of the CKA exam). If `kubectl` says `connection refused`, the API server may be down, so `kubectl` can't help. Go to the node:

```bash
# no-run  (run on the control plane node, as root)
crictl ps -a | grep kube-apiserver        # is it running or restarting?
crictl logs CONTAINER_ID                  # why did it stop? (a wrong flag, a missing certificate)
journalctl -u kubelet --since "10 min ago" | tail -50   # bad YAML shows up here
```

Then fix the file in `/etc/kubernetes/manifests/`. The kubelet picks it up by itself.

## Common mistakes

- **Leaving a backup in the folder.** The kubelet reads **every** file that does not start with a dot, whatever its ending. `kube-apiserver.yaml.bak` makes a second Pod with the same name, and the old one may win. Keep backups elsewhere, such as `/root/`.
- Trying `kubectl edit` on a mirror Pod. The change does not reach the container.
- Expecting `kubectl delete` to stop it.
- Looking for a Deployment called `kube-apiserver`. There is none.

## Clean up

Only `static-web.yaml` on the node has to go (see above). The other command in this topic only reads.

---

← [Deployment strategies](02-deployment-strategies.md) | [Section overview](README.md) · [Quick view](notes.md) | [Container patterns](04-container-patterns.md) →

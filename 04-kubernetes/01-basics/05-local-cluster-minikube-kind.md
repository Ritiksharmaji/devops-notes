# A local cluster with minikube and kind

> Part of **Kubernetes basics** (GeeksforGeeks Kubernetes tutorial, section 1). Notes are in my own words.

Both tools give you a real cluster on your laptop in a few minutes. You need **Docker running**, about 2 free CPUs, 2 GB or more of free memory, and some disk space (minikube asks for 20 GB). Pick one.

| | minikube | kind |
|---|---|---|
| Node is | Container or VM (depends on the **driver**) | Docker container |
| Extras | Add-ons, dashboard, `minikube service` | Few, on purpose |
| Many nodes | `--nodes 3` | A small config file |
| Own image into the cluster | `minikube image load` | `kind load docker-image` |
| Best for | Learning | CI and quick tests |

## 1. Install kubectl and one tool

macOS with Homebrew:

```bash
# no-run  (installs programs)
brew install kubectl
brew install minikube      # or: brew install kind
kubectl version --client
```

Linux (x86-64):

```bash
# no-run  (Linux host, installs programs)
curl -LO "https://dl.k8s.io/release/v1.38.0/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl

curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

curl -Lo kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
sudo install kind /usr/local/bin/kind
```

On an ARM machine use the `arm64` files. On Windows: `winget install Kubernetes.kubectl`, `winget install Kubernetes.minikube` or `winget install Kubernetes.kind`.

## 2a. Start with minikube

```bash
# no-run  (creates a cluster)
minikube start --driver=docker
minikube status
kubectl get nodes
```

`minikube start` also writes the connection into `~/.kube/config` and makes it the current **context**. So `kubectl` works at once.

Useful commands:

| Command | What it does |
|---|---|
| `minikube start --nodes 3 -p lab` | Second cluster called `lab`, 3 nodes |
| `minikube start --kubernetes-version=v1.37.0` | Another Kubernetes version |
| `minikube dashboard` | Web UI in the browser |
| `minikube addons list` | All add-ons |
| `minikube addons enable metrics-server` | Makes `kubectl top` work |
| `minikube service web --url` | Address of a Service on your laptop |
| `minikube tunnel` | Gives `LoadBalancer` Services an address |
| `minikube stop` | Stop, keep everything |
| `minikube delete` | Remove the cluster and its data |

> The minikube `ingress` add-on still installs **ingress-nginx**, a project that was retired in March 2026. It is fine for practice on your laptop. Don't choose it for a new real cluster.

## 2b. Start with kind

```bash
# no-run  (creates a cluster)
kind create cluster --name dev --wait 2m
kubectl cluster-info --context kind-dev
```

The context name is `kind-` plus the cluster name. For more nodes, or to open ports on your laptop, use a config file. This one is read by kind, not by Kubernetes:

```yaml
# file: kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080   # a NodePort in the cluster
        hostPort: 8080         # localhost:8080 on the laptop
  - role: worker
  - role: worker
```

```bash
# no-run  (creates a cluster)
kind create cluster --name dev --config kind-config.yaml --wait 2m
docker ps                         # each node is a container
kind get clusters
kind delete cluster --name dev
```

`extraPortMappings` can't be added later. You must create the cluster again.

`LoadBalancer` Services stay `<pending>` in kind, because there is no cloud. The kind project has an extra program, **cloud-provider-kind**, that gives them an address. For learning, `port-forward` is enough.

## 3. First app

From here on, all commands are the same for every cluster.

```bash
kubectl create namespace hello
kubectl create deployment web -n hello --image=nginx:1.29-alpine --replicas=2
kubectl rollout status -n hello deployment/web --timeout=180s
kubectl expose deployment web -n hello --port=80
kubectl get all -n hello
```

Open it from your laptop. `port-forward` works with any cluster and needs no Ingress:

```bash
# no-run  (stays open until Ctrl+C)
kubectl port-forward -n hello service/web 8080:80
```

Now `http://localhost:8080` shows the nginx page. The same test from inside the cluster, with the Service name:

```bash
kubectl run client -n hello --image=busybox:1.37 --restart=Never --command -- wget -qO- -T 5 http://web
kubectl wait -n hello --for=jsonpath='{.status.phase}'=Succeeded pod/client --timeout=60s
kubectl logs -n hello client | grep '<title>'
```

Output looks like this (example):

```text
<title>Welcome to nginx!</title>
```

## 4. Use your own image

The cluster has **its own image store**. An image that you built with `docker build` is not in it. So a local image gives `ImagePullBackOff`, even if `docker images` shows it. Copy it in:

```bash
# no-run  (needs a Dockerfile and one of the two tools)
docker build -t my-app:1.0 .
minikube image load my-app:1.0
kind load docker-image my-app:1.0 --name dev
```

Then use `image: my-app:1.0`. **Don't use the tag `latest`**: with `latest` the default pull policy is `Always`, so Kubernetes goes to a registry and fails. With another tag it is `IfNotPresent`, and the loaded image is used.

## When it does not work

| Problem | What to do |
|---|---|
| `connection refused` from kubectl | Is Docker running? Is the cluster started? `minikube status`, `kind get clusters` |
| kubectl talks to the wrong cluster | `kubectl config get-contexts`, then `kubectl config use-context NAME` |
| Node stays `NotReady` | Give Docker Desktop more memory, then create the cluster again |
| `kubectl top`: metrics not available | Enable metrics-server and wait about a minute |
| Everything is strange | Delete the cluster and create a new one. That is the good thing about local clusters |

## Common mistakes

- Expecting data to survive `minikube delete` or `kind delete cluster`. Everything goes.
- Starting two clusters and forgetting which one is current. Check `kubectl config current-context`.
- Using the node IP on a Mac with the Docker driver. It is inside Docker's VM; use `port-forward` or `minikube service`.

## Clean up

```bash
kubectl delete namespace hello
```

---

← [Installation methods](04-installation-methods.md) | [Section overview](README.md) · [Quick view](notes.md) | [Install on Ubuntu with kubeadm](06-install-on-ubuntu-kubeadm.md) →

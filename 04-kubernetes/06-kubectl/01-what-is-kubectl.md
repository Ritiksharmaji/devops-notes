# What is kubectl?

> Part of **kubectl** (GeeksforGeeks Kubernetes tutorial, section 6). Notes are in my own words.

**kubectl** is the command line client of Kubernetes. It runs on your laptop or in CI. It reads your command, sends an **HTTPS request to the API server**, and prints the answer. It never talks to containers or nodes directly.

```text
 kubectl get pods -n shop
    |  1. read ~/.kube/config: which cluster, which user, which namespace
    |  2. GET https://<api-server>:6443/api/v1/namespaces/shop/pods
    v
 API server -> checks identity and permission -> answers with JSON
    |
    v
 kubectl prints a table
```

You can see the requests yourself:

```bash
kubectl get namespaces -v=6
```

## Shape of a command

```text
kubectl  <verb>   <type>      <name>   <flags>
kubectl  get      deployment  web      -n shop -o yaml
kubectl  delete   pod/web-1            -n shop
```

Most types have a short name:

| Short | Type | Short | Type |
|---|---|---|---|
| `po` | pods | `cm` | configmaps |
| `deploy` | deployments | `ns` | namespaces |
| `rs` | replicasets | `no` | nodes |
| `sts` | statefulsets | `pvc` | persistentvolumeclaims |
| `ds` | daemonsets | `ing` | ingresses |
| `svc` | services | `sa` | serviceaccounts |

The full list for **your** cluster:

```bash
kubectl api-resources | head -15
```

## Install and version

```bash
# no-run  (installs a program)
brew install kubectl                # macOS
winget install Kubernetes.kubectl   # Windows
# Linux
curl -LO "https://dl.k8s.io/release/v1.38.0/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl
```

kubectl may be **one minor version** older or newer than the cluster. v1.38 works with v1.37, v1.38 and v1.39.

```bash
kubectl version
```

## kubeconfig: which cluster am I talking to?

The connection settings are in a file, by default `~/.kube/config`. It has three lists, and **contexts** join them:

```text
clusters:  address + CA certificate of an API server
users:     how to log in (certificate, token, or a program such as "aws eks get-token")
contexts:  cluster + user + default namespace, under one name
current-context: the one in use now
```

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config view --minify
```

`--minify` shows only the current context. Secret values are hidden.

| Task | Command |
|---|---|
| Switch cluster | `kubectl config use-context prod` |
| One command on another cluster | `kubectl --context prod get nodes` |
| Another file | `kubectl --kubeconfig ./other.yaml get nodes` |
| Merge files for this shell | `export KUBECONFIG=~/.kube/config:~/.kube/work` |
| Add an EKS cluster | `aws eks update-kubeconfig --name demo` |

Treat this file like a password. Only use a kubeconfig from someone you trust: it can **start programs** on your machine.

## Namespaces

Most objects live in a **namespace**. Without `-n`, kubectl uses the one from the context, which is `default` at first.

```bash
kubectl create namespace what
kubectl create deployment web -n what --image=nginx:1.29-alpine
kubectl rollout status -n what deployment/web --timeout=120s
kubectl get pods              # looks in the namespace of the context: not there
kubectl get pods -n what      # here it is
kubectl get pods -A           # all namespaces
```

To change the default for this context: `kubectl config set-context --current --namespace=what`.

Some types have **no** namespace: nodes, namespaces, persistentvolumes, storageclasses, clusterroles.

```bash
kubectl api-resources --namespaced=false -o name | head
```

## Output formats

| Flag | Result | Use for |
|---|---|---|
| (none) | Short table | Reading |
| `-o wide` | More columns: node, IP | Reading |
| `-o yaml`, `-o json` | The full object | Details, scripts with `jq` |
| `-o name` | `pod/web-…` | Loops |
| `-o jsonpath='…'` | One value | Scripts |
| `-o custom-columns=…` | Your own table | Reports |

```bash
kubectl get pods -n what -o wide
kubectl get deployment web -n what -o name
kubectl get deployment web -n what -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
kubectl get pods -n what -o custom-columns='NAME:.metadata.name,NODE:.spec.nodeName,IP:.status.podIP'
```

In the YAML of any object: **`spec`** is what you want, **`status`** is what is true now.

## Help without a browser

```bash
kubectl explain deployment.spec.strategy
kubectl create deployment --help | head -20
```

`kubectl explain` describes every field of your cluster's version. Add `--recursive` to see the whole tree.

## May I do this?

```bash
kubectl auth whoami
kubectl auth can-i delete pods -n what
kubectl auth can-i '*' '*'
```

## Make it comfortable

```bash
# no-run  (goes into ~/.zshrc; for bash use "completion bash")
source <(kubectl completion zsh)
alias k=kubectl
compdef k=kubectl
```

- **Plugins:** any program in your `PATH` named `kubectl-foo` becomes `kubectl foo`. **Krew** is the plugin manager. `ctx` and `ns` (fast switching) are popular.
- **`~/.kube/kuberc`** keeps your own aliases and default flags, separate from the kubeconfig.
- **k9s** (terminal) and **Headlamp** (web or desktop) are friendly tools on top of the same API.

## Common mistakes

- Running a command on the **wrong cluster**. Show the context in your prompt, and use `--context` in scripts.
- "No resources found in default namespace": you forgot `-n`.
- Putting a kubeconfig in Git or in a chat.
- `The connection to the server localhost:8080 was refused`: kubectl found **no kubeconfig**, so it tried a default address. Check `KUBECONFIG` and `~/.kube/config`.

## Clean up

```bash
kubectl delete namespace what
```

---

[Section overview](README.md) · [Quick view](notes.md) | [kubectl commands](02-kubectl-commands.md) →

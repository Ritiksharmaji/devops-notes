# Namespaces

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## What it is and why it exists

A **namespace** is a named area inside one cluster, like a folder for objects. It gives you:

- **Separate names**: `web` can exist in `shop-dev` and in `shop-prod`.
- **A place for rules**: permissions (RBAC), quotas and network policies are set per namespace.
- **Easy cleaning**: delete the namespace, and everything in it goes.

A namespace is **not** a wall by itself. By default, a Pod in one namespace can still reach Pods in another, and all of them share the same nodes.

## The namespaces you start with

| Namespace | For |
|---|---|
| `default` | Where your objects go if you don't say anything |
| `kube-system` | Kubernetes' own parts, such as DNS |
| `kube-public` | Data that everyone may read, even without login. Rarely used |
| `kube-node-lease` | Small "I am alive" objects of the nodes |

Don't create names that start with `kube-`. For real work, also stay out of `default`.

```bash
kubectl get namespaces        # short: kubectl get ns
```

## Create

With a command:

```bash
kubectl create namespace shop-dev
```

Or with a file, which you can keep in git:

```yaml
# file: prod.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop-prod
  labels:
    env: prod
```

```bash
kubectl apply -f prod.yaml
kubectl get ns -l env=prod --show-labels
```

Kubernetes adds the label `kubernetes.io/metadata.name=shop-prod` by itself. Network policies and other selectors can use it.

## Choose the namespace

There are three ways, and the first two are the clearest:

| Way | Example |
|---|---|
| Flag | `kubectl get pods -n shop-dev` |
| In the manifest | `metadata.namespace: shop-dev` |
| Default of your kubectl context | `kubectl config set-context --current --namespace=shop-dev` |

```bash
for ns in shop-dev shop-prod; do
  kubectl create deployment web --image=nginx:1.29-alpine -n "$ns"
  kubectl expose deployment web --port=80 -n "$ns"
  kubectl rollout status deployment/web -n "$ns" --timeout=80s
done
kubectl get deployments -A -l app=web        # -A = all namespaces
```

Same name `web`, twice, and no clash.

- If the manifest says one namespace and `-n` says another, kubectl stops with an error.
- Leave the namespace out of a manifest if the same file is used for dev and prod.

Change the default for your terminal, and check it:

```bash
# no-run  (changes your kubectl config)
kubectl config set-context --current --namespace=shop-dev
kubectl config view --minify | grep namespace:
```

## DNS across namespaces

A Service gets the name `<service>.<namespace>.svc.cluster.local`.

| From a Pod in `shop-dev` | Reaches |
|---|---|
| `http://web` | `web` in **its own** namespace |
| `http://web.shop-prod` | `web` in `shop-prod` |
| `http://web.shop-prod.svc.cluster.local` | The same, full name |

```bash
kubectl run client --image=busybox:1.37 -n shop-dev -- sleep 3600
kubectl wait --for=condition=Ready pod/client -n shop-dev --timeout=80s
kubectl exec client -n shop-dev -- sh -c \
  'until wget -T 3 -qO- http://web.shop-prod; do sleep 1; done' | grep "<title>"
```

This also shows that namespaces **don't block traffic**: dev just called prod. To block it, use network policies: [Services and networking](../04-services-and-networking/README.md).

## Limits per namespace

A **ResourceQuota** limits what a whole namespace may use. A **LimitRange** gives default values to containers that set none.

```yaml
# file: limits.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
spec:
  hard:
    pods: "5"
    requests.cpu: "1"
    requests.memory: 1Gi
---
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-defaults
spec:
  limits:
    - type: Container
      defaultRequest: {cpu: 50m, memory: 64Mi}
      default: {cpu: 200m, memory: 128Mi}      # default limit
```

```bash
kubectl apply -f limits.yaml -n shop-dev
kubectl run small --image=nginx:1.29-alpine -n shop-dev
kubectl get pod small -n shop-dev -o jsonpath='{.spec.containers[0].resources}{"\n"}'
kubectl describe quota dev-quota -n shop-dev
```

The Pod got its requests from the LimitRange. Without them, a namespace with a CPU quota **refuses** Pods that have no CPU request. Try to ask for too much:

```bash
kubectl run big --image=nginx:1.29-alpine -n shop-dev \
  --overrides='{"spec":{"containers":[{"name":"big","image":"nginx:1.29-alpine","resources":{"requests":{"cpu":"2"},"limits":{"cpu":"2"}}}]}}' || true
```

The answer is `Forbidden … exceeded quota`. More on quotas in [Advanced Kubernetes](../08-advanced/README.md).

## Not everything lives in a namespace

| In a namespace | For the whole cluster |
|---|---|
| Pod, Deployment, Service, ConfigMap, Secret, Job, PersistentVolumeClaim | Node, Namespace, PersistentVolume, StorageClass, PriorityClass, ClusterRole |

```bash
kubectl api-resources --namespaced=false | awk 'NR==1 || /node|namespace|persistent|priority/'
```

A Pod can use a Secret or ConfigMap only from **its own** namespace.

## One cluster or many? How to split?

| Split by | Good when |
|---|---|
| Team (`payments`, `search`) | Many teams, own permissions and quotas |
| App (`shop`, `blog`) | Small company, several products |
| Environment (`dev`, `staging`) | Test environments on one cluster |

Many companies put **production in its own cluster**. A namespace does not protect you from a broken cluster upgrade, a full node or a wrong cluster-wide setting.

You don't need a namespace per app version. Use [labels](08-labels-and-selectors.md) for that.

## Delete

`kubectl delete namespace X` deletes **everything inside**, without a second question. The status is `Terminating` until all of it is gone.

If it stays in `Terminating`, some object waits for a **finalizer**: a cleanup step whose controller is missing. Look at the reason first:

```bash
# no-run  (template)
kubectl get namespace stuck-one -o jsonpath='{.status.conditions}'
```

Repair or remove that object. Don't force the namespace away; its cloud disks or load balancers may then stay behind, and cost money.

## Common mistakes

- "My Pod disappeared!" It is in another namespace. Try `kubectl get pods -A`.
- Thinking a namespace gives network security.
- Calling `http://web` and expecting it to find the service in another namespace.
- Creating a Secret in `default` for an app in `prod`.
- Namespace names like `com` or `dev` that are also internet domains: short DNS names may then hit your Service instead of the real site.

## Clean up

```bash
kubectl delete namespace shop-dev shop-prod
```

---

← [Multiple containers in a Pod](05-multiple-containers-in-a-pod.md) | [Section overview](README.md) · [Quick view](notes.md) | [Nodes](07-nodes.md) →

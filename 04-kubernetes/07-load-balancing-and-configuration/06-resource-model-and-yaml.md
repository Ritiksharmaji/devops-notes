# The Kubernetes resource model and writing YAML

> Part of **Load balancing and configuration** (GeeksforGeeks Kubernetes tutorial, section 7). Notes are in my own words.

## The idea

You don't tell Kubernetes *what to do*. You write down **what you want**, and controllers work until it is true, and keep it true.

```text
   you: "3 replicas"          controllers: compare, act, repeat
        spec  ------------------------>  real world
        status <-----------------------  "2 are ready now"
```

Everything is an **object** (a resource) in the API: a Pod, a Service, a ConfigMap, a Role. All of them have the same shape. This common shape is the **Kubernetes Resource Model** (KRM). Learn it once, and you can read every object, even those of add-ons you have never seen.

## The parts

| Field | Meaning | Who writes it |
|---|---|---|
| **`apiVersion`** | API group and version: `v1`, `apps/v1`, `batch/v1` | You |
| **`kind`** | The type: `Pod`, `Deployment` | You |
| **`metadata`** | Name, namespace, labels, annotations | You (and the system adds some) |
| **`spec`** | The **desired** state | You |
| **`status`** | The **real** state | Only the system |

A few kinds have no `spec`: ConfigMap and Secret have `data`, a Role has `rules`.

### apiVersion

It is `group/version`. The oldest group has no name, so it is only `v1`.

| Kind | apiVersion |
|---|---|
| Pod, Service, ConfigMap, Secret, Namespace, PersistentVolumeClaim | `v1` |
| Deployment, StatefulSet, DaemonSet, ReplicaSet | `apps/v1` |
| Job, CronJob | `batch/v1` |
| Ingress, NetworkPolicy | `networking.k8s.io/v1` |
| Role, RoleBinding | `rbac.authorization.k8s.io/v1` |
| HorizontalPodAutoscaler | `autoscaling/v2` |

`v1alpha1` may change or disappear, `v1beta1` is almost ready, `v1` is stable. Very old tutorials use `extensions/v1beta1` for Deployments and Ingress; it no longer exists.

### metadata

| Field | Notes |
|---|---|
| `name` | Unique per kind and namespace. Lower case, digits, `-`. Can't be changed later |
| `namespace` | Cluster-wide kinds (Node, PV, ClusterRole) have none |
| `labels` | Short, for **selecting**: Services and Deployments find pods with them |
| `annotations` | For **information** and tool settings. You can't select by them |
| `uid`, `resourceVersion`, `generation`, `managedFields` | Written by the system. Never copy them into your files |

Common labels that many tools understand: `app.kubernetes.io/name`, `/instance`, `/version`, `/component`, `/part-of`, `/managed-by`.

## Ask the cluster, not the internet

```bash
kubectl create namespace krm-demo
kubectl api-resources --api-group=apps
kubectl explain deployment.spec.strategy
kubectl explain pod.spec.containers.readinessProbe
```

`kubectl explain` always fits the version of **your** cluster. Add `--recursive` to see all fields as a tree.

## Start from a generated file

Nobody types a Deployment from memory. Let kubectl write the first version, then edit it:

```bash
kubectl create deployment web --image=nginx:1.29-alpine --replicas=2 \
  -n krm-demo --dry-run=client -o yaml > web.yaml
cat web.yaml
kubectl apply -f web.yaml
kubectl rollout status deployment/web -n krm-demo --timeout=120s
```

Now look at the live object. You wrote about 20 lines, and the cluster has many more: default values, system metadata and `status`.

```bash
kubectl get deployment web -n krm-demo -o yaml
kubectl get deployment web -n krm-demo \
  -o jsonpath='want {.spec.replicas}, ready {.status.readyReplicas}{"\n"}'
```

So don't save `kubectl get -o yaml` as your source file. Keep the short one.

### Who owns whom

```bash
kubectl get pods -n krm-demo -l app=web \
  -o jsonpath='{range .items[*]}{.metadata.name}{" <- "}{.metadata.ownerReferences[0].kind}{"\n"}{end}'
```

Pods belong to a ReplicaSet, and that one belongs to the Deployment. Delete the owner, and Kubernetes deletes the children (**garbage collection**).

## YAML in five minutes

```yaml
# file: basics.yaml
apiVersion: v1
kind: ConfigMap          # map: key, colon, SPACE, value
metadata:
  name: basics
  namespace: krm-demo    # two spaces for each level, never tabs
  labels: {app: demo}    # the same as a map on several lines
data:
  number: "8080"         # quotes make it text
  text: |                # many lines
    line one
    line two
---                      # next object in the same file
apiVersion: v1
kind: Pod
metadata:
  name: basics
  namespace: krm-demo
spec:
  terminationGracePeriodSeconds: 1
  containers:            # a list: every item starts with a dash
    - name: app
      image: busybox:1.37
      command: ["sleep", "3600"]   # a list on one line
      resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
```

```bash
kubectl apply -f basics.yaml
kubectl wait --for=condition=Ready pod/basics -n krm-demo --timeout=120s
```

## Common YAML mistakes

**1. A field at the wrong level.** This is the most common one. Here `replicas` is under `metadata`:

```yaml
# invalid on purpose
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  replicas: 3        # belongs in spec
```

**2. Wrong type.** Env values, labels, annotations and ConfigMap values must be text:

```yaml
# invalid on purpose
env:
  - name: PORT
    value: 3000      # must be "3000"
```

**3. Words that are not text.** `yes`, `no`, `on`, `off` can become true or false, and a version `1.10` without quotes becomes the number 1.1. If in doubt, use quotes.

**4. A forgotten or an extra dash.** The dash starts a new item of a list:

```yaml
# invalid on purpose
containers:
  - name: app
  - image: nginx:1.29-alpine    # a SECOND container without a name
```

**5. Labels that don't match.** `spec.selector.matchLabels` must match `spec.template.metadata.labels`. The API checks this for a Deployment, but **not** for a Service.

**6. Tabs.** YAML does not allow them for indentation. Set your editor to spaces.

**7. The same key twice.** Two `env:` lists in one container: one of them would be lost. Current versions report it as an error.

**8. Wrong units.** `memory: 512m` is half a **byte**. Write `512Mi`. For CPU, `500m` is half a core.

## Check before you apply

| Command | Checks |
|---|---|
| `kubectl apply --dry-run=client -f f.yaml` | Reads the file, fast, not a full check |
| `kubectl apply --dry-run=server -f f.yaml` | Everything, including admission rules; saves nothing |
| `kubectl diff -f f.yaml` | What would change |

Let's make a typing mistake on purpose, `replica` instead of `replicas`:

```bash
sed 's/replicas:/replica:/' web.yaml | kubectl apply --dry-run=server -f - || true
```

Output looks like this (example, shortened):

```text
Error from server (BadRequest): … unknown field "spec.replica"
```

And a real change, seen with `diff` (it returns exit code 1 if there is a difference):

```bash
sed 's/replicas: 2/replicas: 3/' web.yaml > web3.yaml
kubectl diff -f web3.yaml || true
kubectl apply -f web3.yaml
```

Some fields **can't be changed**, for example the selector of a Deployment. The error says `field is immutable`. Then delete the object and create it again.

In a CI pipeline without a cluster, a tool such as **kubeconform** checks files against the official schema.

## Kustomize: one base, many environments

You need almost the same YAML for dev and prod: another replica count, another tag, another log level. Copies drift apart. **Kustomize** keeps **one base** and small **overlays** with only the differences. It has no template language, and it is built into kubectl (`-k`).

```text
base/                    the common part
  deployment.yaml
  kustomization.yaml
overlays/prod/           only what is different
  kustomization.yaml
```

```yaml
# file: base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop
spec:
  replicas: 1
  selector:
    matchLabels: {app: shop}
  template:
    metadata:
      labels: {app: shop}
    spec:
      containers:
        - name: nginx
          image: nginx:1.29-alpine
          envFrom:
            - configMapRef:
                name: shop-config      # the generator below fills in the real name
          resources:
            requests: {cpu: 20m, memory: 32Mi}
            limits: {memory: 64Mi}
```

```yaml
# file: base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
configMapGenerator:
  - name: shop-config
    literals:
      - LOG_LEVEL=debug
      - PAGE_SIZE=20
```

```yaml
# file: overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: krm-demo
resources:
  - ../../base
labels:
  - pairs: {env: prod}
replicas:
  - name: shop
    count: 2
images:
  - name: nginx
    newTag: 1.29-alpine        # normally the tag from your CI build
configMapGenerator:
  - name: shop-config
    behavior: merge            # change some keys of the base
    literals:
      - LOG_LEVEL=warn
patches:                       # for everything that has no short form
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: shop
      spec:
        template:
          spec:
            containers:
              - name: nginx
                resources:
                  limits: {memory: 128Mi}
```

Look at the result first, then apply it:

```bash
kubectl kustomize overlays/prod
kubectl apply -k overlays/prod
kubectl rollout status deployment/shop -n krm-demo --timeout=120s
kubectl get configmap -n krm-demo
kubectl exec -n krm-demo deploy/shop -- sh -c 'echo "$LOG_LEVEL $PAGE_SIZE"'
```

The ConfigMap has a name like `shop-config-7f2k…`. The end is a **hash of the content**. New content gives a new name, so the Deployment changes, and a **rollout starts by itself**. This solves the "changed ConfigMap, old pods" problem. The old ConfigMap stays, so a rollback works too (delete old ones from time to time).

| | Kustomize | Helm |
|---|---|---|
| Method | Patches on plain YAML | Templates with values |
| Install | Nothing, it is in kubectl | A separate program |
| Best for | **Your own** apps in some environments | **Packages** for others, installing third-party software |

## Good habits

- All YAML in Git. No `kubectl edit` in production.
- One app = one folder. Objects that belong together may share a file, separated by `---`.
- Always write `namespace`, or set it in Kustomize, so nothing lands in `default`.
- Leave out fields that have the default value anyway.
- Use fixed image tags.

## Clean up

```bash
kubectl delete namespace krm-demo
rm -r base overlays web.yaml web3.yaml
```

---

← [ConfigMap as files](05-configmap-as-files.md) | [Section overview](README.md) · [Quick view](notes.md)

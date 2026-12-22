# Labels and selectors

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## What it is and why it exists

A **label** is a small `key: value` note on an object. A **selector** is a question about labels: "all Pods with `app=web`".

Kubernetes has no fixed lists like "these 3 Pods belong to this Service". Pods come and go all the time, so such lists would always be wrong. Instead, everything finds its Pods **by label**:

| Object | Uses a selector to find |
|---|---|
| Service | The Pods that get traffic |
| ReplicaSet, Deployment, DaemonSet | The Pods they own |
| NetworkPolicy | The Pods the rule is for |
| PodDisruptionBudget | The Pods to protect |
| Pod `nodeSelector` / affinity | Nodes / other Pods |

## Rules for keys and values

```text
app.kubernetes.io/name: shop
\_______________/ \__/  \__/
 prefix (optional) name  value
```

- **Name**: up to 63 characters; letters, digits, `-`, `_`, `.`; starts and ends with a letter or digit.
- **Prefix**: a DNS name, up to 253 characters. `kubernetes.io/` and `k8s.io/` are reserved for Kubernetes.
- **Value**: up to 63 characters, same characters, may be empty. No spaces, no slashes.
- In YAML, quote values that look like a number or boolean: `version: "2"`, `beta: "true"`.

## Work with labels

```bash
kubectl create namespace obj-labels
kubectl wait --for=create serviceaccount/default -n obj-labels --timeout=30s
```

```yaml
# file: pods.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-prod
  labels: {app: web, env: prod, tier: frontend}
spec:
  containers: [{name: c, image: "nginx:1.29-alpine"}]
---
apiVersion: v1
kind: Pod
metadata:
  name: web-dev
  labels: {app: web, env: dev, tier: frontend}
spec:
  containers: [{name: c, image: "nginx:1.29-alpine"}]
---
apiVersion: v1
kind: Pod
metadata:
  name: cache-prod
  labels: {app: cache, env: prod}
spec:
  containers: [{name: c, image: "redis:8-alpine"}]
```

```bash
kubectl apply -f pods.yaml -n obj-labels
kubectl wait --for=condition=Ready pod --all -n obj-labels --timeout=80s
kubectl get pods -n obj-labels --show-labels
kubectl get pods -n obj-labels -L app,env         # chosen labels as columns
```

Add, change, remove:

```bash
kubectl label pod cache-prod tier=backend -n obj-labels            # add
kubectl label pod web-dev env=staging --overwrite -n obj-labels    # change needs --overwrite
kubectl label pod web-dev tier- -n obj-labels                      # remove: key and a minus
kubectl get pods -n obj-labels -L app,env,tier
```

Labels changed by hand are lost when the Pod is replaced. Put lasting labels in the manifest.

## Selectors on the command line

**Equality**: `=`, `==` (the same), `!=`.

**Set-based**: `in`, `notin`, `key` (exists), `!key` (does not exist).

```bash
kubectl get pods -n obj-labels -l app=web                          # web-prod, web-dev
kubectl get pods -n obj-labels -l app=web,env=prod                 # comma = AND
kubectl get pods -n obj-labels -l 'env in (prod, staging)'         # OR, but only for one key
kubectl get pods -n obj-labels -l 'tier'                           # has the key
kubectl get pods -n obj-labels -l '!tier'                          # does not have it
kubectl get pods -n obj-labels -l 'tier!=frontend'                 # careful, see below
```

- Quote selectors with `!`, spaces or brackets, or your shell reads them.
- `tier!=frontend` also returns objects with **no** `tier` label at all. Here that includes `web-dev`.
- There is no general OR between different keys.

`-l` works with most commands: `kubectl logs -l app=web`, `kubectl delete pod -l env=dev`. Run it with `get` before you use `delete`.

## Selectors in manifests

**Service**: a plain map, equality only.

```yaml
# file: service.yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:          # all of these must match
    app: web
    env: prod
  ports:
    - port: 80
```

```bash
kubectl apply -f service.yaml -n obj-labels
until kubectl get endpointslices -n obj-labels -l kubernetes.io/service-name=web \
  -o jsonpath='{.items[*].endpoints[*].targetRef.name}' | grep web-prod; do sleep 1; done
```

Only `web-prod` is behind the Service. Now change one label and watch the Pod leave:

```bash
kubectl label pod web-prod env=broken --overwrite -n obj-labels
until [ -z "$(kubectl get endpointslices -n obj-labels -l kubernetes.io/service-name=web \
  -o jsonpath='{.items[*].endpoints[*].targetRef.name}')" ]; do sleep 1; done
echo "no Pods behind the Service"
```

The Pod still runs; it just gets no traffic. This is a handy trick to keep a sick Pod for study. It is also the most common reason for "my Service does not work": **the selector and the labels don't match**.

**Deployment, ReplicaSet, DaemonSet**: `matchLabels` and `matchExpressions`, and all lines must be true.

```yaml
# file: deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  labels: {app: api}             # label of the Deployment itself
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api
    matchExpressions:
      - key: env
        operator: In             # In, NotIn, Exists, DoesNotExist
        values: [prod, staging]
  template:
    metadata:
      labels: {app: api, env: prod}   # labels of the Pods: must match the selector
    spec:
      containers:
        - name: api
          image: nginx:1.29-alpine
```

```bash
kubectl apply -f deployment.yaml -n obj-labels
kubectl rollout status deployment/api -n obj-labels --timeout=80s
kubectl get pods -n obj-labels -l app=api --show-labels
```

There are three places with labels here, and people mix them up:

| Place | For |
|---|---|
| `metadata.labels` | Finding the Deployment object |
| `spec.selector` | Which Pods it owns. **Can't be changed later** |
| `spec.template.metadata.labels` | Put on each new Pod. Must contain what the selector asks for |

Notice also the label `pod-template-hash` on the Pods. The Deployment adds it to tell versions apart. Don't touch it.

## Recommended labels

Tools such as Helm and dashboards understand these common keys:

| Key | Example |
|---|---|
| `app.kubernetes.io/name` | `mysql` |
| `app.kubernetes.io/instance` | `shop-db` |
| `app.kubernetes.io/version` | `"8.4"` |
| `app.kubernetes.io/component` | `database` |
| `app.kubernetes.io/part-of` | `shop` |
| `app.kubernetes.io/managed-by` | `Helm` |

Keep things that change with every release, such as the version, **out of selectors**.

## Labels or annotations?

| | Label | Annotation |
|---|---|---|
| Can you select by it? | **Yes** | No |
| Size | Value up to 63 characters | Can be large |
| For | Grouping and finding | Extra information for people and tools |
| Example | `env: prod` | `kubernetes.io/change-cause: "fix login bug"` |

```bash
kubectl annotate pod cache-prod contact="team-shop, ask in the shop channel" -n obj-labels
kubectl get pod cache-prod -n obj-labels -o jsonpath='{.metadata.annotations.contact}{"\n"}'
```

## Field selectors

They filter by a few built-in fields instead of labels:

```bash
kubectl get pods -A --field-selector=status.phase!=Running
```

## Common mistakes

- A typo in the Service selector. The Service exists, but has no endpoints and no error.
- Two Deployments with the **same selector** in one namespace, or a Service that is too wide (`app: web` matches prod and canary, which may even be what you want).
- Trying to change a Deployment's selector: "field is immutable". You must delete and create it again.
- Secrets or personal data in labels. Everyone who can list objects sees them.

## Clean up

```bash
kubectl delete namespace obj-labels
```

---

← [Nodes](07-nodes.md) | [Section overview](README.md) · [Quick view](notes.md) | [ReplicaSet](09-replicaset.md) →

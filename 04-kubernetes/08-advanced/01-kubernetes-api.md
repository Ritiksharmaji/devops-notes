# The Kubernetes API

> Part of **Advanced Kubernetes** (GeeksforGeeks Kubernetes tutorial, section 8). Notes are in my own words.

## What it is

The **Kubernetes API** is an HTTP API served by the **kube-apiserver**. It is the only door to the cluster state: `kubectl`, the dashboard, CI pipelines, the scheduler, the controllers and every kubelet all use it. Only the API server talks to etcd.

So "creating a Deployment" really means "sending an HTTP request with a Deployment object to the API server".

```text
kubectl / CI / controller
        |  HTTPS
        v
 authentication -> authorization -> admission -> validation -> etcd
  who are you?     may you do it?   change or     is it a       saved
                   (usually RBAC)   reject it     valid object?
```

Admission runs in two steps: **mutating** plugins may change the object (for example, add default limits), and **validating** ones may only accept or reject it. Read requests skip admission.

```bash
kubectl create namespace adv-api
```

## Groups, versions and kinds

Every manifest starts with `apiVersion` and `kind`. `apiVersion` is `group/version`; the old **core** group has no name, so it is only `v1`.

| `apiVersion` | Group | Kinds | URL starts with |
|---|---|---|---|
| `v1` | core | Pod, Service, ConfigMap, Secret, Namespace, Node | `/api/v1` |
| `apps/v1` | apps | Deployment, StatefulSet, DaemonSet, ReplicaSet | `/apis/apps/v1` |
| `batch/v1` | batch | Job, CronJob | `/apis/batch/v1` |
| `autoscaling/v2` | autoscaling | HorizontalPodAutoscaler | `/apis/autoscaling/v2` |
| `policy/v1` | policy | PodDisruptionBudget | `/apis/policy/v1` |
| `networking.k8s.io/v1` | networking.k8s.io | Ingress, NetworkPolicy | `/apis/networking.k8s.io/v1` |
| `rbac.authorization.k8s.io/v1` | rbac.authorization.k8s.io | Role, RoleBinding | `/apis/rbac.authorization.k8s.io/v1` |

- **Kind** is the type name in the manifest: `Deployment`.
- **Resource** is the name in the URL, lower case and plural: `deployments`. RBAC rules use this one.

You never have to remember them. Ask the cluster:

```bash
kubectl api-resources --api-group=apps          # kinds, short names, namespaced or not
kubectl api-versions                            # every group/version this cluster serves
kubectl explain deployment.spec.strategy        # documentation of one field
```

## Calling the API directly

URL pattern for namespaced objects:

```text
/apis/<group>/<version>/namespaces/<namespace>/<resource>/<name>
/api/v1/namespaces/<namespace>/<resource>/<name>          (core group)
```

| HTTP method | API verb (used in RBAC) | kubectl |
|---|---|---|
| GET one / list / with `?watch=1` | `get` / `list` / `watch` | `get`, `get -w` |
| POST | `create` | `create` |
| PUT | `update` | `replace` |
| PATCH | `patch` | `apply`, `patch` |
| DELETE | `delete` | `delete` |

`kubectl get --raw` sends a plain GET with your credentials:

```bash
kubectl get --raw /version
kubectl get --raw /api/v1/namespaces/adv-api/configmaps
```

`kubectl proxy` opens a local port and adds your credentials to each request, so `curl` works. Here one ConfigMap is created and read without any `kubectl apply`:

```bash
kubectl proxy --port=8001 >/dev/null &
trap "kill $!" EXIT
URL=http://127.0.0.1:8001/api/v1/namespaces/adv-api/configmaps
curl -s --retry 10 --retry-connrefused --retry-delay 1 -o /dev/null -w "list: %{http_code}\n" $URL
curl -s -o /dev/null -w "create: %{http_code}\n" -X POST -H "Content-Type: application/json" $URL \
  -d '{"apiVersion":"v1","kind":"ConfigMap","metadata":{"name":"from-curl"},"data":{"hello":"api"}}'
kubectl get configmap from-curl -n adv-api -o jsonpath='{.data.hello}{"\n"}'
```

The create call answers `201`. The proxy has **your** rights and asks for no password, so keep it on `127.0.0.1`.

To see which calls a kubectl command makes, add `-v=6`. That is the quickest way to learn the API.

Some objects have **subresources**, which are extra endpoints under one object: `/status`, `/scale`, `/log`, `/exec`, `/eviction`, `/resize`. RBAC treats them separately: reading logs needs `get` on `pods/log`.

## Version levels

| Level | Looks like | On by default? | Promise |
|---|---|---|---|
| **Alpha** | `v1alpha1` | No | May change or disappear at any time |
| **Beta** | `v1beta1` | No, except betas that are older than v1.22 | Served for a limited time after deprecation, then removed |
| **Stable (GA)** | `v1`, `v2` | Yes | Stays for the whole major version of Kubernetes |

The same object can be read through several versions. The API server converts between them, so changing a manifest from an old version to the new one does not recreate anything.

## Deprecation and removal

**Deprecated** means "still works, but plan to move". **Removed** means `kubectl apply` fails.

- A stable version may be marked deprecated, but it is not removed inside the same major version.
- A deprecated **beta** version is served for at least **9 months or 3 minor releases** more, whichever is longer.

Old tutorials break for exactly this reason:

| Old `apiVersion` | Object | Gone since | Use now |
|---|---|---|---|
| `extensions/v1beta1` | Deployment | 1.16 | `apps/v1` |
| `networking.k8s.io/v1beta1` | Ingress | 1.22 | `networking.k8s.io/v1` |
| `batch/v1beta1` | CronJob | 1.25 | `batch/v1` |
| `policy/v1beta1` | PodDisruptionBudget | 1.25 | `policy/v1` |
| `policy/v1beta1` | PodSecurityPolicy | 1.25 | Pod Security Admission |
| `autoscaling/v2beta2` | HorizontalPodAutoscaler | 1.26 | `autoscaling/v2` |

Before a cluster upgrade:

1. Read the **Deprecated API Migration Guide** on kubernetes.io for the target version.
2. Watch for `Warning: ... is deprecated` lines when you apply. Make CI fail on them with `--warnings-as-errors`.
3. Test the manifests on the server without saving them:

```bash
kubectl create deployment web --image=nginx:1.29-alpine -n adv-api --dry-run=client -o yaml > web.yaml
kubectl apply -f web.yaml --dry-run=server --warnings-as-errors
```

`--dry-run=client` only builds the object locally. `--dry-run=server` runs the full path (rights, admission, validation) but does not write to etcd.

The `kubectl convert` plugin, installed separately, rewrites an old file to a new version.

## Custom resources: adding your own kinds

A **CustomResourceDefinition (CRD)** teaches the API server a new kind. After that, `kubectl`, RBAC and watches work on it like on built-in ones.

```yaml
# file: crd.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: backupplans.notes.example.com     # must be <plural>.<group>
spec:
  group: notes.example.com
  scope: Namespaced
  names:
    plural: backupplans
    singular: backupplan
    kind: BackupPlan
    shortNames: [bp]
  versions:
    - name: v1
      served: true       # clients may use this version
      storage: true      # the version saved in etcd; exactly one
      schema:
        openAPIV3Schema:
          type: object
          required: [spec]
          properties:
            spec:
              type: object
              required: [database, schedule]
              properties:
                database: {type: string}
                schedule: {type: string}
                keep: {type: integer, minimum: 1, maximum: 30, default: 7}
      additionalPrinterColumns:
        - {name: Schedule, type: string, jsonPath: .spec.schedule}
        - {name: Keep, type: integer, jsonPath: .spec.keep}
```

```yaml
# file: plan.yaml
apiVersion: notes.example.com/v1
kind: BackupPlan
metadata:
  name: orders-nightly
spec:
  database: orders
  schedule: "0 2 * * *"
```

```bash
kubectl apply -f crd.yaml
kubectl wait --for=condition=Established crd/backupplans.notes.example.com --timeout=30s
kubectl apply -n adv-api -f plan.yaml
kubectl get bp -n adv-api
```

Output looks like this (example):

```text
NAME             SCHEDULE    KEEP
orders-nightly   0 2 * * *   7
```

`keep: 7` came from the schema default. The schema also rejects bad values:

```bash
kubectl patch bp orders-nightly -n adv-api --type=merge -p '{"spec":{"keep":99}}' || true
```

But **nothing makes a backup yet**. A CRD only stores data.

## Operators

An **operator** is a CRD plus a **controller**: a program, normally running as a Pod, that watches the custom objects and does the real work. It is the same loop the built-in controllers use:

```text
watch BackupPlan objects -> compare wanted and real state -> create a CronJob, fix it, update .status -> repeat
```

Good operators hold the knowledge of a human admin: failover, backup, version upgrades. Well-known ones are cert-manager (TLS certificates), the Prometheus Operator (monitoring), CloudNativePG (PostgreSQL) and Strimzi (Kafka).

Use an existing operator for complex stateful software. Write your own only if Deployments, Jobs and Helm can't do the job.

## Common mistakes

- Copying `apiVersion` from an old blog. Check it with `kubectl explain <kind>`.
- Expecting a CRD to do something without its controller.
- Deleting a CRD to "reinstall" it. That deletes **all objects of that kind** in every namespace.
- RBAC rules with the wrong group: Deployments are in `apps`, Pods in `""` (core).
- Exposing the API server or `kubectl proxy` to the internet.

## Clean up

```bash
kubectl delete crd backupplans.notes.example.com
kubectl delete namespace adv-api
```

---

[Section overview](README.md) · [Quick view](notes.md) | [Deployment strategies](02-deployment-strategies.md) →

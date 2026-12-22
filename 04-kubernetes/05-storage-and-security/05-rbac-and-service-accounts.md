# RBAC and ServiceAccounts (my addition)

> Part of **Storage and security** (GeeksforGeeks Kubernetes tutorial, section 5). Notes are in my own words.

## Two questions for every request

Everything in Kubernetes goes through the **API server**: your `kubectl`, the kubelet, a pod that asks for a list of pods. The server asks:

1. **Who are you?** (authentication) A user with a certificate or company login, or a pod with a token.
2. **Are you allowed to do this?** (authorization) This is **RBAC**, Role-Based Access Control.

```text
request --> authentication --> authorization (RBAC) --> admission (Pod Security, ...) --> saved in etcd
              401 if unknown      403 if not allowed       can still say no
```

## Users and ServiceAccounts

| | User | ServiceAccount |
|---|---|---|
| For | People | **Pods**, CI jobs, controllers |
| Stored in Kubernetes | **No**. There is no User object; names come from a certificate, OIDC or the cloud's IAM | Yes, `kind: ServiceAccount` |
| Belongs to a namespace | No | Yes |
| Full name in RBAC | `ritu@example.com` | `system:serviceaccount:NAMESPACE:NAME` |

Every namespace has a ServiceAccount called **`default`**. A pod that names no other one uses it. With RBAC on, it can do almost nothing, and that is good.

## The four RBAC objects

| | In one namespace | Whole cluster |
|---|---|---|
| **What** is allowed | **Role** | **ClusterRole** |
| **Who** gets it | **RoleBinding** | **ClusterRoleBinding** |

```text
subject (user, group, ServiceAccount) <-- RoleBinding --> Role = list of (apiGroups, resources, verbs)
```

- Rules only **allow**. There is no deny. Several bindings are added together.
- A **RoleBinding may point to a ClusterRole**. The rights then count only in the namespace of the binding. So you write one ClusterRole and use it in many namespaces.
- `roleRef` can't be changed later. Delete the binding and create it again.

| ClusterRole + … | Result |
|---|---|
| RoleBinding in `shop` | The rights, only in `shop` |
| ClusterRoleBinding | The rights in **all** namespaces, and on cluster objects such as nodes |

## Example: a pod that may read pods

```bash
kubectl create namespace rbac-demo
```

```yaml
# file: rbac.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pod-viewer
  namespace: rbac-demo
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: read-pods
  namespace: rbac-demo
rules:
  - apiGroups: [""]                  # "" = the core group: pods, services, secrets...
    resources: ["pods", "pods/log"]  # logs are a separate sub-resource
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-viewer-read-pods
  namespace: rbac-demo
subjects:
  - kind: ServiceAccount
    name: pod-viewer
    namespace: rbac-demo
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: read-pods
```

```bash
kubectl apply -f rbac.yaml
```

### Check it without a pod

`kubectl auth can-i` answers yes or no, and `--as` lets an admin ask for someone else:

```bash
SA=system:serviceaccount:rbac-demo:pod-viewer
kubectl auth can-i list pods      -n rbac-demo --as=$SA
kubectl auth can-i delete pods    -n rbac-demo --as=$SA || true
kubectl auth can-i list pods      -n default   --as=$SA || true
kubectl auth can-i get secrets    -n rbac-demo --as=$SA || true
kubectl auth can-i --list         -n rbac-demo --as=$SA
```

The first answer is `yes`, the next three are `no`. (`can-i` also returns exit code 1 for "no", so it works well in scripts.)

### Use it from a pod

```yaml
# file: viewer.yaml
apiVersion: v1
kind: Pod
metadata:
  name: viewer
  namespace: rbac-demo
spec:
  serviceAccountName: pod-viewer
  terminationGracePeriodSeconds: 1
  containers:
    - name: node
      image: node:22-alpine
      command: ["sleep", "3600"]
      env:
        - name: NODE_EXTRA_CA_CERTS     # trust the cluster's own certificate
          value: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
      resources:
        requests: {cpu: 20m, memory: 64Mi}
        limits: {memory: 128Mi}
```

```bash
kubectl apply -f viewer.yaml
kubectl wait --for=condition=Ready pod/viewer -n rbac-demo --timeout=180s
kubectl exec -n rbac-demo viewer -- node -e '
const fs = require("fs");
const dir = "/var/run/secrets/kubernetes.io/serviceaccount/";
const ns = fs.readFileSync(dir + "namespace", "utf8");
const token = fs.readFileSync(dir + "token", "utf8");
(async () => {
  for (const what of ["pods", "secrets"]) {
    const url = `https://kubernetes.default.svc/api/v1/namespaces/${ns}/${what}`;
    const r = await fetch(url, { headers: { authorization: "Bearer " + token } });
    console.log(what, r.status);
  }
})();'
```

Output looks like this (example):

```text
pods 200
secrets 403
```

In a real app use an official client library. It finds the token, the certificate and the address by itself.

## Tokens

Kubernetes puts three files into the pod at `/var/run/secrets/kubernetes.io/serviceaccount/`: `token`, `ca.crt` and `namespace`.

**What changed:** before v1.24, each ServiceAccount had a Secret with a token that **never expired**. Now the kubelet asks for a **short-lived** token that belongs to this one pod, replaces it before it expires, and it stops working when the pod is deleted.

For a script outside the cluster, ask for one yourself:

```bash
kubectl create token pod-viewer -n rbac-demo --duration=10m | cut -c1-12
```

(Only the first characters are shown. A token is a password.)

### No token for pods that don't need one

Most web apps never call the Kubernetes API. Then a stolen token is only a risk. Turn it off:

```yaml
# file: no-token.yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-token
  namespace: rbac-demo
spec:
  automountServiceAccountToken: false     # also possible on the ServiceAccount
  terminationGracePeriodSeconds: 1
  containers:
    - name: sh
      image: busybox:1.37
      command: ["sleep", "3600"]
      resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
```

```bash
kubectl apply -f no-token.yaml
kubectl wait --for=condition=Ready pod/no-token -n rbac-demo --timeout=120s
kubectl exec -n rbac-demo no-token -- ls /var/run/secrets/kubernetes.io 2>/dev/null || echo "no token here"
```

### ServiceAccounts and the cloud

A ServiceAccount can also be linked to a cloud role, so that the pod gets AWS rights **without any access key**: IRSA or EKS Pod Identity on AWS, Workload Identity on Google Cloud and Azure. Use this instead of putting AWS keys into a Secret.

## Writing rules

| Field | Examples |
|---|---|
| `apiGroups` | `""` core, `apps`, `batch`, `networking.k8s.io`, `rbac.authorization.k8s.io` |
| `resources` | `pods`, `deployments`, `pods/log`, `pods/exec`, `deployments/scale` |
| `verbs` | `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection` |
| `resourceNames` | Only these named objects |

Find the group of a resource with `kubectl api-resources`. The command line can write the YAML for you:

```bash
kubectl create role deployer -n rbac-demo --verb=get,list,watch,update,patch \
  --resource=deployments.apps --dry-run=client -o yaml
kubectl create rolebinding ci -n rbac-demo --role=deployer \
  --serviceaccount=rbac-demo:ci --dry-run=client -o yaml
```

One Secret only:

```yaml
# file: one-secret.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: read-db-secret
  namespace: rbac-demo
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["db"]
    verbs: ["get"]          # not "list": it would return the content too
```

## Ready-made ClusterRoles

| Name | Rights (use with a RoleBinding) |
|---|---|
| `view` | Read most things, **not** Secrets, roles or bindings |
| `edit` | Read and write most things, **including Secrets**; not roles |
| `admin` | `edit` + roles and bindings in the namespace |
| `cluster-admin` | Everything, everywhere |

```bash
kubectl create rolebinding ritu-view -n rbac-demo --clusterrole=view --user=ritu@example.com
kubectl auth can-i list deployments -n rbac-demo --as=ritu@example.com
kubectl auth can-i list secrets -n rbac-demo --as=ritu@example.com || true
```

## Rights that are bigger than they look

| Right | Why it is dangerous |
|---|---|
| `create` on `pods` (or Deployments, Jobs…) | Can mount any Secret and use any ServiceAccount of the namespace |
| `list` or `watch` on `secrets` | Returns all values |
| `create` on `pods/exec` | A shell in every pod |
| `escalate`, `bind`, `impersonate` | Can give itself more rights |
| `create` on `serviceaccounts/token` | Makes tokens for other accounts |
| `*` for verbs or resources | Also covers things that will be added later |

## Good habits

- One ServiceAccount per app, with only the rights it needs.
- Role + RoleBinding first. ClusterRoleBinding only with a reason.
- Bind **groups** of people, not single users.
- Keep `cluster-admin` for emergencies.
- Never give rights to the `default` ServiceAccount. Every pod without its own account would get them.

## Reading a 403

```text
Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:shop:default"
cannot list resource "pods" in API group "" in the namespace "shop"
```

The message contains everything you need for the rule: **who**, **verb**, **resource**, **group** and **namespace**. Here it also shows that somebody forgot `serviceAccountName`.

## Common mistakes

- `apiGroups: ["v1"]` or `["core"]` for pods. The core group is the empty string `""`.
- `apiGroups: [""]` for Deployments. They are in `apps`.
- RoleBinding in the wrong namespace. It must be in the namespace **of the resources**.
- Forgetting `namespace` for a ServiceAccount subject.
- `can-i` with a typing mistake in the name. RBAC does not check that the subject exists.
- Fixing a 403 with `cluster-admin`.

## Clean up

```bash
kubectl delete namespace rbac-demo
```

---

← [Working with Secrets](04-working-with-secrets.md) | [Section overview](README.md) · [Quick view](notes.md) | [Pod security](06-pod-security.md) →

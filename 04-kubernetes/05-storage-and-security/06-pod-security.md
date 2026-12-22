# Pod security (my addition)

> Part of **Storage and security** (GeeksforGeeks Kubernetes tutorial, section 5). Notes are in my own words.

## Why

Containers share the kernel of the node. Many images still run as **root**. If an attacker breaks into such an app, every extra right helps them to get out of the container and take the node, and with it all other pods there.

Two tools work together:

| Tool | Question | Who sets it |
|---|---|---|
| **securityContext** | How does **this** pod run? | Developer, in the pod YAML |
| **Pod Security Admission** (PSA) | What is **allowed** in this namespace? | Platform team, with labels on the namespace |

**What changed:** old tutorials use **PodSecurityPolicy**. It was removed in v1.25. Pod Security Admission is built in and replaces it.

## securityContext

You can set it for the whole **pod** and for each **container**. The container's value wins.

| Field | Level | Effect |
|---|---|---|
| `runAsNonRoot: true` | both | The kubelet refuses to start the container as user 0 |
| `runAsUser`, `runAsGroup` | both | Numeric user and group |
| `fsGroup` | pod | Extra group for all containers; volumes that support it are given to this group |
| `seccompProfile: {type: RuntimeDefault}` | both | Blocks rare and dangerous system calls |
| `allowPrivilegeEscalation: false` | container | No more rights through setuid programs such as `sudo` |
| `capabilities: {drop: [ALL]}` | container | Takes away the small pieces of root power |
| `readOnlyRootFilesystem: true` | container | An attacker can't write tools into the image |
| `privileged: true` | container | **Almost root on the node.** Never for apps |

### A hardened pod

```bash
kubectl create namespace podsec-demo
```

```yaml
# file: hardened.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hardened
  namespace: podsec-demo
spec:
  automountServiceAccountToken: false
  terminationGracePeriodSeconds: 1
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  volumes:
    - name: work
      emptyDir: {}
  containers:
    - name: web
      image: busybox:1.37
      command: ["sh", "-c", "echo hello > /work/index.html && exec httpd -f -p 8080 -h /work"]
      ports:
        - containerPort: 8080       # a non-root app uses a port above 1023
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - {name: work, mountPath: /work}   # the only place it can write to
      resources:
        requests: {cpu: 10m, memory: 16Mi}
        limits: {memory: 32Mi}
```

```bash
kubectl apply -f hardened.yaml
kubectl wait --for=condition=Ready pod/hardened -n podsec-demo --timeout=120s
kubectl exec -n podsec-demo hardened -- id
kubectl exec -n podsec-demo hardened -- sh -c 'touch /bin/evil || echo "root file system is read-only"'
kubectl exec -n podsec-demo hardened -- wget -qO- http://127.0.0.1:8080
```

It runs as user 10001, can't change the image's files, and still works. The pattern is always the same: **read-only root + an emptyDir for each folder the app must write to** (`/tmp`, a cache folder).

### What runAsNonRoot does

It is a check, not a change. It does not pick a user for you.

```yaml
# file: root-refused.yaml
apiVersion: v1
kind: Pod
metadata:
  name: root-refused
  namespace: podsec-demo
spec:
  securityContext:
    runAsNonRoot: true
  containers:
    - name: nginx
      image: nginx:1.29-alpine        # starts as root
      resources: {requests: {cpu: 10m, memory: 32Mi}, limits: {memory: 64Mi}}
```

```bash
kubectl apply -f root-refused.yaml
kubectl wait -n podsec-demo pod/root-refused --timeout=120s \
  --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=CreateContainerConfigError
kubectl get pod root-refused -n podsec-demo -o jsonpath='{.status.containerStatuses[0].state.waiting.message}{"\n"}'
```

The message says that the image will run as root. The fix is a proper image: a numeric `USER 10001` in the Dockerfile, or a non-root variant of the image. Use a **number**. With a user *name*, the kubelet can't tell whether it is root, and refuses too.

For the official `node` image, `runAsUser: 1000` (its `node` user) is enough in most cases.

## Pod Security Standards: three levels

| Level | Allows | For |
|---|---|---|
| **privileged** | Everything | System parts such as network plugins |
| **baseline** | A normal pod with default settings; no `privileged`, no host network, no `hostPath` | A minimum for all apps |
| **restricted** | Only hardened pods | Your apps, as the goal |

`restricted` asks for these settings on top of baseline:

- `runAsNonRoot: true`, and not `runAsUser: 0`
- `allowPrivilegeEscalation: false`
- `capabilities.drop: ["ALL"]` (only `NET_BIND_SERVICE` may be added back)
- `seccompProfile.type`: `RuntimeDefault` or `Localhost`
- only safe volume types: configMap, secret, emptyDir, PVC, projected and a few more

`readOnlyRootFilesystem` is **not** required, but it is a good idea.

## Pod Security Admission: labels on the namespace

| Mode | A pod that breaks the rules… |
|---|---|
| `enforce` | is **rejected** |
| `warn` | is accepted, and the user sees a warning |
| `audit` | is accepted, and it is noted in the audit log |

```yaml
# file: strict-ns.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: podsec-strict
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest   # or a fixed one, such as v1.38
    pod-security.kubernetes.io/warn: restricted
```

A plain nginx is refused, and the message lists every missing setting:

```bash
kubectl apply -f strict-ns.yaml
kubectl run plain -n podsec-strict --image=nginx:1.29-alpine || true
```

Output looks like this (example, shortened):

```text
Error from server (Forbidden): pods "plain" is forbidden: violates PodSecurity "restricted:latest":
allowPrivilegeEscalation != false …, unrestricted capabilities …, runAsNonRoot != true …, seccompProfile …
```

The hardened pod is welcome:

```bash
sed 's/namespace: podsec-demo/namespace: podsec-strict/' hardened.yaml | kubectl apply -f -
kubectl wait --for=condition=Ready pod/hardened -n podsec-strict --timeout=120s
```

### The Deployment trap

`enforce` looks at **pods**, not at Deployments. So the Deployment is created, with a warning at most, and then **no pod appears**:

```bash
kubectl create deployment plain -n podsec-strict --image=nginx:1.29-alpine
kubectl wait --for=condition=ReplicaFailure deployment/plain -n podsec-strict --timeout=60s
kubectl get deployment plain -n podsec-strict
kubectl get events -n podsec-strict --field-selector reason=FailedCreate | tail -2
```

If a Deployment stays at `0/1` and there is no pod at all, look at the events of the ReplicaSet. Set `warn` together with `enforce`, so people see the problem at `kubectl apply`.

### Bring it to an existing namespace

1. Ask what would break. This changes nothing; it only prints a warning about running pods that don't fit, here `root-refused`:

```bash
kubectl label --dry-run=server --overwrite namespace podsec-demo \
  pod-security.kubernetes.io/enforce=restricted
```

2. Set `warn` and `audit` to `restricted`, and `enforce` to `baseline`.
3. Fix the apps, then raise `enforce`.

Running pods are not stopped when you add a label. Only new pods are checked.

## When you need more

- **User namespaces** (`hostUsers: false` in the pod spec, stable since v1.36): root inside the container is a normal, powerless user on the node. It needs support from the node's kernel and container runtime.
- **Own rules**, such as "images only from our registry": **ValidatingAdmissionPolicy** (built in), or the add-ons Kyverno and OPA Gatekeeper.
- **Stronger walls**: gVisor or Kata Containers, chosen with a `RuntimeClass`.

## Checklist for an app

- [ ] Small image with a fixed tag, scanned for known problems
- [ ] Runs as a non-root user with a number
- [ ] `allowPrivilegeEscalation: false`, all capabilities dropped, seccomp `RuntimeDefault`
- [ ] Read-only root file system
- [ ] No ServiceAccount token, if it doesn't call the API
- [ ] CPU and memory requests, and a memory limit
- [ ] Secrets as files, not in the image
- [ ] A [NetworkPolicy](../04-services-and-networking/README.md)

## Common mistakes

- `privileged: true` to fix a permission problem.
- Setting `capabilities` or `readOnlyRootFilesystem` at pod level. They exist only for **containers**, and the API rejects them.
- Hardening the main container and forgetting **init containers** and sidecars.
- A non-root app that tries to write to a volume without `fsGroup`.
- Labelling `kube-system` as `restricted`. System pods can't start any more.
- An app user who may edit namespace labels. They can switch the protection off.

## Clean up

```bash
kubectl delete namespace podsec-demo podsec-strict
```

---

← [RBAC and ServiceAccounts](05-rbac-and-service-accounts.md) | [Section overview](README.md) · [Quick view](notes.md)

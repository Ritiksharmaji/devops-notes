# Kubernetes — quick review

The whole of Kubernetes on one page. Each part links to its full notes. New here? Start from the [index](README.md).

## The big idea

**You write what you want in YAML. Controllers compare it with what is there, and fix the difference, again and again.**

```
kubectl apply ──► API server ──► etcd (stores the desired state)
                      │
        ┌─────────────┼──────────────────┐
        ▼             ▼                  ▼
   controllers    scheduler       kubelet on each node
   (keep counts)  (pick a node)   (start containers through containerd)
```

| Control plane | Node |
|---|---|
| API server: the only door | kubelet: runs the Pods |
| etcd: the database | container runtime: containerd or CRI-O |
| scheduler: chooses the node | kube-proxy (or the network plugin): Service traffic |
| controller manager: the fixing loops | |

Full notes: [basics](01-basics/README.md)

## Which object do I need?

| I want to… | Use |
|---|---|
| Run a stateless app, update and roll back | **Deployment** (makes ReplicaSets, which make Pods) |
| Run a database with stable names and disks | **StatefulSet** |
| Run one Pod on every node (logs, monitoring) | **DaemonSet** |
| Run something once / on a schedule | **Job** / **CronJob** |
| Give Pods one stable name | **Service** |
| Route HTTP by host and path | **Gateway API** (or Ingress) |
| Store settings / sensitive values | **ConfigMap** / **Secret** |
| Keep data | **PersistentVolumeClaim** |
| Scale on load | **HorizontalPodAutoscaler** |

Never run a bare Pod for a real app: nothing replaces it when its node dies.

Full notes: [objects](02-objects/README.md)

## One app in YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}          # must match the selector
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          ports: [{containerPort: 80}]
          envFrom:
            - configMapRef: {name: web-config}
          resources:
            requests: {cpu: 50m, memory: 64Mi}
            limits: {memory: 128Mi}
          readinessProbe:
            httpGet: {path: /, port: 80}
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: {app: web}            # finds the Pods by label
  ports: [{port: 80, targetPort: 80}]
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
data:
  LOG_LEVEL: info
```

## kubectl every day

```bash
# no-run  (templates)
kubectl config current-context                 # which cluster am I on? check first
kubectl apply -f k8s/                          # create or update from files
kubectl diff -f k8s/                           # what would change
kubectl get pods -o wide                       # state, node, IP
kubectl describe pod POD                       # events at the bottom: the reason
kubectl logs POD --previous                    # logs of the crashed container
kubectl exec -it POD -- sh                     # shell inside
kubectl port-forward svc/web 8080:80           # reach it from the laptop
kubectl rollout status deployment/web          # follow an update
kubectl rollout undo deployment/web            # go back one version
kubectl scale deployment/web --replicas=5
kubectl explain deployment.spec.strategy       # built-in docs
```

Full notes: [kubectl](06-kubectl/README.md)

## Networking

| Service type | Reached from |
|---|---|
| **ClusterIP** (default) | Inside the cluster only |
| **NodePort** | Every node's IP, port 30000–32767 |
| **LoadBalancer** | A public address made by the cloud |
| Headless (`clusterIP: None`) | DNS gives the Pod IPs directly; used with StatefulSets |

- DNS name: `web` in the same namespace, `web.shop` from another, `web.shop.svc.cluster.local` in full.
- `port` = the Service's port. `targetPort` = the container's port.
- Without a **NetworkPolicy**, every Pod can talk to every Pod. The network plugin must support policies, or they do nothing.

Full notes: [services and networking](04-services-and-networking/README.md), [load balancing](07-load-balancing-and-configuration/README.md)

## Settings, secrets and storage

- ConfigMap and Secret as **environment variables**: fixed until the Pod restarts. As **files**: updated by themselves after a short time, except with `subPath`.
- A Secret is **base64, not encrypted**. Protect it with RBAC and encryption at rest, and keep it out of Git.
- `emptyDir` lives as long as the Pod. A **PVC** outlives the Pod.
- **RBAC:** Role + RoleBinding for one namespace, ClusterRole + ClusterRoleBinding for the whole cluster. Give the least rights.
- Run as non-root, drop capabilities, and turn on **Pod Security Admission** for the namespace.

Full notes: [storage and security](05-storage-and-security/README.md), [configuration](07-load-balancing-and-configuration/README.md)

## Where Pods go

| Tool | Says |
|---|---|
| `nodeSelector`, node affinity | The Pod wants this kind of node |
| Taint + toleration | The node refuses Pods, except those that tolerate it |
| Pod anti-affinity, topology spread | Keep copies on different nodes or zones |
| Priority class | Who goes first, and who may be evicted |

Full notes: [scheduling](03-scheduling/README.md)

## Health, resources and updates

| Probe | If it fails |
|---|---|
| **startup** | The container restarts; the other probes wait for it to pass first |
| **liveness** | The container restarts |
| **readiness** | No restart; only removed from the Service |

Never check the database in a liveness probe: one database blip restarts every Pod.

| | Request | Limit |
|---|---|---|
| Meaning | Reserved; used by the scheduler | Maximum |
| Going over | – | CPU: slowed down. Memory: **killed** (`OOMKilled`, exit 137) |

| Update strategy | Idea |
|---|---|
| Rolling (default) | Replace Pods step by step |
| Recreate | Stop all, then start; has downtime |
| Blue/green | Run both, then switch the Service |
| Canary | A small share of traffic first |

**No lost requests during an update:** readiness probe + a short `preStop` sleep + the app handles `SIGTERM`.

Full notes: [advanced](08-advanced/README.md)

## When it breaks

| Status | Usual cause | Look at |
|---|---|---|
| `Pending` | Not enough CPU/memory, a taint, or an unbound PVC | `kubectl describe pod` events |
| `ImagePullBackOff` | Wrong name or tag, or a private image without credentials | events |
| `CrashLoopBackOff` | The app exits at start | `kubectl logs --previous` |
| `OOMKilled` | Over the memory limit | raise the limit or fix the leak |
| `CreateContainerConfigError` | Missing ConfigMap or Secret | events |
| Running but not `READY` | Readiness probe fails | events, probe path and port |
| Service doesn't answer | Labels don't match, or wrong `targetPort` | `kubectl get endpointslices` |

**Order to debug:** `get` → `describe` → `logs` → `exec` or `debug`.

Full notes: [troubleshooting](09-projects-and-practice/04-troubleshooting-guide.md)

## What old tutorials get wrong

| Old | Now |
|---|---|
| Docker runs the containers (dockershim) | containerd or CRI-O. Your Docker images still work |
| `master` node | `control-plane` |
| ReplicationController | Deployment |
| PodSecurityPolicy | Pod Security Admission |
| ingress-nginx as the standard choice | Retired; look at Gateway API |
| Endpoints | EndpointSlices |

## Ten lines to remember

1. Desired state in Git, applied with `kubectl apply`.
2. Pods are temporary; Services are stable.
3. Labels connect everything. One wrong label, and nothing finds anything.
4. Deployment for stateless, StatefulSet for stateful.
5. Always set requests, and a memory limit.
6. Readiness stops traffic; liveness restarts.
7. A Secret is not encrypted by default.
8. One public door (Gateway or Ingress), and ClusterIP for the rest.
9. At least 2 replicas on different nodes, plus a PodDisruptionBudget.
10. The answer is usually in the events of `kubectl describe`.

## Test yourself

35 questions with answers: [interview questions](09-projects-and-practice/05-interview-questions.md). Each section's `notes.md` also ends with practice questions.

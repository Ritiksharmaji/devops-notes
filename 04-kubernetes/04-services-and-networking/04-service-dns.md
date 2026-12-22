# Service DNS

> Part of **Services and networking** (GeeksforGeeks Kubernetes tutorial, section 4). Notes are in my own words.

## What it is and why it exists

A Service has a stable IP, but you still don't want IPs in your config. The cluster runs its own DNS server, normally **CoreDNS**. It watches the Kubernetes API and creates a record for **every Service**. So your app connects to `http://api` or `postgres:5432`, in every environment.

```text
app asks "api"  ->  CoreDNS  ->  10.96.12.201 (ClusterIP)  ->  a ready pod
```

**What changed:** the older server was called **kube-dns**. CoreDNS replaced it, but its Service in `kube-system` usually still has the name `kube-dns`, so that old settings keep working.

## The full name

```text
api . shop . svc . cluster.local
 |     |      |         |
 |     |      |         cluster domain (default, can be changed)
 |     |      "this is a Service"
 |     namespace
 Service name
```

| You are in | You want | Write |
|---|---|---|
| namespace `shop` | `api` in `shop` | `api` |
| namespace `shop` | `api` in `billing` | `api.billing` |
| anywhere | the full name | `api.shop.svc.cluster.local` |

A short name is looked up **only in the pod's own namespace**. This is the usual reason for "it works in dev, but not from the other namespace".

## Try it

```bash
kubectl create namespace dns-a
kubectl create namespace dns-b
```

```yaml
# file: dns.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: dns-a
spec:
  replicas: 2
  selector:
    matchLabels: {app: api}
  template:
    metadata:
      labels: {app: api}
    spec:
      containers:
        - name: nginx
          image: nginx:1.29-alpine
          ports:
            - {name: http, containerPort: 80}
          readinessProbe:
            httpGet: {path: /, port: http}
          resources:
            requests: {cpu: 20m, memory: 32Mi}
            limits: {memory: 64Mi}
---
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: dns-a
spec:
  selector: {app: api}
  ports:
    - {name: http, port: 80, targetPort: http}
---
apiVersion: v1
kind: Service
metadata:
  name: api-headless
  namespace: dns-a
spec:
  clusterIP: None
  selector: {app: api}
  ports:
    - {name: http, port: 80}
---
apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: dns-b            # another namespace
spec:
  terminationGracePeriodSeconds: 1
  containers:
    - name: node
      image: node:22-alpine
      command: ["sleep", "3600"]
      resources:
        requests: {cpu: 20m, memory: 64Mi}
        limits: {memory: 128Mi}
```

```bash
kubectl apply -f dns.yaml
kubectl rollout status deployment/api -n dns-a --timeout=120s
kubectl wait --for=condition=Ready pod/client -n dns-b --timeout=180s
```

From `dns-b`, the short name fails, and the name with the namespace works:

```bash
kubectl exec -n dns-b client -- getent hosts api || echo "api: not found from dns-b"
kubectl exec -n dns-b client -- getent hosts api.dns-a
```

## How short names work: resolv.conf

```bash
kubectl exec -n dns-b client -- cat /etc/resolv.conf
```

Output looks like this (example):

```text
search dns-b.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

- **nameserver**: the ClusterIP of the cluster DNS Service.
- **search**: endings to try for short names. The first one is the pod's own namespace.
- **ndots:5**: a name with **fewer than 5 dots** is tried with the search endings first.

The kubelet writes this file for each pod.

**Side effect of `ndots:5`:** `api.stripe.com` has only 2 dots. So the pod first asks for `api.stripe.com.dns-b.svc.cluster.local` and so on, and gets some "not found" answers before the real one. For apps that make very many external calls, two cures:

- write the name with a **final dot** (`api.stripe.com.`), which means "this is complete" (some HTTP servers and TLS clients don't like it), or
- lower the value in the pod:

```yaml
# file: ndots.yaml
apiVersion: v1
kind: Pod
metadata:
  name: few-dots
  namespace: dns-b
spec:
  terminationGracePeriodSeconds: 1
  dnsConfig:
    options:
      - {name: ndots, value: "2"}
  containers:
    - name: sh
      image: busybox:1.37
      command: ["sleep", "3600"]
      resources:
        requests: {cpu: 10m, memory: 16Mi}
        limits: {memory: 32Mi}
```

```bash
kubectl apply -f ndots.yaml
kubectl wait --for=condition=Ready pod/few-dots -n dns-b --timeout=120s
kubectl exec -n dns-b few-dots -- grep ndots /etc/resolv.conf
```

With `ndots:2`, `api.dns-a` still works, because it has only one dot.

## Record types

| Record | Name | Answer |
|---|---|---|
| **A / AAAA**, normal Service | `api.dns-a.svc.cluster.local` | The one ClusterIP |
| **A / AAAA**, headless Service | `api-headless.dns-a.svc.cluster.local` | The IPs of **all ready pods** |
| **SRV**, named ports | `_http._tcp.api.dns-a.svc.cluster.local` | Port number + host name |
| **CNAME**, ExternalName | `billing-db.shop.svc.cluster.local` | The outside name |
| Pod of a StatefulSet | `db-0.db.shop.svc.cluster.local` | The IP of that one pod |

```bash
kubectl exec -n dns-b client -- node -e '
const dns = require("node:dns/promises");
(async () => {
  console.log("normal  ", await dns.resolve4("api.dns-a.svc.cluster.local"));
  console.log("headless", await dns.resolve4("api-headless.dns-a.svc.cluster.local"));
  console.log("srv     ", await dns.resolveSrv("_http._tcp.api.dns-a.svc.cluster.local"));
})();'
```

Output looks like this (example):

```text
normal   [ '10.96.12.201' ]
headless [ '10.244.0.8', '10.244.0.9' ]
srv      [ { name: 'api.dns-a.svc.cluster.local', port: 80, priority: 0, weight: 100 } ]
```

The per-pod name (`db-0.db...`) needs a **headless** Service, and pods that have a hostname and a subdomain. A StatefulSet sets both for you.

## The older way: environment variables

When a container starts, the kubelet also adds variables for the Services that **already exist** in its namespace, such as `API_SERVICE_HOST` and `API_SERVICE_PORT`. A Service created later is missing, so use DNS.

There is one trap. A Service named `redis` adds `REDIS_PORT=tcp://10.96.3.4:6379`. If your app reads `REDIS_PORT` and expects a number, it breaks. Rename your variable, or set `enableServiceLinks: false` in the pod spec.

## pod dnsPolicy

| Value | Meaning |
|---|---|
| `ClusterFirst` | **What pods get if you set nothing.** Cluster DNS; other names go on to the upstream DNS |
| `Default` | Use the node's DNS. Despite the name, it is **not** the default |
| `ClusterFirstWithHostNet` | Needed for cluster names when the pod uses `hostNetwork: true` |
| `None` | Only what you write in `dnsConfig` |

## Troubleshooting

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl get service kube-dns -n kube-system
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=5
```

The label and the name `kube-dns` are the common ones; some distributions use others.

| What you see | Meaning |
|---|---|
| `ENOTFOUND` / `NXDOMAIN` | Wrong name or wrong namespace. DNS itself works |
| `EAI_AGAIN` / timeout | DNS can't be reached. CoreDNS is down, or a NetworkPolicy blocks port 53 |
| Name resolves, `ECONNREFUSED` or timeout | Not a DNS problem. Check endpoints and `targetPort` |

Settings of CoreDNS are in the ConfigMap `coredns` in `kube-system` (a **Corefile**), for example to send `corp.example.com` to a company DNS server.

## Common mistakes

- Using a short name across namespaces.
- Testing the short name with a tiny image's `nslookup` and trusting the result. Some versions ignore the search list. Test with the full name, or with the app itself.
- Hard-coding `cluster.local`. Most clusters use it, but `api.billing` works everywhere.
- Caching DNS for ever in a client of a **headless** Service. Pod IPs change.
- Blocking egress and forgetting DNS (see [NetworkPolicies](05-network-policies.md)).

## Clean up

```bash
kubectl delete namespace dns-a dns-b
```

---

← [ClusterIP vs NodePort](03-clusterip-vs-nodeport.md) | [Section overview](README.md) · [Quick view](notes.md) | [Network policies](05-network-policies.md) →

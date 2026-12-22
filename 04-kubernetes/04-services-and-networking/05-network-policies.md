# Network policies

> Part of **Services and networking** (GeeksforGeeks Kubernetes tutorial, section 4). Notes are in my own words.

## The problem

By default a Kubernetes cluster is **flat**: every pod can open a connection to every other pod, in every namespace. If somebody breaks into your blog pod, they can try the payments database directly.

A **NetworkPolicy** is a firewall rule for pods. You choose pods by **labels**, not by IP, and say who may connect to them (**ingress**) and where they may connect to (**egress**).

## You need a network plugin that supports it

Kubernetes only **stores** the policy. The **CNI plugin** has to enforce it. If the plugin doesn't support it, `kubectl apply` succeeds and **nothing is blocked**. There is no warning.

| Cluster | Works? |
|---|---|
| Calico, Cilium | Yes |
| kind (v0.24 or newer) | Yes, with its built-in network |
| minikube, default network | **No**. Start it with `minikube start --cni calico` |
| k3s | Yes, it includes a network policy controller |
| Plain Flannel | No |
| Managed clouds | Depends on the plugin and settings. Check, then **test** |

## The rules of the game

1. A pod with **no** policy accepts and sends everything.
2. When a policy selects a pod for a direction, that pod is **isolated** in that direction: everything not allowed is blocked.
3. Policies only **allow**. There is no "deny" rule and no order. Several policies are **added together**.
4. A connection needs both sides: **egress** of the sender and **ingress** of the receiver must allow it.
5. **Replies** to an allowed connection are always allowed.
6. Traffic from the pod's own node is always allowed (health probes need this).

## Anatomy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: example
  namespace: shop            # works only on pods in this namespace
spec:
  podSelector:               # WHICH pods does it protect? {} = all in the namespace
    matchLabels: {app: api}
  policyTypes: [Ingress, Egress]
  ingress:
    - from:                  # who may come in
        - podSelector: {matchLabels: {app: web}}
      ports:                 # and to which port of the pod
        - {protocol: TCP, port: 8080}
  egress:
    - to:
        - podSelector: {matchLabels: {app: db}}
      ports:
        - {protocol: TCP, port: 6379}
```

`port` here is the **pod's** port (the `targetPort`), not the Service's port.

## Lab: web → api → db

We want exactly these two arrows and nothing else.

```text
web  ---8080--->  api  ---6379--->  db
 |                                   ^
 +------------ must fail ------------+
```

```bash
kubectl create namespace netpol-demo
```

```yaml
# file: apps.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: netpol-demo
  labels: {app: web}
spec:
  terminationGracePeriodSeconds: 1
  containers:
    - name: sh
      image: busybox:1.37
      command: ["sleep", "3600"]
      resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
---
apiVersion: v1
kind: Pod
metadata:
  name: api
  namespace: netpol-demo
  labels: {app: api}
spec:
  terminationGracePeriodSeconds: 1
  containers:
    - name: httpd
      image: busybox:1.37
      command: ["sh", "-c", "mkdir /www && echo api-ok > /www/index.html && exec httpd -f -p 8080 -h /www"]
      resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
---
apiVersion: v1
kind: Pod
metadata:
  name: db
  namespace: netpol-demo
  labels: {app: db}
spec:
  containers:
    - name: redis
      image: redis:8-alpine
      resources: {requests: {cpu: 20m, memory: 32Mi}, limits: {memory: 128Mi}}
---
apiVersion: v1
kind: Service
metadata: {name: api, namespace: netpol-demo}
spec:
  selector: {app: api}
  ports: [{port: 80, targetPort: 8080}]
---
apiVersion: v1
kind: Service
metadata: {name: db, namespace: netpol-demo}
spec:
  selector: {app: db}
  ports: [{port: 6379}]
```

```bash
kubectl apply -f apps.yaml
kubectl wait --for=condition=Ready pod --all -n netpol-demo --timeout=180s
```

Before any policy, both calls work. The second one is what we don't want:

```bash
kubectl exec -n netpol-demo web -- sh -c 'until wget -T 3 -qO- http://api; do sleep 1; done'
kubectl exec -n netpol-demo web -- sh -c 'nc -z -w 3 db 6379 && echo "web -> db: OPEN"'
```

### Step 1: deny everything

An empty `podSelector` means all pods. Both types are listed, and there are no rules, so nothing is allowed.

```yaml
# file: default-deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: netpol-demo
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```

```bash
kubectl apply -f default-deny.yaml
kubectl exec -n netpol-demo web -- sh -c '
  for i in $(seq 1 15); do
    wget -T 2 -q -O /dev/null http://api || { echo "web -> api: blocked"; exit 0; }
    sleep 1
  done
  echo "still open: this cluster does not enforce NetworkPolicy"'
```

The loop is there because the plugin needs a moment to apply the rule.

### Step 2: allow DNS

Deny-all egress also blocks **DNS**, so even names stop working. Everyone forgets this once. Allow it for all pods:

```yaml
# file: allow-dns.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: netpol-demo
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system   # set on every namespace automatically
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - {protocol: UDP, port: 53}
        - {protocol: TCP, port: 53}
```

### Step 3: allow only the two arrows

Each arrow needs egress on the sender and ingress on the receiver.

```yaml
# file: allow-app.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: web, namespace: netpol-demo}
spec:
  podSelector: {matchLabels: {app: web}}
  policyTypes: [Egress]
  egress:
    - to: [{podSelector: {matchLabels: {app: api}}}]
      ports: [{protocol: TCP, port: 8080}]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: api, namespace: netpol-demo}
spec:
  podSelector: {matchLabels: {app: api}}
  policyTypes: [Ingress, Egress]
  ingress:
    - from: [{podSelector: {matchLabels: {app: web}}}]
      ports: [{protocol: TCP, port: 8080}]
  egress:
    - to: [{podSelector: {matchLabels: {app: db}}}]
      ports: [{protocol: TCP, port: 6379}]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: db, namespace: netpol-demo}
spec:
  podSelector: {matchLabels: {app: db}}
  policyTypes: [Ingress]
  ingress:
    - from: [{podSelector: {matchLabels: {app: api}}}]
      ports: [{protocol: TCP, port: 6379}]
```

```bash
kubectl apply -f allow-dns.yaml -f allow-app.yaml
kubectl exec -n netpol-demo web -- sh -c 'until wget -T 3 -qO- http://api; do sleep 1; done'
kubectl exec -n netpol-demo api -- sh -c 'until nc -z -w 3 db 6379; do sleep 1; done; echo "api -> db: open"'
kubectl exec -n netpol-demo web -- sh -c 'nc -z -w 3 db 6379 && echo "web -> db: OPEN" || echo "web -> db: blocked"'
```

On a cluster that enforces policies, the last line says `blocked`.

```bash
kubectl get networkpolicy -n netpol-demo
kubectl describe networkpolicy api -n netpol-demo
```

`describe` explains the rules in words. Use it whenever you are unsure how YAML was understood.

## The dash that changes everything: AND or OR

```yaml
# AND: pods with app=grafana, inside namespaces with team=ops
from:
  - namespaceSelector: {matchLabels: {team: ops}}
    podSelector: {matchLabels: {app: grafana}}
```

```yaml
# OR: every pod in namespaces with team=ops, plus app=grafana pods in MY namespace
from:
  - namespaceSelector: {matchLabels: {team: ops}}
  - podSelector: {matchLabels: {app: grafana}}
```

One extra `-` opens the door to a whole namespace.

| Selector alone | Selects |
|---|---|
| `podSelector` | Pods in the **policy's own** namespace |
| `namespaceSelector` | **All** pods in the matching namespaces |
| both in one item | Those pods in those namespaces |
| `ipBlock` | IP ranges, meant for addresses **outside** the cluster |

## More patterns

Allow the internet, but not private networks or the cloud metadata address:

```yaml
# file: internet-only.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-to-internet
  namespace: netpol-demo
spec:
  podSelector: {matchLabels: {app: api}}
  policyTypes: [Egress]
  egress:
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except: [10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 169.254.169.254/32]
      ports: [{protocol: TCP, port: 443}]
```

```bash
kubectl apply -f internet-only.yaml
kubectl get networkpolicy api-to-internet -n netpol-demo
```

| Rule | Meaning |
|---|---|
| `ingress: []` or no `ingress` | Allow nothing in |
| `ingress: [{}]` | Allow **everything** in |
| `port: 8000` + `endPort: 8100` | A port range |

## What it can't do

- No rules by **domain name** (`api.stripe.com`), HTTP path or method. Some plugins, such as Cilium, add this with their own objects.
- No TLS and no login. It is a layer 3/4 filter.
- No logging of blocked traffic in the standard API.
- No explicit deny rule.
- Behaviour for `ping` (ICMP) is not defined. Test with TCP.

## Common mistakes

- Applying a policy on a cluster that doesn't enforce it, and feeling safe.
- Forgetting DNS after a default-deny egress.
- Using the Service port instead of the pod port.
- Forgetting to let the **ingress controller's namespace** reach your web pods. Then the site returns 502 or 504.
- Writing the policy in the wrong namespace.
- Allowing pods by `ipBlock`. Pod IPs change.

## Clean up

```bash
kubectl delete namespace netpol-demo
```

---

← [Service DNS](04-service-dns.md) | [Section overview](README.md) · [Quick view](notes.md) | [Ingress and Gateway API](06-ingress-and-gateway-api.md) →

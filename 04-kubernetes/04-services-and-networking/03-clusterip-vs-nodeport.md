# ClusterIP vs NodePort (and the other types)

> Part of **Services and networking** (GeeksforGeeks Kubernetes tutorial, section 4). Notes are in my own words.

## The short answer

- **ClusterIP**: for traffic **inside** the cluster. It is the default, and most Services should stay this way.
- **NodePort**: ClusterIP **plus** a port on every node, so that traffic from **outside** can come in.

NodePort does not replace ClusterIP. It adds to it, and **LoadBalancer** normally adds one more layer on top.

```text
LoadBalancer  =  external load balancer
                   + NodePort  =  a port on every node
                                    + ClusterIP  =  internal virtual IP
                                                      + EndpointSlices  =  pods
```

(Some cloud load balancers send traffic straight to the pods and skip the node port.)

## Side by side

| | ClusterIP | NodePort | LoadBalancer | ExternalName |
|---|---|---|---|---|
| Reachable from outside | No | Yes, node IP + port | Yes, its own IP or name | – |
| Address you use | `name:port` | `nodeIP:30000–32767` | `lb-address:port` | A DNS alias |
| Has a ClusterIP | Yes | Yes | Yes | No |
| Load balances over pods | Yes | Yes | Yes | No |
| Extra cost | None | None | Usually one cloud load balancer each | None |
| Typical use | APIs, databases, caches | Local tests, bare metal | Public TCP/UDP, or the entry of an Ingress/Gateway | Outside database |

## See both on one app

```bash
kubectl create namespace compare-demo
```

```yaml
# file: compare.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: compare-demo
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
            - containerPort: 80
          readinessProbe:
            httpGet: {path: /, port: 80}
          resources:
            requests: {cpu: 20m, memory: 32Mi}
            limits: {memory: 64Mi}
---
apiVersion: v1
kind: Service
metadata:
  name: api-internal
  namespace: compare-demo
spec:
  selector: {app: api}
  ports:
    - port: 80
---
apiVersion: v1
kind: Service
metadata:
  name: api-node
  namespace: compare-demo
spec:
  type: NodePort
  selector: {app: api}
  ports:
    - port: 80
```

```bash
kubectl apply -f compare.yaml
kubectl rollout status deployment/api -n compare-demo --timeout=120s
kubectl get service -n compare-demo
```

Output looks like this (example):

```text
NAME           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
api-internal   ClusterIP   10.96.12.201    <none>        80/TCP         9s
api-node       NodePort    10.96.77.140    <none>        80:31874/TCP   9s
```

Two things to notice: **both** have a ClusterIP, and only the second has a port after the colon. Two Services may point at the same pods.

Now call the app in all three ways from a pod:

```bash
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
NODE_PORT=$(kubectl get service api-node -n compare-demo -o jsonpath='{.spec.ports[0].nodePort}')
kubectl run probe -n compare-demo --rm -i --restart=Never --image=busybox:1.37 -- sh -c "
  for url in http://api-internal http://api-node http://$NODE_IP:$NODE_PORT; do
    until wget -q -T 2 -O /dev/null \$url; do sleep 1; done
    echo \"ok  \$url\"
  done"
```

## Changing the type

You can change a live Service. The ClusterIP stays the same.

```bash
kubectl patch service api-internal -n compare-demo -p '{"spec":{"type":"NodePort"}}'
kubectl get service api-internal -n compare-demo
kubectl patch service api-internal -n compare-demo -p '{"spec":{"type":"ClusterIP"}}'
kubectl get service api-internal -n compare-demo
```

In real projects, change the YAML file and apply it, so that Git and the cluster say the same.

## Which one should I use?

```text
Only other pods call it?                         -> ClusterIP
Web app or HTTP API for users?                   -> ClusterIP + Ingress / Gateway in front
Public non-HTTP service (TCP/UDP) in the cloud?  -> LoadBalancer
Bare metal, or a quick test on a local cluster?  -> NodePort
I only want to look at it from my laptop?        -> ClusterIP + kubectl port-forward
Give an outside database a local name?           -> ExternalName, or a Service without selector
Need the address of every single pod?            -> headless (clusterIP: None)
```

A typical web project: **one** public entry (load balancer + Ingress or Gateway), and ClusterIP for everything else.

```text
internet -> load balancer -> ingress/gateway -> web (ClusterIP)
                                             -> api (ClusterIP) -> postgres (ClusterIP)
                                                                -> redis    (ClusterIP)
```

## Security view

- A ClusterIP is not reachable from the internet, but it is **open to every pod in the cluster**, in all namespaces. To limit that you need a [NetworkPolicy](05-network-policies.md).
- A NodePort is open on **all** nodes. On cloud nodes with public IPs, the firewall is the only thing between it and the internet.
- Never use NodePort for a database "just to connect with a GUI". Use `kubectl port-forward service/db 5432:5432`.

## Common mistakes

- Making every Service `NodePort` or `LoadBalancer`. Each LoadBalancer is usually billed on its own.
- Thinking that ClusterIP means "private to my namespace". It does not.
- Trying to open a ClusterIP in the browser of your laptop.
- Saying in an interview that NodePort "has no ClusterIP". It has one.

## Clean up

```bash
kubectl delete namespace compare-demo
```

---

← [NodePort Service](02-nodeport-service.md) | [Section overview](README.md) · [Quick view](notes.md) | [Service DNS](04-service-dns.md) →

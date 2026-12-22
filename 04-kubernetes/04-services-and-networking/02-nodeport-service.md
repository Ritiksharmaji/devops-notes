# NodePort Service

> Part of **Services and networking** (GeeksforGeeks Kubernetes tutorial, section 4). Notes are in my own words.

## What it is and why it exists

A normal Service (ClusterIP) works only **inside** the cluster. A **NodePort** Service also opens one port, with the same number, on **every node**. Anyone who can reach a node's IP can then reach the app.

```text
browser -> 203.0.113.11:30080  (node 1) --+
browser -> 203.0.113.12:30080  (node 2) --+--> Service --> any ready pod, on any node
```

You can call **any** node, even one that runs no pod of this app. The node forwards the traffic to a pod somewhere else.

It is useful for local clusters, demos, bare-metal servers, and as the building block under an external load balancer.

## The three ports

| Field | Example | Meaning |
|---|---|---|
| `nodePort` | 30080 | Open on every node. Range **30000–32767** by default |
| `port` | 80 | The Service's own port inside the cluster |
| `targetPort` | 80 | The port of the app in the pod |

Leave out `nodePort` and Kubernetes picks a free one. If you choose it yourself, take one from **30000–30085**: automatic picks use the higher part first, so a clash is less likely.

## Example

```bash
kubectl create namespace nodeport-demo
```

```yaml
# file: app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop
  namespace: nodeport-demo
spec:
  replicas: 2
  selector:
    matchLabels: {app: shop}
  template:
    metadata:
      labels: {app: shop}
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
  name: shop
  namespace: nodeport-demo
spec:
  type: NodePort
  selector:
    app: shop
  ports:
    - name: http
      port: 80
      targetPort: 80
      nodePort: 30080     # optional
```

```bash
kubectl apply -f app.yaml
kubectl rollout status deployment/shop -n nodeport-demo --timeout=120s
kubectl get service shop -n nodeport-demo
```

Output looks like this (example):

```text
NAME   TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
shop   NodePort   10.96.180.22   <none>        80:30080/TCP   12s
```

Read `80:30080` as **Service port : node port**. The Service still has a ClusterIP, so pods inside keep using `http://shop`.

## Reaching it

Find a node address, then test. This test runs from a pod, so it works on every kind of cluster:

```bash
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
echo "node: $NODE_IP"
kubectl run probe -n nodeport-demo --rm -i --restart=Never --image=busybox:1.37 -- \
  sh -c "until wget -q -T 2 -O /dev/null http://$NODE_IP:30080; do sleep 1; done; wget -qO- http://$NODE_IP:30080 | grep title"
```

From your own computer it depends on the cluster:

| Cluster | How to open it |
|---|---|
| Real servers | `http://<node IP>:30080`, if the firewall allows it |
| Cloud VMs | Use the node's **public** IP and open the port in the security group |
| minikube | `minikube service shop -n nodeport-demo --url` |
| kind | Node IPs are not reachable from a Mac or Windows host. Map the port when you create the cluster (below) |
| Docker Desktop | Try `http://localhost:30080` |

For kind, the mapping is part of the cluster config and can't be added later:

```yaml
# file: kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080   # the nodePort
        hostPort: 8080         # http://localhost:8080 on your machine
        listenAddress: "127.0.0.1"
```

```bash
# no-run  (creates another cluster)
kind create cluster --name demo --config kind-config.yaml
```

For a quick look during development you don't need a NodePort at all. `port-forward` works everywhere:

```bash
kubectl port-forward -n nodeport-demo service/shop 18080:80 >/dev/null &
PF=$!
curl -s --retry 10 --retry-connrefused --retry-delay 1 http://127.0.0.1:18080 | grep title
kill $PF
```

`port-forward` connects to **one** pod, so it does not test load balancing.

## Create one from the command line

```bash
kubectl expose deployment shop -n nodeport-demo --name=shop-auto --type=NodePort --port=80
kubectl get service shop-auto -n nodeport-demo -o jsonpath='{.spec.ports[0].nodePort}{"\n"}'
```

The second command prints the port that Kubernetes picked.

## externalTrafficPolicy: keep the client IP

By default (`Cluster`), a node may send the request to a pod on **another node**. To make the answer come back the same way, it replaces the source address, so your app sees a **node IP** and not the visitor's IP.

| | `Cluster` (default) | `Local` |
|---|---|---|
| Which pods | All ready pods | Only pods on the node that got the request |
| Client IP | Lost | **Kept** |
| Node without a pod | Still works | Does **not** answer |
| Load | Even | Can be uneven |

```bash
kubectl patch service shop -n nodeport-demo -p '{"spec":{"externalTrafficPolicy":"Local"}}'
kubectl get service shop -n nodeport-demo -o jsonpath='{.spec.externalTrafficPolicy}{"\n"}'
```

## Why not in production by itself

- Ugly ports: nobody types `example.com:30080`.
- The client must know node IPs, and nodes come and go.
- No TLS and no routing by host or path.
- One port per Service, on **all** nodes, and each is one more hole in the firewall.

In production, put a [LoadBalancer Service](../07-load-balancing-and-configuration/README.md), an [Ingress or a Gateway](06-ingress-and-gateway-api.md) in front.

## Common mistakes

- Choosing a port outside the range: `provided port is not in the valid range`.
- Reusing a `nodePort`. It must be unique in the **whole cluster**, not only in the namespace.
- Calling the pod or the ClusterIP on port 30080. That port exists only on the **nodes**.
- Forgetting the cloud firewall.
- Setting `Local` and then calling a node that has no pod.
- Testing `localhost:30080` on a node. Depending on the kube-proxy mode it may not work; use the node's IP.

## Clean up

```bash
kubectl delete namespace nodeport-demo
```

---

← [Services](01-services.md) | [Section overview](README.md) · [Quick view](notes.md) | [ClusterIP vs NodePort](03-clusterip-vs-nodeport.md) →

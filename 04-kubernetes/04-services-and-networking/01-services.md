# Kubernetes Services

> Part of **Services and networking** (GeeksforGeeks Kubernetes tutorial, section 4). Notes are in my own words.

## The problem

Every pod gets its own IP address. But pods are temporary: a rolling update, a crash or a scale-down replaces them, and the new pods have **new IPs**. If the frontend keeps the backend's pod IP in its config, it breaks on the next deploy.

A **Service** is a stable front door for a changing group of pods. It gives you:

- one **name** (`api`) and one **virtual IP** that stay the same,
- an always up-to-date list of the healthy pods behind it,
- simple **load balancing** between them.

```text
              Service "web"  (name + ClusterIP never change)
client  --->  10.96.41.7:80
                 |  selector: app=web
      +----------+-----------+
      v          v           v
  pod 10.244.1.5  10.244.2.8  10.244.1.9     (IPs change all the time)
```

## The parts

| Part | What it does |
|---|---|
| **selector** | Labels that choose the pods. No link by name, only by labels |
| **ClusterIP** | A virtual IP. No machine or pod owns it; it exists only as forwarding rules |
| **EndpointSlice** | The list of real pod IPs and ports, kept up to date by the control plane |
| **kube-proxy** | Runs on each node and turns Services and EndpointSlices into kernel rules (some network plugins, such as Cilium, can do this job instead) |
| **CoreDNS** | Turns the Service name into the ClusterIP |

A pod is used only while it is **Ready**. A failing readiness probe takes the pod out of the Service without killing it.

## The four types

| `type` | Reachable from | Built on |
|---|---|---|
| **ClusterIP** (default) | Inside the cluster | – |
| **NodePort** | Outside, on every node's IP and a high port | ClusterIP |
| **LoadBalancer** | Outside, through an external load balancer | Normally NodePort + ClusterIP |
| **ExternalName** | It is only a DNS alias to an outside name | Nothing, no proxying |

**Headless** is not a type. It is a ClusterIP Service with `clusterIP: None` (see below).

## A first Service

The namespace and three pods that each answer with their own name:

```bash
kubectl create namespace svc-demo
```

```yaml
# file: web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: svc-demo
spec:
  replicas: 3
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: nginx
          image: nginx:1.29-alpine
          command: ["sh", "-c"]
          args:
            - hostname > /usr/share/nginx/html/index.html && exec nginx -g 'daemon off;'
          ports:
            - name: http          # a name for the port, used by the Service
              containerPort: 80
          readinessProbe:
            httpGet: {path: /, port: http}
          resources:
            requests: {cpu: 20m, memory: 32Mi}
            limits: {memory: 64Mi}
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: svc-demo
spec:
  selector:
    app: web            # must match the POD labels, not the Deployment name
  ports:
    - name: http
      port: 80          # the Service listens here
      targetPort: http  # the container port (name or number)
```

A small client pod to test from inside the cluster:

```yaml
# file: client.yaml
apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: svc-demo
spec:
  terminationGracePeriodSeconds: 1
  containers:
    - name: sh
      image: busybox:1.37
      command: ["sleep", "3600"]
      resources:
        requests: {cpu: 10m, memory: 16Mi}
        limits: {memory: 32Mi}
```

```bash
kubectl apply -f web.yaml -f client.yaml
kubectl rollout status deployment/web -n svc-demo --timeout=120s
kubectl wait --for=condition=Ready pod/client -n svc-demo --timeout=120s
kubectl get service web -n svc-demo
```

Output looks like this (example):

```text
NAME   TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)   AGE
web    ClusterIP   10.96.41.7    <none>        80/TCP    20s
```

Call it by name several times. Different pods answer:

```bash
kubectl exec -n svc-demo client -- sh -c '
  until wget -q -T 2 -O /dev/null http://web; do sleep 1; done
  for i in 1 2 3 4 5 6; do wget -qO- http://web; done'
```

The choice is **per connection** and roughly random, not strict round robin. So a long-lived connection (HTTP/2, gRPC, database) stays on one pod.

## port, targetPort, nodePort

This is the question everybody gets in an interview.

| Field | Where it is open | Default |
|---|---|---|
| **`port`** | On the Service (ClusterIP) | Required |
| **`targetPort`** | On the pod (the port your app listens on) | Same as `port` |
| **`nodePort`** | On every node; only for NodePort and LoadBalancer | Picked from 30000–32767 |

```text
outside -> node:30080 (nodePort) -> Service:80 (port) -> pod:3000 (targetPort)
```

- `containerPort` in the pod is mostly documentation. It does not open anything.
- Give the container port a **name** and use it as `targetPort`. You can then change the number in the pod without touching the Service.
- With **more than one port**, every Service port must have a name.

## EndpointSlices: who is behind the Service?

```bash
kubectl get endpointslices -n svc-demo -l kubernetes.io/service-name=web
kubectl get pods -n svc-demo -l app=web -o wide
```

The IPs in both lists are the same. Scale down and the list follows:

```bash
kubectl scale deployment/web -n svc-demo --replicas=1
kubectl rollout status deployment/web -n svc-demo --timeout=60s
kubectl describe service web -n svc-demo
```

`describe` shows a line `Endpoints:` with the current pod addresses.

**What changed:** old tutorials use `kubectl get endpoints`. The **Endpoints** API is deprecated since v1.33, because one object had to hold everything and is cut at 1000 addresses. **EndpointSlice** splits the list (100 per slice by default) and supports dual-stack IPv4/IPv6.

## When the Service has no endpoints

The most common Service bug: the selector matches nothing. Kubernetes gives **no error**.

```bash
kubectl create service clusterip broken -n svc-demo --tcp=80:80
kubectl get endpointslices -n svc-demo -l kubernetes.io/service-name=broken
kubectl get service broken -n svc-demo -o jsonpath='{.spec.selector}{"\n"}'
```

The selector here is `app=broken`, and no pod has that label. The slice is empty, and a connection to `broken` fails.

Check in this order:

1. `kubectl get endpointslices -l kubernetes.io/service-name=NAME`. Empty?
2. Compare `kubectl get svc NAME -o jsonpath='{.spec.selector}'` with `kubectl get pods --show-labels`.
3. Labels match but still empty: the pods are **not Ready**. Look at the readiness probe.
4. Endpoints exist but the connection is refused: `targetPort` is wrong, or the app listens on `127.0.0.1` instead of `0.0.0.0`.

## Headless Service

Set `clusterIP: None` and Kubernetes creates **no virtual IP and no load balancing**. DNS returns the pod IPs themselves.

```yaml
# file: headless.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-headless
  namespace: svc-demo
spec:
  clusterIP: None
  selector:
    app: web
  ports:
    - name: http
      port: 80
```

```bash
kubectl apply -f headless.yaml
kubectl get service web-headless -n svc-demo
```

The `CLUSTER-IP` column shows `None`. Use a headless Service when:

- the client must reach **one specific pod**, such as the primary of a database in a **StatefulSet**,
- the client does its own load balancing (many gRPC clients do).

There is no proxy, so port mapping does not happen: the client connects to the pod's real port.

## Service without a selector, and ExternalName

You can point a Service at something **outside** the cluster, so that the app keeps using one stable name.

**An outside IP**: leave out the selector and write the EndpointSlice yourself.

```yaml
# file: outside-db.yaml
apiVersion: v1
kind: Service
metadata:
  name: outside-db
  namespace: svc-demo
spec:
  ports:
    - name: postgres
      port: 5432
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: outside-db-1
  namespace: svc-demo
  labels:
    kubernetes.io/service-name: outside-db   # this label is the link
addressType: IPv4
ports:
  - name: postgres                           # same name as the Service port
    port: 5432
endpoints:
  - addresses: ["192.0.2.10"]
```

**An outside name**: `ExternalName` makes the cluster DNS answer with a CNAME.

```yaml
# file: external-name.yaml
apiVersion: v1
kind: Service
metadata:
  name: billing-db
  namespace: svc-demo
spec:
  type: ExternalName
  externalName: mydb.example.com
```

```bash
kubectl apply -f outside-db.yaml -f external-name.yaml
kubectl get service -n svc-demo
```

ExternalName works well for databases. It is a poor fit for HTTP and HTTPS: the client sends `Host: billing-db`, and the TLS certificate is for another name.

## Useful extra fields

| Field | Use |
|---|---|
| `sessionAffinity: ClientIP` | Same client IP goes to the same pod (3 hours by default). It is not cookie-based |
| `internalTrafficPolicy: Local` | Pods only use endpoints on their own node. No local endpoint means the traffic is dropped |
| `trafficDistribution: PreferSameZone` | Prefer endpoints in the same zone. It can lower cross-zone cost |
| `publishNotReadyAddresses: true` | DNS also returns pods that are not ready yet (clusters that must find each other at start) |

Avoid `externalIPs`. It is deprecated since v1.36.

## kube-proxy modes

On Linux, kube-proxy can write rules with **iptables** (still the default in v1.38) or **nftables** (newer, scales better, planned as the future default). **ipvs** mode is deprecated since v1.35. You rarely choose this yourself, but interviewers like the question.

Because the ClusterIP is only a rule for certain ports, **`ping` to a ClusterIP is not a useful test**. Test with the real port.

## Common mistakes

- Writing the **Deployment's name** in the selector instead of the pod labels.
- A selector that is too wide, such as `tier: backend`. Then two apps share one Service.
- Mixing up `port` and `targetPort`.
- Using pod IPs in config files.
- No readiness probe: the pod gets traffic before the app has started.
- Expecting even load with keep-alive or gRPC connections.

## Clean up

```bash
kubectl delete namespace svc-demo
```

---

[Section overview](README.md) · [Quick view](notes.md) | [NodePort Service](02-nodeport-service.md) →

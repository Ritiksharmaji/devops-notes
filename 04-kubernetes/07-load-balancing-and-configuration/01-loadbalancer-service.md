# LoadBalancer Service

> Part of **Load balancing and configuration** (GeeksforGeeks Kubernetes tutorial, section 7). Notes are in my own words.

## What it is and why it exists

A ClusterIP works only inside the cluster. A NodePort works from outside, but with ugly ports and node IPs. A Service of **type LoadBalancer** asks for one real, stable, public address:

```text
users --> load balancer (its own IP or DNS name, port 80/443)
              |
              +--> node 1:nodePort --+
              +--> node 2:nodePort --+--> ready pods
```

It is the simplest way to put **one** Service on the internet, also for things that are not HTTP (a game server, MQTT, a database proxy).

**Kubernetes itself has no load balancer.** It only stores your wish. A **controller** has to see it and create one:

| Where | Who makes the load balancer |
|---|---|
| AWS, GCP, Azure | The cloud's controller. You get a real cloud load balancer, **and a bill for each one** |
| k3s | Built in (ServiceLB); it uses ports on the nodes |
| minikube | Run `minikube tunnel` in another terminal |
| kind | Run [cloud-provider-kind](https://github.com/kubernetes-sigs/cloud-provider-kind) on your machine |
| Your own servers | Install one, usually **MetalLB** |
| None of these | `EXTERNAL-IP` stays `<pending>` for ever |

## Two different "load balancings"

1. **Outside**: the load balancer chooses a **node** (or directly a pod).
2. **Inside**: kube-proxy chooses a **pod** for each connection. Every Service does this, also ClusterIP.

## Example

```bash
kubectl create namespace lb-demo
```

```yaml
# file: lb.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: lb-demo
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
  name: web
  namespace: lb-demo
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - name: http
      port: 80           # the port on the load balancer
      targetPort: 80     # the port in the pod
```

```bash
kubectl apply -f lb.yaml
kubectl rollout status deployment/web -n lb-demo --timeout=120s
kubectl get service web -n lb-demo
```

Output looks like this (example, on a cluster without a load balancer controller):

```text
NAME   TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
web    LoadBalancer   10.96.201.14    <pending>     80:31544/TCP   15s
```

The line shows all three layers: a ClusterIP, a node port (31544), and the external address. Even while it is `<pending>`, the first two work:

```bash
kubectl run probe -n lb-demo --rm -i --restart=Never --image=busybox:1.37 -- sh -c '
  until wget -q -T 2 -O /dev/null http://web; do sleep 1; done
  for i in 1 2 3 4 5 6; do wget -qO- http://web; done'
```

You see different pod names. This is the inside balancing.

When a controller is present, wait for the address and call it:

```bash
# no-run  (needs a load balancer controller; on AWS read .hostname instead of .ip)
kubectl wait service/web -n lb-demo --timeout=180s \
  --for=jsonpath='{.status.loadBalancer.ingress[0].ip}'
ADDRESS=$(kubectl get service web -n lb-demo -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
for i in 1 2 3 4 5 6; do curl -s "http://$ADDRESS"; done
```

With kind on a Mac, the load balancer's IP is inside the Docker VM. cloud-provider-kind then opens a port on `localhost`; find it with `docker ps`.

## Settings you will need

| Field | Meaning |
|---|---|
| `externalTrafficPolicy: Local` | Send traffic only to nodes that run a pod. The app sees the **real client IP**, and there is no extra hop. Load can be uneven |
| `loadBalancerSourceRanges` | Only these IP ranges may connect (if the provider supports it) |
| `loadBalancerClass` | Choose which controller handles it. Can't be changed later |
| `allocateLoadBalancerNodePorts: false` | No node ports, for balancers that send traffic directly to pods |
| annotations | Everything special for one provider |

`spec.loadBalancerIP` is deprecated. Use your provider's annotation for a fixed IP.

### Public or internal?

A load balancer can also have a **private** address, for example for company tools that are reached by VPN. This is done with an annotation, different for each cloud:

| Cloud | Annotation for an internal one |
|---|---|
| AWS | `service.beta.kubernetes.io/aws-load-balancer-scheme: "internal"` |
| GCP | `networking.gke.io/load-balancer-type: "Internal"` |
| Azure | `service.beta.kubernetes.io/azure-load-balancer-internal: "true"` |

Example for AWS with the **AWS Load Balancer Controller**. It creates a Network Load Balancer (NLB). It is **internal by default**, so for a public one you must say so:

```yaml
# file: aws-nlb.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-public
  namespace: lb-demo
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip   # straight to the pods
spec:
  type: LoadBalancer
  loadBalancerClass: service.k8s.aws/nlb
  loadBalancerSourceRanges: ["203.0.113.0/24"]
  selector:
    app: web
  ports:
    - {name: http, port: 80, targetPort: 80}
```

```bash
# no-run  (needs EKS with the AWS Load Balancer Controller; costs money)
kubectl apply -f aws-nlb.yaml
```

## LoadBalancer or Ingress / Gateway?

| | LoadBalancer Service | Ingress / Gateway |
|---|---|---|
| Works at | TCP/UDP (layer 4) | HTTP (layer 7) |
| Knows host names and paths | No | Yes |
| TLS certificates | Only through provider settings | Yes |
| One entry for many apps | No, one per Service | **Yes** |
| Needs a controller | Yes | Yes |

They are **not rivals**. An ingress controller or gateway usually gets its own public address from a LoadBalancer Service:

```text
internet --> LoadBalancer Service --> ingress/gateway pods --> web  (ClusterIP)
              (one, one bill)                              --> api  (ClusterIP)
                                                           --> docs (ClusterIP)
```

(Some cloud controllers create an HTTP load balancer directly from the Ingress or Gateway instead, for example an ALB on AWS.)

So: many HTTP apps → one entry with [Ingress or Gateway API](../04-services-and-networking/README.md). One TCP or UDP service → LoadBalancer.

## EXTERNAL-IP is pending. What now?

```bash
kubectl describe service web -n lb-demo
kubectl get events -n lb-demo --field-selector involvedObject.kind=Service
```

1. Is there a controller at all? On a plain local cluster, no.
2. Events with an error: missing cloud rights, a full quota, or no suitable subnet.
3. A `loadBalancerClass` that no controller knows. Then everybody ignores the Service, silently.

The address exists, but the page doesn't open? Check the endpoints of the Service, then the cloud's health checks and firewall.

## Deleting

If you delete the Service, the controller also deletes the cloud load balancer. If you delete the **cluster** first, nobody is left to do it, and the load balancer may stay and **keep costing money**. So delete LoadBalancer Services before you delete a cluster.

## Common mistakes

- One LoadBalancer for every microservice.
- Making a database public. Without `loadBalancerSourceRanges` or a firewall, the whole world can try to log in.
- Wondering why all visitors have the same IP: that is `externalTrafficPolicy: Cluster`.
- Expecting even balancing with long connections. It is per connection, not per request.

## Clean up

```bash
kubectl delete namespace lb-demo
```

---

[Section overview](README.md) · [Quick view](notes.md) | [ConfigMaps](02-configmaps.md) →

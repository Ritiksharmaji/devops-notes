# Ingress and Gateway API (my addition)

> Part of **Services and networking** (GeeksforGeeks Kubernetes tutorial, section 4). Notes are in my own words.

## The problem

You have a web app, an API and an admin page. With one LoadBalancer Service each, you pay for three load balancers, manage three addresses and set up TLS three times.

HTTP requests carry a **host name** and a **path**. So one entry point can read them and send each request to the right Service:

```text
                        +--> shop.example.com/      --> Service web
internet --> one entry -+--> shop.example.com/api   --> Service api
             (TLS here) +--> admin.example.com      --> Service admin
```

Kubernetes has two APIs for this:

| | **Ingress** | **Gateway API** |
|---|---|---|
| Status | Stable but **frozen**: no new features. No plan to remove it | The successor, actively developed. Recommended by the Kubernetes project |
| Built in? | Yes, `networking.k8s.io/v1` | No, installed as CRDs, `gateway.networking.k8s.io/v1` |
| Extra features | Through annotations, different for each controller | In the standard fields |
| Protocols | HTTP, HTTPS | HTTP, HTTPS, gRPC, and more |
| Who owns what | One object for everything | Split between platform team and app team |

**Both are only rules.** Nothing happens until a **controller** runs in the cluster, reads the rules and does the real proxying.

**What changed:** most tutorials install **ingress-nginx**, the controller from the Kubernetes project. It is **retired**: maintenance ended in March 2026, with no more security fixes, and its repository is archived. Don't start new work on it. (F5's "NGINX Ingress Controller" is a different product.)

## Demo apps

```bash
kubectl create namespace edge-demo
```

```yaml
# file: apps.yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: web, namespace: edge-demo}
spec:
  selector: {matchLabels: {app: web}}
  template:
    metadata: {labels: {app: web}}
    spec:
      containers:
        - name: httpd
          image: busybox:1.37
          command: ["sh", "-c", "mkdir -p /www && echo web > /www/index.html && exec httpd -f -p 8080 -h /www"]
          resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: api, namespace: edge-demo}
spec:
  selector: {matchLabels: {app: api}}
  template:
    metadata: {labels: {app: api}}
    spec:
      containers:
        - name: httpd
          image: busybox:1.37
          command: ["sh", "-c", "mkdir -p /www/api && echo api > /www/api/index.html && exec httpd -f -p 8080 -h /www"]
          resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
---
apiVersion: v1
kind: Service
metadata: {name: web, namespace: edge-demo}
spec:
  selector: {app: web}
  ports: [{port: 80, targetPort: 8080}]
---
apiVersion: v1
kind: Service
metadata: {name: api, namespace: edge-demo}
spec:
  selector: {app: api}
  ports: [{port: 80, targetPort: 8080}]
```

```bash
kubectl apply -f apps.yaml
kubectl rollout status deployment/web -n edge-demo --timeout=120s
kubectl rollout status deployment/api -n edge-demo --timeout=120s
```

The Services stay **ClusterIP**. Only the entry point is public.

## Ingress

```yaml
# file: ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
  namespace: edge-demo
spec:
  ingressClassName: traefik      # must match a name from: kubectl get ingressclass
  tls:
    - hosts: [shop.example.com]
      secretName: shop-tls       # Secret of type kubernetes.io/tls
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port: {number: 80}
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port: {number: 80}
```

Make a self-signed certificate for the test, then apply:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -keyout tls.key -out tls.crt -subj "/CN=shop.example.com" \
  -addext "subjectAltName=DNS:shop.example.com" 2>/dev/null
kubectl create secret tls shop-tls -n edge-demo --cert=tls.crt --key=tls.key
kubectl apply -f ingress.yaml
kubectl get ingressclass
kubectl describe ingress shop -n edge-demo
rm tls.key tls.crt
```

The object is accepted on every cluster. If `kubectl get ingress` never shows an `ADDRESS`, **no controller handles this class**.

### pathType

| Value | `/api` matches |
|---|---|
| `Exact` | Only `/api` |
| `Prefix` | `/api`, `/api/`, `/api/users`, but **not** `/apis`. It compares whole parts between slashes |
| `ImplementationSpecific` | Up to the controller |

If several paths match, the **longest** one wins. The path is passed on unchanged: the api app receives `/api/users`, not `/users`. Removing the prefix is a controller-specific setting in Ingress, and a standard filter in Gateway API.

### Testing with a controller

| Cluster | Controller |
|---|---|
| k3s | Traefik is included; class `traefik` |
| kind | [cloud-provider-kind](https://github.com/kubernetes-sigs/cloud-provider-kind) v0.9+ handles Ingress and Gateway API |
| minikube | The `ingress` addon still installs the retired ingress-nginx. Fine for a local lesson, not as a habit |
| AWS, GKE, Azure | The cloud's own controller, or Traefik, Contour, HAProxy, Envoy Gateway… |

```bash
# no-run  (needs an ingress controller)
ADDRESS=$(kubectl get ingress shop -n edge-demo -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl -k --resolve "shop.example.com:443:$ADDRESS" https://shop.example.com/
curl -k --resolve "shop.example.com:443:$ADDRESS" https://shop.example.com/api/
```

`--resolve` lets you test before the real DNS record exists. On AWS the status has a `hostname` instead of an `ip`.

## Gateway API

The job is split into three objects, each with its own owner:

```text
GatewayClass   "which product"        <- infrastructure provider
     ^
Gateway        "open 80/443, TLS"     <- platform team, one per cluster or team
     ^
HTTPRoute      "/api goes to api"     <- app team, next to the app
     v
Service -> pods
```

Install the CRDs. Many controllers do this for you, so check first:

```bash
# no-run  (changes the whole cluster; use the version your controller asks for)
kubectl get crd gateways.gateway.networking.k8s.io
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.1/standard-install.yaml
kubectl get gatewayclass
```

### Gateway

```yaml
# file: gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public
  namespace: edge-demo
spec:
  gatewayClassName: cloud-provider-kind   # a name from: kubectl get gatewayclass
  listeners:
    - name: http
      protocol: HTTP
      port: 80
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.example.com"
      tls:
        mode: Terminate
        certificateRefs:
          - name: shop-tls
      allowedRoutes:
        namespaces:
          from: Same        # the default; All or Selector also possible
```

### HTTPRoute

```yaml
# file: route.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop
  namespace: edge-demo
spec:
  parentRefs:
    - name: public
      sectionName: https          # the listener
  hostnames: ["shop.example.com"]
  rules:
    - matches:
        - path: {type: PathPrefix, value: /api}
      backendRefs:
        - {name: api, port: 80}
    - backendRefs:                # no match = everything else
        - {name: web, port: 80}
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: to-https
  namespace: edge-demo
spec:
  parentRefs:
    - name: public
      sectionName: http
  rules:
    - filters:
        - type: RequestRedirect
          requestRedirect: {scheme: https, statusCode: 301}
```

```bash
# no-run  (needs the CRDs and a Gateway controller)
kubectl apply -f gateway.yaml -f route.yaml
kubectl wait --for=condition=Programmed gateway/public -n edge-demo --timeout=120s
kubectl get gateway public -n edge-demo -o jsonpath='{.status.addresses[0].value}{"\n"}'
kubectl describe httproute shop -n edge-demo
```

In the route's status, look for `Accepted` and `ResolvedRefs`. They tell you clearly what is wrong, which Ingress never did well.

### Things that needed annotations before

Canary release: 10 % of the traffic goes to the new version.

```yaml
# part of an HTTPRoute
rules:
  - backendRefs:
      - {name: api, port: 80, weight: 90}
      - {name: api-v2, port: 80, weight: 10}
```

Match a header, and remove the prefix before the request reaches the app:

```yaml
# part of an HTTPRoute
rules:
  - matches:
      - path: {type: PathPrefix, value: /api}
        headers:
          - {name: x-beta, value: "true"}
    filters:
      - type: URLRewrite
        urlRewrite:
          path: {type: ReplacePrefixMatch, replacePrefixMatch: /}
    backendRefs:
      - {name: api-v2, port: 80}
```

A route that points to a Service in **another namespace** also needs a **ReferenceGrant** in that namespace. So nobody can expose your Service without your OK.

## Certificates

In real life don't make certificates by hand. **cert-manager** is the usual add-on: it gets certificates, for example from Let's Encrypt, saves them in a TLS Secret and renews them. On AWS, a load balancer can use a certificate from ACM instead.

## Which one should I choose?

- **New project**: Gateway API, if your platform has a good controller for it.
- **Existing Ingress**: it keeps working. If the controller is ingress-nginx, plan a move now, to another controller or to Gateway API.
- **Not HTTP** (plain TCP, UDP, a game server): a LoadBalancer Service is the simple answer.

## Common mistakes

- Creating an Ingress without a controller and waiting for an address.
- A wrong or missing `ingressClassName`.
- `404` from the entry point: host or path doesn't match. `502`/`503`: the rule matches, but the Service has no ready pods or a wrong port.
- TLS Secret in another namespace than the Ingress or Gateway.
- Copying `nginx.ingress.kubernetes.io/...` annotations to another controller. They are silently ignored.
- Leaving the backend Services as LoadBalancer. They should be ClusterIP.

## Clean up

```bash
kubectl delete namespace edge-demo
```

---

← [Network policies](05-network-policies.md) | [Section overview](README.md) · [Quick view](notes.md)

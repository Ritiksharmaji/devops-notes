# Services and networking — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Services](01-services.md) | One stable name and IP for a changing group of pods, chosen by labels |
| 2 | [NodePort](02-nodeport-service.md) | ClusterIP plus the same port (30000–32767) on every node |
| 3 | [ClusterIP vs NodePort](03-clusterip-vs-nodeport.md) | Inside only, or also from outside |
| 4 | [Service DNS](04-service-dns.md) | `service.namespace.svc.cluster.local`, answered by CoreDNS |
| 5 | [Network policies](05-network-policies.md) | A pod firewall by labels; the network plugin must enforce it |
| 6 | [Ingress and Gateway API](06-ingress-and-gateway-api.md) | One HTTP entry point that routes by host and path |

## Cheat sheet

```bash
# no-run  (templates)
kubectl expose deployment web --port=80 --target-port=3000
kubectl expose deployment web --type=NodePort --port=80
kubectl get svc,endpointslices
kubectl get endpointslices -l kubernetes.io/service-name=web     # who is behind it?
kubectl get svc web -o jsonpath='{.spec.selector}'
kubectl get pods --show-labels
kubectl port-forward svc/web 8080:80                             # quick look from the laptop

kubectl run tmp --rm -i --restart=Never --image=busybox:1.37 -- wget -T 3 -qO- http://web
kubectl exec POD -- cat /etc/resolv.conf
kubectl logs -n kube-system -l k8s-app=kube-dns

kubectl get networkpolicy
kubectl describe networkpolicy NAME                              # rules in words

kubectl get ingressclass,ingress
kubectl get gatewayclass,gateway,httproute
```

## The three ports

```text
outside -> node:30080 (nodePort) -> Service:80 (port) -> pod:3000 (targetPort)
```

## Which Service type when

| Need | Use |
|---|---|
| Pod to pod | **ClusterIP** (default) |
| Local test, bare metal | **NodePort** |
| Public TCP/UDP in a cloud | **LoadBalancer** |
| Many HTTP apps behind one address | ClusterIP + **Gateway / Ingress** |
| Reach each pod by itself (databases) | **Headless**, `clusterIP: None` |
| Local name for an outside host | **ExternalName** |

## DNS names

| Name | Gives |
|---|---|
| `api` | Service in **my** namespace |
| `api.shop` | Service in namespace `shop` |
| `api.shop.svc.cluster.local` | The full name |
| headless name | IPs of all ready pods |
| `db-0.db.shop.svc.cluster.local` | One StatefulSet pod |

## Old and new

| Old tutorials | Today |
|---|---|
| `Endpoints` | `EndpointSlice` (Endpoints deprecated in v1.33) |
| kube-dns | CoreDNS (its Service is often still named `kube-dns`) |
| ingress-nginx | Retired in March 2026; use Gateway API or another controller |
| Ingress for everything | Ingress is stable but frozen; Gateway API is the successor |
| ipvs mode of kube-proxy | Deprecated in v1.35; iptables is the default, nftables the future |

## Traps to remember

- The selector matches **pod labels**, not the Deployment name. A wrong selector gives **no error**, only empty endpoints.
- A pod that is not **Ready** gets no traffic.
- Balancing is **per connection**: gRPC and keep-alive stick to one pod.
- ClusterIP is open to **all namespaces**.
- A short DNS name works only inside its own namespace.
- A NetworkPolicy without plugin support does **nothing**, silently.
- Default-deny egress also blocks **DNS**.
- NetworkPolicy ports are **pod** ports.
- In `from:`, one more dash turns AND into OR.
- An Ingress or a Gateway without a controller is only a text in the database.

### One line to remember

**Pods change, the Service name does not: match the labels, call it by name, keep it ClusterIP, and open one door for the outside.**

## Practice questions

**1. Why not connect to a pod IP directly?**

<details><summary>Answer</summary>

Pods are replaced all the time, and each new pod has a new IP. A Service keeps one name and one virtual IP, and sends traffic only to pods that are Ready.

</details>

**2. Explain `port`, `targetPort` and `nodePort`.**

<details><summary>Answer</summary>

`port` is where the Service listens inside the cluster. `targetPort` is the app's port in the pod (default: same as `port`). `nodePort` is the port opened on every node, for NodePort and LoadBalancer Services.

</details>

**3. The Service exists, the pods run, but connections fail. How do you debug it?**

<details><summary>Answer</summary>

List the EndpointSlices of the Service. If empty: compare the selector with the pod labels, then check that the pods are Ready. If there are endpoints: check `targetPort`, and that the app listens on `0.0.0.0`. Then look at NetworkPolicies.

</details>

**4. `http://api` works in namespace `shop` but not from `billing`. Why?**

<details><summary>Answer</summary>

A short name is completed with the pod's own namespace first, so it becomes `api.billing...`. Use `api.shop`.

</details>

**5. What is a headless Service and who needs it?**

<details><summary>Answer</summary>

A Service with `clusterIP: None`. There is no virtual IP and no balancing; DNS returns the pod IPs. StatefulSets use it to give each pod its own name, and some gRPC clients use it to balance themselves.

</details>

**6. You applied a default-deny policy, but all traffic still flows. What happened?**

<details><summary>Answer</summary>

Most likely the network plugin does not enforce NetworkPolicy. The API server stores the object without a warning. Other reasons: the policy is in the wrong namespace, or another policy allows the traffic, because policies are added together.

</details>

**7. After a default-deny egress policy the app logs `EAI_AGAIN db`. What is missing?**

<details><summary>Answer</summary>

DNS is blocked. Allow UDP and TCP port 53 to the DNS pods in `kube-system`, then allow the traffic to `db` itself.

</details>

**8. What does Gateway API do better than Ingress?**

<details><summary>Answer</summary>

It has standard fields for things that needed controller-specific annotations (weights, headers, redirects, rewrites), supports more protocols such as gRPC, reports clear status, and splits the work: the platform team owns the Gateway, and app teams own their HTTPRoutes.

</details>

# Services and networking

GeeksforGeeks Kubernetes tutorial — section 04. Notes are in my own words.

This section covers how traffic finds your pods. Pods come and go, so a Service gives them one stable name and address, and the cluster DNS makes that name work everywhere. You then learn how to let outside traffic in (NodePort, Ingress, Gateway API) and how to keep unwanted traffic between pods out (NetworkPolicies).

## Topics

- [x] Services → [`01-services.md`](01-services.md)
- [x] NodePort Service → [`02-nodeport-service.md`](02-nodeport-service.md)
- [x] ClusterIP vs NodePort → [`03-clusterip-vs-nodeport.md`](03-clusterip-vs-nodeport.md)
- [x] Service DNS → [`04-service-dns.md`](04-service-dns.md)
- [x] Network policies → [`05-network-policies.md`](05-network-policies.md)
- [x] Ingress and Gateway API (my addition) → [`06-ingress-and-gateway-api.md`](06-ingress-and-gateway-api.md)

The LoadBalancer Service has its own topic in [Load balancing and configuration](../07-load-balancing-and-configuration/README.md).

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

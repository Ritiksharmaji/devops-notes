# Advanced Kubernetes

GeeksforGeeks Kubernetes tutorial — section 08. Notes are in my own words.

This section is about running real apps well. You learn how the API behind `kubectl` works, how to release a new version without downtime, how helpers share a Pod with the app, and how probes, resources and autoscaling keep the app healthy. StatefulSets cover apps that own data. The last three topics are my additions, because every production cluster needs them.

## Topics

- [x] The Kubernetes API → [`01-kubernetes-api.md`](01-kubernetes-api.md)
- [x] Deployment strategies → [`02-deployment-strategies.md`](02-deployment-strategies.md)
- [x] Static Pods → [`03-static-pods.md`](03-static-pods.md)
- [x] Container patterns → [`04-container-patterns.md`](04-container-patterns.md)
- [x] Probes: startup, liveness, readiness → [`05-probes.md`](05-probes.md)
- [x] StatefulSets → [`06-statefulsets.md`](06-statefulsets.md)
- [x] CPU and memory management → [`07-cpu-and-memory.md`](07-cpu-and-memory.md)
- [x] Autoscaling (my addition) → [`08-autoscaling.md`](08-autoscaling.md)
- [x] Graceful shutdown and PodDisruptionBudgets (my addition) → [`09-graceful-shutdown-and-pdb.md`](09-graceful-shutdown-and-pdb.md)
- [x] Helm basics (my addition) → [`10-helm-basics.md`](10-helm-basics.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

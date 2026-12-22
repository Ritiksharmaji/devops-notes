# Kubernetes objects

GeeksforGeeks Kubernetes tutorial — section 02. Notes are in my own words.

This section covers the objects you use every day: the Pod and what is inside it, the namespaces and nodes around it, and the controllers that create Pods for you. Read the topics in order: containers and Pods first, then labels, because every controller finds its Pods by label. The GfG list also has "Introduction to Container Orchestration" here; it is covered in [Basics of Kubernetes](../01-basics/README.md).

Each topic is one session on a local cluster (kind, minikube or Docker Desktop). It uses its own namespace and deletes it at the end.

## Topics

- [x] Containers in Kubernetes → [`01-containers-in-kubernetes.md`](01-containers-in-kubernetes.md)
- [x] Images → [`02-images.md`](02-images.md)
- [x] Pods → [`03-pods.md`](03-pods.md)
- [x] Running a command in a Pod's containers → [`04-run-a-command.md`](04-run-a-command.md)
- [x] Multiple containers in a Pod → [`05-multiple-containers-in-a-pod.md`](05-multiple-containers-in-a-pod.md)
- [x] Namespaces → [`06-namespaces.md`](06-namespaces.md)
- [x] Nodes → [`07-nodes.md`](07-nodes.md)
- [x] Labels and selectors → [`08-labels-and-selectors.md`](08-labels-and-selectors.md)
- [x] ReplicaSet → [`09-replicaset.md`](09-replicaset.md)
- [x] ReplicationController (legacy) and how it differs from ReplicaSet → [`10-replicationcontroller.md`](10-replicationcontroller.md)
- [x] Deployments → [`11-deployments.md`](11-deployments.md)
- [x] Jobs and CronJobs → [`12-jobs-and-cronjobs.md`](12-jobs-and-cronjobs.md)
- [x] DaemonSets (my addition) → [`13-daemonsets.md`](13-daemonsets.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

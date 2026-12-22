# Scheduling

GeeksforGeeks Kubernetes tutorial — section 03. Notes are in my own words.

This section covers how Kubernetes chooses a node for each Pod, and how you can influence it: node labels, taints, affinity, spreading and priority. Start with the first topic, because reading the scheduler's message solves most `Pending` Pods. The last three topics are my addition; you need them to run an app safely on several nodes or zones.

The examples work on a one-node local cluster, where some Pods stay `Pending` on purpose. They label or taint one node and undo it at the end.

## Topics

- [x] The scheduler and manual scheduling → [`01-manual-scheduling.md`](01-manual-scheduling.md)
- [x] Taints and tolerations → [`02-taints-and-tolerations.md`](02-taints-and-tolerations.md)
- [x] Node affinity → [`03-node-affinity.md`](03-node-affinity.md)
- [x] Pod affinity and anti-affinity (my addition) → [`04-pod-affinity.md`](04-pod-affinity.md)
- [x] Topology spread constraints (my addition) → [`05-topology-spread.md`](05-topology-spread.md)
- [x] Priority classes and preemption (my addition) → [`06-priority-classes.md`](06-priority-classes.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

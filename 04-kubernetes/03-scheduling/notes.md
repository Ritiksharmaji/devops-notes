# Scheduling — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Scheduler and manual scheduling](01-manual-scheduling.md) | Filter → score → bind; `nodeSelector` guides it, `nodeName` skips it |
| 2 | [Taints and tolerations](02-taints-and-tolerations.md) | The node refuses; a toleration allows, but does not attract |
| 3 | [Node affinity](03-node-affinity.md) | `nodeSelector` with operators, OR and soft rules |
| 4 | [Pod affinity and anti-affinity](04-pod-affinity.md) | Near to, or away from, other Pods |
| 5 | [Topology spread](05-topology-spread.md) | Even numbers per node or zone, with `maxSkew` |
| 6 | [Priority classes](06-priority-classes.md) | Who goes first, and who may be evicted |

## Cheat sheet

```bash
# no-run  (templates)
kubectl get pods -o wide                                    # which node?
kubectl describe pod POD                                    # why Pending?
kubectl get events --field-selector reason=FailedScheduling
kubectl describe node NODE | grep -A 8 "Allocated resources"

kubectl label node NODE disk=ssd                            # add
kubectl label node NODE disk-                               # remove
kubectl get nodes -L disk,topology.kubernetes.io/zone

kubectl taint nodes NODE team=ml:NoSchedule                 # add
kubectl taint nodes NODE team=ml:NoSchedule-                # remove
kubectl get nodes -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints[*].key'

kubectl get priorityclass
```

All fields in one Pod spec:

```yaml
spec:
  priorityClassName: standard
  nodeSelector: {kubernetes.io/os: linux}
  tolerations:
    - {key: team, operator: Equal, value: ml, effect: NoSchedule}
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 50
          preference:
            matchExpressions:
              - {key: disk, operator: In, values: [ssd]}
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector: {matchLabels: {app: web}}
            topologyKey: kubernetes.io/hostname
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: ScheduleAnyway
      labelSelector: {matchLabels: {app: web}}
```

You rarely need all of them. Start with requests and a soft spread.

## Which one when

| I want | Use |
|---|---|
| Only nodes with a label | `nodeSelector` |
| The same with OR, NOT, or "if possible" | Node affinity |
| Keep other Pods **off** a node | Taint |
| A node **only** for team X, and team X only there | Taint + toleration **and** label + affinity |
| Replicas spread over zones | Topology spread |
| Never two on one node | Hard Pod anti-affinity |
| App near its cache | Pod affinity, better soft |
| Important app first when the cluster is full | PriorityClass |
| Empty a node for an update | `kubectl drain`, not a taint |

## Hard or soft

| | Hard: the Pod waits | Soft: goes elsewhere |
|---|---|---|
| Affinity | `required…` | `preferred…` + `weight` |
| Topology spread | `DoNotSchedule` | `ScheduleAnyway` |
| Taint | `NoSchedule`, `NoExecute` | `PreferNoSchedule` |

## Taint effects

| Effect | New Pods | Running Pods |
|---|---|---|
| `NoSchedule` | Refused | Stay |
| `PreferNoSchedule` | Avoided | Stay |
| `NoExecute` | Refused | Evicted (or after `tolerationSeconds`) |

## Read the scheduler's message

| Message has | Do |
|---|---|
| `Insufficient cpu` / `memory` | Lower the requests, free some room, add nodes |
| `untolerated taint` | Toleration, or another node |
| `didn't match Pod's node affinity/selector` | Check the node labels |
| `didn't match pod anti-affinity rules` | More nodes, or a soft rule |
| `didn't match pod topology spread constraints` | A group is full or missing; soft rule, `nodeTaintsPolicy: Honor` |
| `were unschedulable` | Somebody cordoned the node: `uncordon` |
| No event at all | Scheduler down, or a wrong `schedulerName` |

## Traps to remember

- The scheduler counts **requests**, not real usage.
- It decides **once**. Running Pods don't move when labels, nodes or rules change.
- A toleration alone does not bring a Pod to the node.
- `nodeName` ignores taints, cordon and free room. Without room, the Pod fails.
- Two entries in `nodeSelectorTerms` are **OR**; two expressions in one entry are **AND**.
- `NotIn` is also true when the label is missing.
- Hard anti-affinity with replicas = nodes can block a rolling update.
- The spread `labelSelector` must match the Pod's **own** labels.
- A Pod stays 300 s on a lost node by default.
- Preemption can break a PodDisruptionBudget.

### One line to remember

**Labels and affinity attract, taints repel, spread balances, priority decides who loses.**

## Practice questions

**1. What are the steps of the scheduler?**

<details><summary>Answer</summary>

Filter (remove nodes that break a hard rule), score (rank the rest), bind (write the node name into the Pod). The kubelet then starts the containers. If no node is left after the filter, the Pod is `Pending`.

</details>

**2. You taint a GPU node and add the toleration to the ML Pods. Some of them run on normal nodes. Why, and what is the fix?**

<details><summary>Answer</summary>

A toleration only allows. It does not attract. Label the GPU node too, and add a `nodeSelector` or required node affinity to the ML Pods.

</details>

**3. What is the difference between `nodeSelector` and `nodeName`?**

<details><summary>Answer</summary>

`nodeSelector` is a filter for the scheduler, so all other checks still happen. `nodeName` skips the scheduler: the kubelet of that node takes the Pod directly, even with a `NoSchedule` taint or a cordon, and the Pod fails if there is no room.

</details>

**4. You remove a label that a Pod's required node affinity needs. What happens to the running Pod?**

<details><summary>Answer</summary>

Nothing. The rule is "IgnoredDuringExecution". But its replacement after a rollout or drain will stay `Pending`.

</details>

**5. Zones have 3, 3 and 2 matching Pods. `maxSkew: 1`, `DoNotSchedule`. Where can the next Pod go?**

<details><summary>Answer</summary>

Only to the zone with 2. In the others the difference would be 4 − 2 = 2.

</details>

**6. 3 replicas with hard anti-affinity per hostname on a 3-node cluster. The app runs, but every update hangs. Why?**

<details><summary>Answer</summary>

By default, the rollout first starts one extra Pod (`maxSurge` 1, `maxUnavailable` 0), and no node is free for it. Use a soft rule, `maxUnavailable: 1`, or `matchLabelKeys: [pod-template-hash]`.

</details>

**7. The cluster is full, and a Pod with a high priority arrives. What happens? How can you stop it from evicting others?**

<details><summary>Answer</summary>

The scheduler looks for a node where evicting Pods with lower priority makes enough room, and evicts them with their grace period. With `preemptionPolicy: Never` in the PriorityClass, the Pod is still first in the queue but waits for free room.

</details>

**8. `kubectl top nodes` shows 15% CPU, but new Pods are `Pending` with `Insufficient cpu`. Explain.**

<details><summary>Answer</summary>

The scheduler adds up the CPU **requests**, not the usage. The running Pods asked for much more than they use. Lower their requests to realistic values.

</details>

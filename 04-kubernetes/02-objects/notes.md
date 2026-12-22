# Kubernetes objects — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Containers](01-containers-in-kubernetes.md) | Always inside a Pod; started by containerd or CRI-O through the kubelet |
| 2 | [Images](02-images.md) | Fixed tag → `IfNotPresent`; `latest` or no tag → `Always` |
| 3 | [Pods](03-pods.md) | Smallest unit; placed once, never moved, only replaced |
| 4 | [Run a command](04-run-a-command.md) | `command` = ENTRYPOINT, `args` = CMD; `exec` for a running container |
| 5 | [Multiple containers](05-multiple-containers-in-a-pod.md) | Init runs before; a sidecar is an init container with `restartPolicy: Always` |
| 6 | [Namespaces](06-namespaces.md) | Separate names, rights and quotas; no network wall |
| 7 | [Nodes](07-nodes.md) | cordon = no new Pods, drain = also evict, uncordon = open again |
| 8 | [Labels and selectors](08-labels-and-selectors.md) | How every object finds its Pods |
| 9 | [ReplicaSet](09-replicaset.md) | Keeps N Pods alive; no updates |
| 10 | [ReplicationController](10-replicationcontroller.md) | The legacy ReplicaSet, with equality selectors only |
| 11 | [Deployments](11-deployments.md) | Rolling update, history and rollback on top of ReplicaSets |
| 12 | [Jobs and CronJobs](12-jobs-and-cronjobs.md) | Work that ends; once or on a schedule |
| 13 | [DaemonSets](13-daemonsets.md) | One Pod per node |

## Cheat sheet

```bash
# no-run  (templates)
# Pods
kubectl run web --image=nginx:1.29-alpine --dry-run=client -o yaml   # make a starter file
kubectl get pods -A -o wide
kubectl describe pod POD                     # Events are at the bottom
kubectl logs POD -c CONTAINER --previous     # the run that crashed
kubectl exec -it POD -c CONTAINER -- sh
kubectl debug -it POD --image=busybox:1.37 --target=CONTAINER -- sh
kubectl run tmp --rm -it --restart=Never --image=busybox:1.37 -- sh

# Labels and namespaces
kubectl get pods -l 'app=web,env in (prod,staging)' --show-labels
kubectl label pod POD env=dev --overwrite    # remove with: env-
kubectl create namespace dev
kubectl config set-context --current --namespace=dev

# Deployments
kubectl set image deployment/web nginx=nginx:1.29-alpine
kubectl rollout status deployment/web --timeout=120s
kubectl rollout history deployment/web
kubectl rollout undo deployment/web --to-revision=2
kubectl rollout restart deployment/web
kubectl scale deployment/web --replicas=5

# Jobs
kubectl create job test --from=cronjob/backup
kubectl wait --for=condition=Complete job/test --timeout=120s

# Nodes
kubectl cordon NODE
kubectl drain NODE --ignore-daemonsets --delete-emptydir-data
kubectl uncordon NODE

# Private images
kubectl create secret docker-registry regcred --docker-server=… --docker-username=… --docker-password=…
```

## Which controller when

| I need | Use | `restartPolicy` |
|---|---|---|
| A web app, API or worker | **Deployment** | `Always` |
| One Pod per node | **DaemonSet** | `Always` |
| Fixed names and own disks | **StatefulSet** ([Advanced](../08-advanced/README.md)) | `Always` |
| A task that ends | **Job** | `Never` / `OnFailure` |
| A task on a schedule | **CronJob** | `Never` / `OnFailure` |
| A quick test | Bare Pod | Any |
| ReplicaSet, ReplicationController | Don't write them yourself | `Always` |

## Read the STATUS

| STATUS | Think of |
|---|---|
| `Pending` | No node fits: requests, taints, selector, volume |
| `ContainerCreating` | Image, volume, Secret or network still in work |
| `ErrImagePull`, `ImagePullBackOff` | Wrong name or tag, missing pull secret |
| `CrashLoopBackOff` | The program ends again and again: `logs --previous` |
| `Init:0/1` | An init container is waiting or failing |
| `OOMKilled` (exit 137) | Memory limit reached |
| `Running` but `0/1` | The readiness probe fails |
| `Completed` | Ended with success |

## Defaults worth knowing

| Setting | Default |
|---|---|
| Grace period on stop | 30 s |
| Restart wait | 10 s, 20 s, 40 s … up to 5 min |
| `maxSurge` / `maxUnavailable` | 25% (rounded up) / 25% (rounded down) |
| `revisionHistoryLimit` | 10 |
| `progressDeadlineSeconds` | 600 |
| Job `backoffLimit` | 6 |
| CronJob history | 3 successful, 1 failed |
| Pod stays on a lost node | 300 s after the node is marked |

## Old tutorials say, today it is

| Old | Now |
|---|---|
| Docker runs the containers (dockershim) | containerd or CRI-O; dockershim removed in v1.24 |
| `k8s.gcr.io` | `registry.k8s.io` |
| Label and taint `…/master` | `…/control-plane` |
| ReplicationController | Deployment |
| Sidecar as a second app container | Native sidecar, stable since v1.33 |
| `kubectl … --record` | Annotation `kubernetes.io/change-cause` |

## Traps to remember

- A bare Pod that is deleted does **not** come back.
- **Running is not Ready.** Without a readiness probe, a rolling update can send users to an app that is not up yet.
- Kubernetes does **not** roll back by itself.
- Same tag + new code = **no rollout**.
- `rollout undo` brings back only the Pod template, not ConfigMaps or the database.
- A Deployment's selector can't be changed.
- Pull secrets, ConfigMaps and Secrets must be in the **same namespace** as the Pod.
- `$VAR` and pipes in `command` need `sh -c`.
- `tier!=frontend` also matches objects without the label `tier`.
- PDB `minAvailable: 1` with 1 replica blocks `kubectl drain` forever.

### One line to remember

**You describe the Pod in a template; a controller keeps it running; labels tie everything together.**

## Practice questions

**1. A node dies. What happens to a bare Pod, and what to a Pod of a Deployment?**

<details><summary>Answer</summary>

Both are lost. After the node is marked unreachable and about 5 more minutes, the Pods are marked for deletion. The Deployment's ReplicaSet creates a new Pod on another node. Nobody replaces the bare Pod.

</details>

**2. What is the difference between ReplicaSet, ReplicationController and Deployment?**

<details><summary>Answer</summary>

ReplicationController and ReplicaSet both keep N Pods running. The ReplicaSet is newer (`apps/v1`) and supports set-based selectors; ReplicationController is legacy. A Deployment manages ReplicaSets and adds rolling updates, history and rollback. You normally write only Deployments.

</details>

**3. A Deployment has 4 replicas and default settings. How many Pods can exist and how many must be available during an update?**

<details><summary>Answer</summary>

25% of 4 is 1. So at most 5 Pods, not counting those that are still terminating, and at least 3 available.

</details>

**4. You pushed new code as `shop/api:1.0` again and ran `kubectl apply`. Nothing changed. Why?**

<details><summary>Answer</summary>

The Pod template is the same text, so no rollout starts. Also, with a fixed tag the policy is `IfNotPresent`, so nodes keep the old copy. Push a new tag and update the manifest.

</details>

**5. What is the difference between an init container and a sidecar?**

<details><summary>Answer</summary>

An init container runs before the app and must finish. A native sidecar is written in `initContainers` with `restartPolicy: Always`: it starts before the app, keeps running next to it, and stops after it. It also does not stop a Job from completing.

</details>

**6. A Service returns no answer, but the Pods are Running. What do you check first?**

<details><summary>Answer</summary>

Whether the Service selector matches the Pod labels, and whether the Pods are **Ready**. `kubectl get endpointslices -l kubernetes.io/service-name=NAME` shows if any Pod is behind the Service.

</details>

**7. `kubectl drain` never finishes. What are the likely reasons?**

<details><summary>Answer</summary>

A PodDisruptionBudget that allows no disruption (for example 1 replica with `minAvailable: 1`, or Pods that are not healthy), or a Pod with a long grace period. If it stops at once with an error, a flag is missing: `--ignore-daemonsets`, `--delete-emptydir-data`, or `--force` for bare Pods.

</details>

**8. A nightly CronJob sometimes runs twice at the same time. How do you handle it?**

<details><summary>Answer</summary>

Set `concurrencyPolicy: Forbid`, add `activeDeadlineSeconds` so that a stuck run ends, and make the work idempotent, because Kubernetes can't promise exactly one run.

</details>

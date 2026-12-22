# Advanced Kubernetes — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Kubernetes API](01-kubernetes-api.md) | Everything is an HTTP call to the API server; `apiVersion` = group/version; CRDs add kinds |
| 2 | [Deployment strategies](02-deployment-strategies.md) | Recreate, rolling (default), blue/green (switch the Service), canary (small share first) |
| 3 | [Static Pods](03-static-pods.md) | The kubelet runs them from a folder on the node; used for the control plane |
| 4 | [Container patterns](04-container-patterns.md) | Init = before, sidecar = next to, ambassador = way out, adapter = translate |
| 5 | [Probes](05-probes.md) | Startup and liveness restart; readiness only stops traffic |
| 6 | [StatefulSets](06-statefulsets.md) | Fixed name, own DNS name and own disk for each Pod |
| 7 | [CPU and memory](07-cpu-and-memory.md) | Request = reserve, limit = maximum; CPU is throttled, memory is killed |
| 8 | [Autoscaling](08-autoscaling.md) | HPA = more Pods, VPA = bigger Pods, node autoscaler = more machines, KEDA = events |
| 9 | [Graceful shutdown and PDB](09-graceful-shutdown-and-pdb.md) | preStop sleep + SIGTERM handler; a PDB limits evictions |
| 10 | [Helm](10-helm-basics.md) | Templates + values = release, with history and rollback |

## Cheat sheet

```bash
# no-run  (templates)
kubectl api-resources --api-group=apps
kubectl explain deployment.spec.strategy
kubectl get --raw /apis/apps/v1/namespaces/NS/deployments
kubectl apply -f app.yaml --dry-run=server

kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web --to-revision=2
kubectl rollout restart deployment/web
kubectl patch service shop -p '{"spec":{"selector":{"app":"shop","slot":"green"}}}'   # blue/green switch

kubectl logs POD -c SIDECAR
kubectl logs POD --previous                    # why did it restart?
kubectl describe pod POD                       # probe failures, OOMKilled, events
kubectl get endpointslices -l kubernetes.io/service-name=web

kubectl scale statefulset db --replicas=3
kubectl top pods --containers                  # needs metrics-server
kubectl get pod POD -o jsonpath='{.status.qosClass}'
kubectl describe resourcequota -n NS

kubectl autoscale deployment web --cpu=60% --min=2 --max=6
kubectl get hpa,pdb
kubectl drain NODE --ignore-daemonsets --delete-emptydir-data
kubectl uncordon NODE

helm template shop ./chart -f values-prod.yaml
helm upgrade --install shop ./chart -n shop --create-namespace -f values-prod.yaml --rollback-on-failure
helm history shop -n shop
helm rollback shop 2 -n shop
```

## Which strategy when

| Strategy | Downtime | Extra Pods | Rollback | Use for |
|---|---|---|---|---|
| Recreate | Yes | 0 | Redeploy | Two versions must never overlap |
| Rolling | No | A few | `rollout undo` | Normal releases |
| Blue/green | No | 100% | Switch the selector back | Big releases |
| Canary | No | A few | Scale the canary to 0 | Risky changes, high traffic |

## Which probe when

| Probe | Failure means | Check |
|---|---|---|
| Startup | Restart | Slow start: `failureThreshold × periodSeconds` = the longest allowed start |
| Liveness | Restart | Only the process itself, never the database |
| Readiness | No traffic, no restart | Can I answer right now? |

## Which workload when

| Need | Use |
|---|---|
| Stateless app | Deployment |
| Own name and disk per Pod | StatefulSet |
| One Pod on each node | DaemonSet |
| Run once, or on a schedule | Job / CronJob |
| Part of the control plane | Static Pod |

## Resources in four lines

- **QoS**: Guaranteed (request = limit everywhere), Burstable (something set), BestEffort (nothing set, evicted first).
- **LimitRange** = defaults and limits per container. **ResourceQuota** = total for the namespace.
- **OOMKilled** = the container passed its own limit. **Evicted** = the node ran short.
- **HPA**: wanted = round up(current × value / target). The percentage is of the **request**.

## Traps to remember

- Without a readiness probe, a rolling update can replace good Pods with broken ones.
- Liveness that checks the database turns a small outage into a big one.
- `timeoutSeconds` for probes is **1** by default.
- A native sidecar needs `restartPolicy: Always` **in `initContainers`**. Without it, the Pod hangs in `Init`.
- Deleting a StatefulSet or scaling it down keeps the PVCs. Deleting the **namespace** does not.
- Three replicas of `postgres` in a StatefulSet are three separate databases.
- Remove `replicas` from the Deployment file when an HPA is used.
- Quota errors are in the **ReplicaSet** events, not in the output of `kubectl apply`.
- A PDB that allows 0 disruptions blocks node drains for ever.
- Process 1 without a SIGTERM handler waits for SIGKILL: every stop takes 30 seconds.
- A backup file in `/etc/kubernetes/manifests` is run as a second Pod.
- Deleting a CRD deletes all its objects.

### One line to remember

**Tell Kubernetes the truth about your app — when it is ready, what it needs, how it stops — and it can do the rest.**

## Practice questions

**1. A Deployment has 10 replicas and default rolling settings. How many Pods can exist during an update, and how many are always available?**

<details><summary>Answer</summary>

At most 13 in total (`maxSurge` 25% = 2.5, rounded up to 3) and at least 8 available (`maxUnavailable` 25% = 2.5, rounded down to 2).

</details>

**2. The database is down for two minutes and all API Pods go into `CrashLoopBackOff`. What is probably wrong?**

<details><summary>Answer</summary>

The liveness probe checks the database. A restart can't repair the database, it only adds load. Liveness must check only the process itself. Handle the database error in the app, or at most in readiness.

</details>

**3. What is a native sidecar, and which two old problems does it solve?**

<details><summary>Answer</summary>

A container in `initContainers` with `restartPolicy: Always`. It starts before the app and stops after it, so the order is right. And it does not keep a Job from completing.

</details>

**4. A container shows `OOMKilled`, exit code 137. Another app is slow, but its node is idle. Explain both.**

<details><summary>Answer</summary>

The first used more memory than its limit and the kernel killed it. The second probably reaches its **CPU limit** and is throttled, even though the node has free CPU. Check the memory use and raise that limit if it is no leak; raise or remove the CPU limit for the second.

</details>

**5. You delete `web-1` of a StatefulSet. What comes back, and what about its data?**

<details><summary>Answer</summary>

A new Pod with the same name `web-1` and the same DNS name. It mounts the same claim, `data-web-1`, so the data is still there. Only the IP can be different.

</details>

**6. `kubectl get hpa` shows `<unknown>/60%`. Give two likely reasons.**

<details><summary>Answer</summary>

metrics-server is missing or not working, or the containers have no CPU **request**, so no percentage can be calculated.

</details>

**7. Users see a few `connection refused` errors at each release, though readiness probes exist. Why, and what do you change?**

<details><summary>Answer</summary>

When a Pod stops, SIGTERM and the removal from the Service happen at the same time. The app closes its port while some proxies still send requests. Add a `preStop` sleep of 5–10 seconds, handle SIGTERM and finish open requests, and keep the grace period longer than both together.

</details>

**8. `kubectl delete pod kube-apiserver-node1 -n kube-system` seems to work, but the API server never stops. Why?**

<details><summary>Answer</summary>

It is a static Pod. You deleted only the mirror object, and the kubelet created it again. The real definition is the file in `/etc/kubernetes/manifests/` on the node.

</details>

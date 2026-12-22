# Projects and practice — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Full project](01-full-project.md) | Web + API + Redis: Secret, ConfigMap, probes, PVC, update, rollback |
| 2 | [Gitea](02-gitea-private-git-server.md) | A stateful app: one replica, `Recreate`, a disk, backups |
| 3 | [Java remote debug](03-remote-debug-java.md) | JDWP on `127.0.0.1:5005`, reached with `port-forward` |
| 4 | [Troubleshooting](04-troubleshooting-guide.md) | Status → describe → logs → endpoints |
| 5 | [Interview questions](05-interview-questions.md) | 35 questions over all sections |

## Order for deploying an app

```text
1 namespace      2 Secret + ConfigMap     3 database (StatefulSet + PVC), wait for Ready
4 API (Deployment + Service + probes)     5 web     6 test with port-forward
7 Ingress / Gateway + TLS                 8 update, watch, rollback if needed
```

## Cheat sheet

```bash
# no-run  (templates)
# deploy, watch, go back
kubectl create secret generic db -n app --from-literal=password="$(openssl rand -hex 16)"
kubectl diff -f . ; kubectl apply -f .
kubectl rollout status deploy/api -n app --timeout=180s
kubectl rollout history deploy/api -n app
kubectl rollout undo deploy/api -n app
kubectl rollout restart deploy/api -n app          # after a ConfigMap change
kubectl port-forward -n app svc/web 8080:80

# Helm
helm repo add NAME URL ; helm repo update
helm show values NAME/CHART --version X.Y.Z > defaults.yaml
helm upgrade --install REL NAME/CHART -n app --version X.Y.Z -f values.yaml
helm rollback REL 1 -n app

# find the problem
kubectl get pods -o wide
kubectl describe pod POD
kubectl logs POD --previous
kubectl events --types=Warning
kubectl get endpointslices -l kubernetes.io/service-name=SVC
kubectl debug POD -it --image=busybox:1.37 --target=app

# Java
kubectl patch deploy/app --patch-file debug-patch.yaml
kubectl port-forward deploy/app 5005:5005
kubectl exec deploy/app -- jcmd 1 Thread.print
```

## Symptom, command, fix

| Symptom | Command | Usual fix |
|---|---|---|
| `Pending` | `describe pod` | Lower requests, add a node, fix taint, affinity or PVC |
| `ImagePullBackOff` | `describe pod` | Fix name or tag, `imagePullSecrets`, CPU type; load a local image |
| `CreateContainerConfigError` | `describe pod` | Create the missing Secret, ConfigMap or key |
| `CrashLoopBackOff` | `logs --previous` | Fix config or app; add a `startupProbe` |
| `OOMKilled` (137) | `describe pod`, `top pod` | Find the leak, or raise the limit |
| Running, `0/1` | `describe pod` | Fix probe port or path, or the dependency |
| Service does not answer | `get endpointslices` | Selector = labels, `targetPort` = app port |

## Which probe checks what

| Probe | Fails → | Check |
|---|---|---|
| Startup | Restart after all tries | "Has it started?" for slow apps |
| Readiness | No traffic | App **and** what it needs |
| Liveness | Restart | Only the app itself |

## Stateless or stateful

| | API, web | Database, Gitea |
|---|---|---|
| Object | Deployment | StatefulSet, or Deployment with 1 replica |
| Update | Rolling, `maxUnavailable: 0` | One by one, or `Recreate` |
| Disk | None | PVC |
| Backup | Git is enough | **Needed, and tested** |

## Traps to remember

- A liveness probe on the database turns one problem into many restarts.
- `rollout undo` fixes the cluster, not Git, and not the database schema.
- Environment variables from a ConfigMap change only after a restart.
- JDWP has no password. Never put port 5005 in a Service.
- A breakpoint stops the health endpoint too, so liveness kills the Pod. Remove the probe while you debug.
- SQLite + two Pods = damaged data.
- Pin the version of a Helm chart; value names change.
- Don't delete a broken Pod before you have read its events and logs.

### One line to remember

**The status tells you how far the Pod came; `describe` tells you why it stopped there.**

## Practice questions

**1. During an update the new Pod has `ImagePullBackOff`. Are the users affected?**

<details><summary>Answer</summary>

Not with a rolling update and `maxUnavailable: 0`. The new Pod never becomes Ready, so the old Pods stay. Run `kubectl rollout undo`, fix the image tag, and also correct it in Git.

</details>

**2. Why is Redis a StatefulSet in the project, but the API a Deployment?**

<details><summary>Answer</summary>

Redis must get the same disk and the same name after a restart. The API keeps no data, so any copy is as good as another, and it can roll and scale freely.

</details>

**3. Redis is down for a minute. What happens to the API Pods?**

<details><summary>Answer</summary>

The readiness probe `/readyz` fails, so they are taken out of the Service. The liveness probe `/healthz` does not ask Redis, so they are not restarted. When Redis is back, they become Ready by themselves.

</details>

**4. Why does the Gitea Deployment use `Recreate`?**

<details><summary>Answer</summary>

With a rolling update, two Pods would run for a moment and write to the same SQLite file, on a `ReadWriteOnce` disk. `Recreate` stops the old Pod first. The price is a short downtime.

</details>

**5. Your debug session ends after about 30 seconds each time. Why?**

<details><summary>Answer</summary>

At the breakpoint all JVM threads stop, also the one that answers the health check. The liveness probe fails 3 times (every 10 seconds by default), and the kubelet restarts the container. Remove the liveness probe while you debug.

</details>

**6. A guide uses `address=*:5005` and a Service for the port. What do you say?**

<details><summary>Answer</summary>

It is dangerous: JDWP has no login, so everyone who reaches the port can run code in the JVM. Use `address=127.0.0.1:5005` and `kubectl port-forward`, which uses your cluster rights.

</details>

**7. All Pods are Ready, but the Service gives no answer. What are your first two checks?**

<details><summary>Answer</summary>

`kubectl get endpointslices -l kubernetes.io/service-name=NAME`. If there are no addresses, compare the Service's selector with the Pod labels. If there are addresses, check that `targetPort` is the port where the app listens.

</details>

**8. A Java app is OOMKilled, though its heap looks fine. What can it be?**

<details><summary>Answer</summary>

The limit counts all memory of the container: heap, threads, metaspace, native buffers and files in memory-based volumes. Leave space between the heap and the limit, for example `-XX:MaxRAMPercentage=75`, and measure with `jcmd` and `kubectl top`.

</details>

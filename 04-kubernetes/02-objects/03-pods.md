# Pods

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## What it is and why it exists

A **Pod** is the smallest thing you can run in Kubernetes: one or more containers that are always placed **together on one node**. The containers share:

- one **IP address** and port space (they reach each other on `localhost`),
- **volumes** you define in the Pod,
- one life: they are scheduled, and removed, together.

Most Pods have **one** container. Think of the Pod as a thin wrapper that gives the container an IP, volumes and a status.

Three facts to remember:

1. A Pod is placed on a node **once**. It never moves. It can only be replaced by a new Pod.
2. A replacement has a new IP and a new UID, even if the name is the same.
3. A bare Pod that is deleted, or whose node dies, **does not come back**. That is why real apps use a [Deployment](11-deployments.md).

## Create a Pod

The quick way is a command, and the lasting way is a file. `--dry-run=client -o yaml` writes the file for you:

```bash
kubectl create namespace obj-pods
kubectl wait --for=create serviceaccount/default -n obj-pods --timeout=30s
kubectl run web --image=nginx:1.29-alpine --port=80 --dry-run=client -o yaml
```

A clean version:

```yaml
# file: web.yaml
apiVersion: v1            # which API
kind: Pod                 # which object
metadata:                 # who it is
  name: web
  labels:
    app: web
spec:                     # what you want
  containers:
    - name: nginx
      image: nginx:1.29-alpine
      ports:
        - containerPort: 80
      resources:
        requests: {cpu: 50m, memory: 32Mi}
        limits: {memory: 128Mi}
```

```bash
kubectl apply -f web.yaml -n obj-pods
kubectl wait --for=condition=Ready pod/web -n obj-pods --timeout=80s
kubectl get pod web -n obj-pods -o wide
```

Everyday commands:

```bash
kubectl describe pod web -n obj-pods       # details and Events
kubectl logs web -n obj-pods --tail=5      # output of the app
kubectl get pod web -n obj-pods -o yaml    # everything, including status
```

To open it in your browser for a test:

```bash
# no-run  (keeps running until Ctrl+C)
kubectl port-forward pod/web 8080:80 -n obj-pods     # then open http://localhost:8080
```

## Life of a Pod

```text
 apply
   |
   v
Pending --> (node chosen, images pulled, init containers run) --> Running
                                                                    |
                                 all containers ended               |
                          +-----------------------------------------+
                          v                                         v
                     Succeeded (all exit 0)                Failed (at least one failed)
```

### Phase

`status.phase` is a short summary.

| Phase | Meaning |
|---|---|
| **Pending** | Accepted, but not all containers are set up. Waiting for a node, or pulling images |
| **Running** | On a node, all containers created, and at least one is running, starting or restarting |
| **Succeeded** | All containers ended with success and won't restart |
| **Failed** | All containers ended, at least one with an error, and won't restart |
| **Unknown** | The control plane can't get the state, usually a lost node |

### STATUS in `kubectl get pods` is not the phase

That column shows the most useful reason it can find. `CrashLoopBackOff`, `ImagePullBackOff`, `Completed` and `Terminating` are **not** phases. A Pod in `CrashLoopBackOff` normally has the phase `Running`.

### Container states

Each container has its own state: **Waiting** (with a reason), **Running** (since when) or **Terminated** (reason and exit code). `kubectl describe pod` shows them, plus the **Last State**, which tells you why the previous run ended.

### Conditions

| Condition | True when |
|---|---|
| `PodScheduled` | A node was chosen |
| `PodReadyToStartContainers` | Network and volumes are set up |
| `Initialized` | All init containers finished |
| `ContainersReady` | All containers are ready |
| `Ready` | The Pod may receive traffic from Services |

**Running is not Ready.** A Java app can run for 40 seconds before it can answer. A **readiness probe** tells Kubernetes when it can; see [Advanced Kubernetes](../08-advanced/README.md).

## Restart policy

`restartPolicy` is set for the whole Pod and says what the kubelet does when a container ends.

| Policy | Exit 0 | Exit with error | Used by |
|---|---|---|---|
| **Always** (default) | Restart | Restart | Servers: Deployment, DaemonSet, StatefulSet |
| **OnFailure** | Stop | Restart | Jobs |
| **Never** | Stop | Stop | Jobs, one-time tasks, debugging |

The restart happens **in the same Pod, on the same node**. It does not create a new Pod.

Compare `Never` and `Always` with a container that ends with success:

```bash
kubectl run once --image=busybox:1.37 --restart=Never -n obj-pods -- sh -c 'echo done'
kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/once -n obj-pods --timeout=80s
kubectl logs once -n obj-pods

kubectl run again --image=busybox:1.37 --restart=Always -n obj-pods -- sh -c 'echo done'
kubectl wait --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=CrashLoopBackOff \
  pod/again -n obj-pods --timeout=80s
kubectl get pods -n obj-pods
```

`again` did nothing wrong. It ended with exit code 0, but `Always` restarts it anyway. So `CrashLoopBackOff` can also mean "this program is finished, and you told me to keep it running".

## CrashLoopBackOff

It means: the container keeps ending, and Kubernetes **waits longer and longer** before each restart: 10 s, 20 s, 40 s … up to 5 minutes. After 10 minutes of good running, the counter resets.

```yaml
# file: crash.yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash
spec:
  containers:
    - name: api
      image: busybox:1.37
      command: ["sh", "-c", "echo 'ERROR: DB_URL is not set' >&2; exit 1"]
```

```bash
kubectl apply -f crash.yaml -n obj-pods
kubectl wait --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=CrashLoopBackOff \
  pod/crash -n obj-pods --timeout=80s
kubectl logs crash -n obj-pods --previous      # output of the run that died
kubectl get pod crash -n obj-pods \
  -o jsonpath='exit code: {.status.containerStatuses[0].lastState.terminated.exitCode}{"\n"}'
```

| Exit code | Usual cause |
|---|---|
| `0` | The program finished; wrong restart policy or wrong command |
| `1`, `2` | Error in the app or its config: read the logs |
| `126`, `127` | Command can't run / not found |
| `137` | Killed with SIGKILL: out of memory, or it did not stop in time |
| `143` | Stopped with SIGTERM, a normal stop |

## How a Pod stops

```text
kubectl delete pod
  |-- the Pod is marked Terminating, and leaves the Services
  |-- preStop hook runs (if there is one)
  |-- SIGTERM to process 1 of each container
  |-- up to 30 s of waiting (terminationGracePeriodSeconds)
  '-- SIGKILL to what is still alive, then the Pod object is removed
```

- Your app should **catch SIGTERM**, stop taking new work, finish open requests, and exit.
- If a shell script is process 1, it may not pass the signal on. End the script with `exec node server.js`.
- `kubectl delete pod x --grace-period=0 --force` removes only the record at once. The process may still run on a lost node, so avoid it for databases.

```bash
kubectl delete pod web -n obj-pods
kubectl get pod web -n obj-pods || true        # NotFound: nobody creates it again
```

## What can you change on a running Pod?

Very little. You can change the **image**, labels and annotations, and a few other fields. Since v1.35, changing CPU and memory in place is stable too, through the `resize` subresource:

```bash
kubectl apply -f web.yaml -n obj-pods
kubectl wait --for=condition=Ready pod/web -n obj-pods --timeout=80s
kubectl patch pod web -n obj-pods --subresource resize \
  -p '{"spec":{"containers":[{"name":"nginx","resources":{"requests":{"cpu":"80m"}}}]}}'
kubectl get pod web -n obj-pods -o jsonpath='{.spec.containers[0].resources}{"\n"}'
```

For everything else, delete and create again, or better, change the Deployment and let it replace the Pods.

## Where to look when a Pod is not fine

| STATUS | First command |
|---|---|
| `Pending` | `kubectl describe pod` → Events: no room, taints, no volume |
| `ContainerCreating` for long | `kubectl describe pod` → volume, Secret or network problem |
| `ImagePullBackOff` | [Images](02-images.md#when-the-pull-fails) |
| `CrashLoopBackOff` | `kubectl logs --previous` |
| `Running`, but `0/1` ready | The readiness probe fails: describe, then logs |
| `Terminating` for long | App ignores SIGTERM, a finalizer, or a dead node |

## Common mistakes

- Running bare Pods in production.
- Putting the API **and** the database in one Pod. They must scale and update separately.
- Saving a Pod IP in a config file. Use a Service name.
- Reading `kubectl logs` of the new container after a crash, instead of `--previous`.

## Clean up

```bash
kubectl delete namespace obj-pods
```

---

← [Images](02-images.md) | [Section overview](README.md) · [Quick view](notes.md) | [Running a command in a Pod's containers](04-run-a-command.md) →

# Troubleshooting guide (my addition)

> Part of **Projects and practice** (GeeksforGeeks Kubernetes tutorial, section 9). Notes are in my own words.

Most problems are one of six. Here each one is made on purpose, so you can see the symptom, find the reason with a command, and fix it.

## The method

```text
1. kubectl get pods -o wide        which STATUS? how many RESTARTS? which node?
2. kubectl describe pod POD        read the Events at the end
3. kubectl logs POD [--previous]   what does the app say?
4. kubectl get endpointslices      does the Service know the Pod?
```

The status tells you **how far** the Pod came, so you know where to look:

```text
Pending ----> image pull ----> start ----> Running ----> Ready ----> traffic
   |              |              |            |             |            |
no node fits  ImagePull-    CrashLoop-    OOMKilled     probe fails  Service has
              BackOff       BackOff                                  no endpoints
```

| Status | Look at first |
|---|---|
| `Pending` | `describe`: scheduler message |
| `ContainerCreating` for minutes | `describe`: a volume, Secret or ConfigMap is missing, or the network plugin fails |
| `ErrImagePull`, `ImagePullBackOff` | `describe`: image name, registry login |
| `CreateContainerConfigError` | `describe`: a Secret or ConfigMap, or a key in it, is missing |
| `CrashLoopBackOff` | `logs --previous` |
| `OOMKilled` | `describe`: Last State, memory limit |
| `Running` but `0/1` | `describe`: readiness probe |
| `Terminating` for long | Finalizer, or the node is down ([kubectl section](../06-kubectl/README.md)) |

```bash
kubectl create namespace trouble
```

## 1. Pending

**Meaning:** the Pod is saved, but no node was found (or its volume is not ready).

```yaml
# file: pending.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pending
spec:
  containers:
    - name: app
      image: nginx:1.29-alpine
      resources:
        requests: { cpu: "500" }     # 500 cores; meant 500m
```

```bash
kubectl apply -n trouble -f pending.yaml
kubectl wait -n trouble pod/pending --timeout=30s \
  --for=jsonpath='{.status.conditions[?(@.type=="PodScheduled")].reason}'=Unschedulable
kubectl get pod pending -n trouble -o jsonpath='{.status.conditions[?(@.type=="PodScheduled")].message}{"\n"}'
```

Output looks like this (example):

```text
0/1 nodes are available: 1 Insufficient cpu. …
```

| Message | Fix |
|---|---|
| `Insufficient cpu` / `memory` | Lower the **requests**, or add nodes. Real use does not count, only requests |
| `didn't match Pod's node affinity/selector` | Fix `nodeSelector`, or label the node |
| `had untolerated taint` | Add a toleration, or remove the taint |
| `unbound immediate PersistentVolumeClaims` | `kubectl get pvc,storageclass`: no such class, or no default one |
| No event at all | Is the scheduler running? A quota stops Pods **before** this: look at the ReplicaSet's events |

## 2. ImagePullBackOff

**Meaning:** the node can't get the image. `ErrImagePull` is the failure; `BackOff` is the waiting time before the next try (up to 5 minutes).

```bash
kubectl run badimage -n trouble --image=nginx:1.29-alpin
kubectl wait -n trouble pod/badimage --timeout=120s \
  --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=ImagePullBackOff
kubectl events -n trouble --for pod/badimage --types=Warning
```

| In the event | Fix |
|---|---|
| `not found`, `manifest unknown` | Typo in name or tag, or the image was never pushed |
| `unauthorized`, `denied` | Private registry: create a pull secret and set `imagePullSecrets`. On a cloud, give the node role access |
| `toomanyrequests` | Docker Hub limit: log in, or use a mirror |
| `no matching manifest for linux/arm64` (or amd64) | Image was built for another CPU: `docker buildx build --platform …` |
| `no such host`, timeout | The **node** has no DNS or no way to the internet |
| Local image in kind or minikube | Load it into the cluster and don't use `latest` |

Fix here:

```bash
kubectl set image -n trouble pod/badimage badimage=nginx:1.29-alpine
kubectl wait -n trouble --for=condition=Ready pod/badimage --timeout=120s
```

## 3. CrashLoopBackOff

**Meaning:** the container starts and **ends** again and again. Kubernetes waits longer each time: 10 s, 20 s, 40 s, up to 5 minutes. It is not the error itself, only the waiting.

```yaml
# file: crash.yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash
spec:
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "test -n \"$DB_URL\" || { echo 'DB_URL is not set'; exit 1; }; sleep 3600"]
```

```bash
kubectl apply -n trouble -f crash.yaml
kubectl wait -n trouble pod/crash --timeout=120s \
  --for=jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'=1
kubectl logs -n trouble crash --previous
```

```text
DB_URL is not set
```

| Exit code | Usual meaning |
|---|---|
| 0 | The program finished normally. A Deployment needs a process that keeps running; use a Job for one-time work |
| 1 | Error in the app: read the logs |
| 126 / 127 | Command can't be run / not found: check `command` and `args` |
| 137 | Killed with SIGKILL: out of memory, or did not stop in time |
| 139 | Segmentation fault |
| 143 | Ended by SIGTERM: a normal stop |

If the logs are empty, look at `describe`: "Liveness probe failed" means that **Kubernetes** kills a healthy but slow app. Add a `startupProbe`.

To look around in a crashing image, start a copy with another command:

```bash
# no-run  (interactive)
kubectl debug -n trouble crash -it --copy-to=crash-copy --container=app -- sh
```

Fix here: give the variable. The environment of a Pod can't be changed, so create it again. (With a Deployment, `kubectl set env` is enough.)

```bash
kubectl delete pod crash -n trouble --now
kubectl run crash -n trouble --image=busybox:1.37 --env=DB_URL=redis://db --command -- \
  sh -c 'echo "using $DB_URL"; sleep 3600'
kubectl wait -n trouble --for=condition=Ready pod/crash --timeout=60s
```

## 4. OOMKilled

**Meaning:** the container used more memory than its **limit**, and the Linux kernel killed it. No error in the app's log, because it had no time to write one.

```yaml
# file: oom.yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom
spec:
  containers:
    - name: app
      image: busybox:1.37
      command: ["dd", "if=/dev/zero", "of=/dev/null", "bs=200M", "count=1"]   # needs a 200 MB buffer
      resources:
        requests: { memory: 32Mi }
        limits: { memory: 32Mi }
```

```bash
kubectl apply -n trouble -f oom.yaml
kubectl wait -n trouble pod/oom --timeout=120s \
  --for=jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'=OOMKilled
kubectl get pod oom -n trouble \
  -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}{"\n"}'
```

It shows exit code 137.

Fix, in this order:

1. Measure: `kubectl top pod --containers`, or a graph over days.
2. Memory that only grows is a **leak**. A higher limit only delays the crash.
3. If the need is real, raise the limit.
4. Tell the runtime about the limit. Java: `-XX:MaxRAMPercentage=75`. Node.js: `--max-old-space-size`, somewhat below the limit.

**Not the same:** `Evicted` means the whole **node** was low on memory or disk, and the kubelet removed Pods. Set honest requests.

**CPU** is different: over the CPU limit the app is not killed, only slowed down (throttled).

## 5. Running, but not Ready

**Meaning:** the process lives, but the readiness probe fails. The Pod gets **no traffic**, and a rollout stops here.

```yaml
# file: notready.yaml
apiVersion: v1
kind: Pod
metadata:
  name: notready
spec:
  containers:
    - name: web
      image: nginx:1.29-alpine
      readinessProbe:
        httpGet: { path: /, port: 8080 }   # nginx listens on 80
        periodSeconds: 3
```

```bash
kubectl apply -n trouble -f notready.yaml
kubectl wait -n trouble --for=jsonpath='{.status.phase}'=Running pod/notready --timeout=60s
until kubectl events -n trouble --for pod/notready | grep 'Readiness probe failed'; do sleep 2; done
kubectl exec -n trouble notready -- wget -qO- http://localhost:80 | grep '<title>'
```

| In the event | Reason |
|---|---|
| `connection refused` | Wrong port, app not started yet, or it listens only on `127.0.0.1` |
| `HTTP probe failed with statuscode: 404` | Wrong path |
| `statuscode: 401` or `302` to a login | Probe path needs a login. Make a public health path. (Codes 200–399 count as success) |
| `statuscode: 503` | The app says itself that it is not ready: a database it needs is missing |
| `context deadline exceeded` | Slower than `timeoutSeconds`, which is 1 by default |

Fix: correct the port, and apply. Probes of a Pod can't be changed, so here you delete and create it. With a Deployment, a new rollout does this.

## 6. Service without endpoints

**Meaning:** Pods run and are Ready, but the Service does not reach them. Almost always the **selector** and the labels are different.

```yaml
# file: service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop
spec:
  replicas: 2
  selector:
    matchLabels: { app: shop }
  template:
    metadata:
      labels: { app: shop }
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          resources:
            requests: { cpu: 20m, memory: 32Mi }
            limits: { memory: 64Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  selector: { app: shopp }     # typo
  ports:
    - port: 80
```

```bash
kubectl apply -n trouble -f service.yaml
kubectl rollout status -n trouble deployment/shop --timeout=120s
kubectl get endpointslices -n trouble -l kubernetes.io/service-name=shop
kubectl get service shop -n trouble -o jsonpath='{.spec.selector}{"\n"}'
kubectl get pods -n trouble -l app=shop --show-labels
```

The ENDPOINTS column has no addresses. Compare the last two outputs: `shopp` and `shop`. Fix and test:

```bash
kubectl patch service shop -n trouble -p '{"spec":{"selector":{"app":"shop"}}}'
kubectl wait -n trouble endpointslice -l kubernetes.io/service-name=shop --timeout=30s \
  --for=jsonpath='{.endpoints[0].conditions.ready}'=true
kubectl run client -n trouble --image=busybox:1.37 --restart=Never --command -- wget -qO- -T 5 http://shop
kubectl wait -n trouble --for=jsonpath='{.status.phase}'=Succeeded pod/client --timeout=60s
kubectl logs -n trouble client | grep '<title>'
```

> `kubectl get endpoints` still works in old guides, but the Endpoints API is deprecated since v1.33. Use **EndpointSlices**.

When a Service does not answer, go from the inside to the outside:

| Step | Test | If it fails |
|---|---|---|
| 1. App in the Pod | `kubectl exec POD -- wget -qO- localhost:PORT` | The app |
| 2. Pod Ready? | `kubectl get pods` | Readiness probe |
| 3. Endpoints? | `kubectl get endpointslices` | Selector and labels |
| 4. Ports | Service `targetPort` = port of the app | `targetPort` |
| 5. Name | `nslookup shop` in a Pod | CoreDNS; another namespace needs `shop.trouble` |
| 6. Blocked? | `kubectl get networkpolicy` | A policy drops it (typical: timeout, not "refused") |
| 7. From outside | Ingress or Gateway status | Controller, host name, class, TLS |

## Node problems

```bash
kubectl get nodes
kubectl describe nodes | grep -A8 'Conditions:'
```

| Condition | Meaning |
|---|---|
| `Ready=False` or `Unknown` | The kubelet is stopped, or the network plugin or connection is broken. On the node: `systemctl status kubelet`, `journalctl -u kubelet` |
| `DiskPressure=True` | Disk is full, often from images or logs. Pods are evicted |
| `MemoryPressure=True` | Node is low on memory |

On the node, `sudo crictl ps -a` and `sudo crictl logs ID` show containers when the API server is down. There is no `docker ps` there.

## Common mistakes

- Deleting the Pod at once. You lose the logs and events you need. Look first.
- Waiting for an hour. Events are kept for only 1 hour by default.
- Changing five things together. Change one and look again.
- Raising every limit "to be safe" without measuring.

## Clean up

```bash
kubectl delete namespace trouble
```

---

← [Remote debugging a Java app](03-remote-debug-java.md) | [Section overview](README.md) · [Quick view](notes.md) | [Interview questions](05-interview-questions.md) →

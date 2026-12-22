# CPU and memory management

> Part of **Advanced Kubernetes** (GeeksforGeeks Kubernetes tutorial, section 8). Notes are in my own words.

## Requests and limits

Many Pods share one node. Two numbers per container keep the peace:

| | **Request** | **Limit** |
|---|---|---|
| Means | "Reserve this much for me" | "Never give me more" |
| Used by | The **scheduler**, to choose a node | The **kernel** of the node, while running |
| Too low | Too many Pods on one node, slow or evicted | Throttled or killed |
| Too high | Paid but unused capacity, Pods stay `Pending` | No protection |

The scheduler looks only at **requests**, never at real use. A node can be "full" with 5% CPU used.

**Units**

- CPU: `1` = one core, `500m` = half a core. `1m` is the smallest step.
- Memory: `Mi` and `Gi` (powers of 2), or `M` and `G` (powers of 10). Careful: `400m` of memory means **0.4 bytes**.

If you set only a limit, the request becomes the same value.

```bash
kubectl create namespace adv-res
```

## Too much memory: killed. Too much CPU: slowed down

This difference is the most important part of the topic.

| | CPU | Memory |
|---|---|---|
| Over the limit | **Throttled**: waits for the next time slice | **OOMKilled**: the kernel kills it, exit code **137** |
| What you see | Slow answers, no error, no restart | `Reason: OOMKilled`, restarts, `CrashLoopBackOff` |
| Why | CPU time can be given later | Used memory can't be taken back |

```yaml
# file: limits.yaml
apiVersion: v1
kind: Pod
metadata:
  name: eats-memory
spec:
  restartPolicy: Never
  containers:
    - name: app
      image: busybox:1.37
      command: ["dd", "if=/dev/zero", "of=/dev/null", "bs=200M", "count=1"]   # needs a 200 MB buffer
      resources:
        requests: {cpu: 50m, memory: 32Mi}
        limits: {memory: 64Mi}
---
apiVersion: v1
kind: Pod
metadata:
  name: eats-cpu
spec:
  terminationGracePeriodSeconds: 2
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "while :; do :; done"]     # an endless loop
      resources:
        requests: {cpu: 50m, memory: 16Mi}
        limits: {cpu: 100m, memory: 32Mi}
```

```bash
kubectl apply -n adv-res -f limits.yaml
kubectl wait -n adv-res --for=jsonpath='{.status.phase}'=Failed pod/eats-memory --timeout=60s
kubectl get pod eats-memory -n adv-res -o jsonpath='{.status.containerStatuses[0].state.terminated.reason} {.status.containerStatuses[0].state.terminated.exitCode}{"\n"}'
```

It prints `OOMKilled 137` (128 + signal 9). The CPU eater is alive, but the kernel holds it back:

```bash
kubectl wait -n adv-res --for=condition=Ready pod/eats-cpu --timeout=60s
kubectl exec -n adv-res eats-cpu -- grep -E 'nr_periods|nr_throttled' /sys/fs/cgroup/cpu.stat || true
```

On nodes with cgroup v2, `nr_throttled` counts the time slices in which it had to stop, and it grows all the time.

## QoS classes: who is evicted first

Kubernetes puts each Pod in a **Quality of Service** class. You don't set it; it follows from your numbers.

| Class | Rule | When the node runs out of memory |
|---|---|---|
| **Guaranteed** | Every container has CPU **and** memory, with request = limit | Evicted last |
| **Burstable** | At least one request or limit, but not Guaranteed | In the middle |
| **BestEffort** | No requests and no limits at all | Evicted first |

```yaml
# file: qos.yaml
apiVersion: v1
kind: Pod
metadata: {name: qos-guaranteed}
spec:
  containers:
    - name: web
      image: nginx:1.29-alpine
      resources:
        requests: {cpu: 50m, memory: 64Mi}
        limits: {cpu: 50m, memory: 64Mi}
---
apiVersion: v1
kind: Pod
metadata: {name: qos-burstable}
spec:
  containers:
    - name: web
      image: nginx:1.29-alpine
      resources:
        requests: {cpu: 50m, memory: 32Mi}
        limits: {cpu: 200m, memory: 128Mi}
---
apiVersion: v1
kind: Pod
metadata: {name: qos-besteffort}
spec:
  containers:
    - name: web
      image: nginx:1.29-alpine
```

```bash
kubectl apply -n adv-res -f qos.yaml
kubectl wait -n adv-res --for=condition=Ready pod/qos-guaranteed pod/qos-burstable pod/qos-besteffort --timeout=60s
kubectl get pods -n adv-res -o custom-columns='POD:.metadata.name,QOS:.status.qosClass'
```

**OOMKilled and evicted are not the same.** OOMKilled: one container passed **its own** limit, and it restarts in the same Pod. Evicted: the **node** is short of memory or disk, the kubelet stops the whole Pod, and a controller makes a new one elsewhere.

## Changing resources without a restart

Since v1.35 **in-place resize** is stable. CPU and memory of a running Pod can change through the `resize` subresource (kubectl 1.32 or newer):

```bash
kubectl patch pod qos-burstable -n adv-res --subresource resize \
  -p '{"spec":{"containers":[{"name":"web","resources":{"requests":{"cpu":"100m"},"limits":{"cpu":"300m"}}}]}}'
kubectl wait -n adv-res --for=jsonpath='{.status.containerStatuses[0].resources.requests.cpu}'=100m pod/qos-burstable --timeout=60s
kubectl get pod qos-burstable -n adv-res        # RESTARTS is still 0
```

The QoS class can't change this way. For a Deployment, still change the template: new Pods come from there.

**Pod-level resources** (stable since v1.38) set one budget for the whole Pod, which its containers share. This is handy with sidecars:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-budget
spec:
  resources:
    requests: {cpu: 200m, memory: 128Mi}
    limits: {cpu: 500m, memory: 256Mi}
  containers:
    - {name: app, image: "nginx:1.29-alpine"}
    - {name: helper, image: "busybox:1.37", command: ["sleep", "3600"]}
```

## Rules for a namespace

Teams forget to set the numbers, or take too much. An admin can put two objects in each namespace:

| Object | Controls | Level |
|---|---|---|
| **LimitRange** | Default, smallest and largest values | Each container, Pod or PVC |
| **ResourceQuota** | The total sum, and the number of objects | The whole namespace |

```bash
kubectl delete -n adv-res -f limits.yaml -f qos.yaml
```

```yaml
# file: rules.yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: container-defaults
spec:
  limits:
    - type: Container
      defaultRequest: {cpu: 100m, memory: 64Mi}   # used if no request is given
      default: {cpu: 200m, memory: 128Mi}         # used if no limit is given
      max: {memory: 512Mi}
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-budget
spec:
  hard:
    requests.cpu: 500m
    requests.memory: 512Mi
    limits.memory: 1Gi
    pods: "5"
    count/deployments.apps: "3"
```

```bash
kubectl apply -n adv-res -f rules.yaml
kubectl create deployment web -n adv-res --image=nginx:1.29-alpine --replicas=8
kubectl wait -n adv-res --for=jsonpath='{.status.readyReplicas}'=5 deployment/web --timeout=80s
kubectl get pods -n adv-res -l app=web -o jsonpath='{.items[0].spec.containers[0].resources}{"\n"}'
kubectl describe resourcequota team-budget -n adv-res
```

We asked for 8 Pods without any numbers. The LimitRange filled in 100m / 64Mi, and the quota stopped at 5. **`kubectl create` shows no error**, because the ReplicaSet is the one that fails. Look there:

```bash
kubectl get events -n adv-res --field-selector reason=FailedCreate | tail -3
```

A single container above the maximum is refused at once:

```bash
kubectl create -n adv-res -f - <<'EOF' || true
apiVersion: v1
kind: Pod
metadata: {name: too-big}
spec:
  containers:
    - name: web
      image: nginx:1.29-alpine
      resources:
        requests: {memory: 1Gi}
        limits: {memory: 1Gi}
EOF
```

- Both are checked only when a Pod is **created** (or resized). Pods that already run are not touched.
- If a quota covers `requests.cpu`, every new Pod **must** have a CPU request. So use a LimitRange next to it, to give defaults.

## How to choose good numbers

1. Run the app with realistic load and look at the real use:

```bash
# no-run  (needs metrics-server)
kubectl top pods -n adv-res --containers
kubectl top nodes
```

2. **Memory request** = the normal peak. **Memory limit** = the same or a bit more. A limit far above the request means the node promises memory that it doesn't have.
3. **CPU request** = normal use under load. It also decides the share each container gets when the node is busy.
4. **CPU limit**: teams disagree. Without one, a container can use idle CPU, and requests still protect the neighbours. With one, cost and speed are predictable, but you risk throttling when the node is idle. Common advice: always limit memory; limit CPU for shared clusters and batch work.
5. Look again after some weeks. The [VerticalPodAutoscaler](08-autoscaling.md) can suggest values.

**Runtimes need to know the limit too.** For Java use `-XX:MaxRAMPercentage=75` instead of a fixed `-Xmx`. For Node set `--max-old-space-size` (in MB) to about 75% of the limit. Otherwise the heap may grow past the limit before garbage is collected.

## Reading the symptoms

| You see | Likely cause | Do |
|---|---|---|
| `Pending`, event `Insufficient cpu` | Requests don't fit on any node | Lower the requests or add nodes |
| `OOMKilled`, exit 137 | Limit too low, or a memory leak | Check the memory graph first, then raise the limit |
| Slow, but the node is idle | CPU throttling | Raise or remove the CPU limit |
| Status `Evicted` | Node pressure, Pod used more than its request | Set an honest memory request |
| Fewer Pods than `replicas`, no error | ResourceQuota | `kubectl describe replicaset`, `describe quota` |

Exit code 137 only says "killed with SIGKILL". It can also be a container that did not stop within its grace period, so check the `Reason`.

## Clean up

```bash
kubectl delete namespace adv-res
```

---

← [StatefulSets](06-statefulsets.md) | [Section overview](README.md) · [Quick view](notes.md) | [Autoscaling (my addition)](08-autoscaling.md) →

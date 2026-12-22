# Autoscaling (my addition)

> Part of **Advanced Kubernetes** (GeeksforGeeks Kubernetes tutorial, section 8). Notes are in my own words.

## Three things can scale

| What | Tool | Changes | Part of Kubernetes? |
|---|---|---|---|
| **Number of Pods** (horizontal) | **HPA**, HorizontalPodAutoscaler | `replicas` | Yes, but needs metrics-server for CPU and memory |
| **Size of Pods** (vertical) | **VPA**, VerticalPodAutoscaler | Requests and limits | Separate install |
| **Number of nodes** | **Cluster Autoscaler** or **Karpenter** | Virtual machines | Separate install, or a cloud option |
| Pods from **events** (queue, schedule), also to 0 | **KEDA** | `replicas`, through an HPA | Separate install |

They work as a chain:

```text
more load -> HPA wants more Pods -> no room: Pods are Pending -> node autoscaler adds a node -> Pods start
```

## HPA: how it decides

Every 15 seconds the controller compares the real metric with your target:

```text
wanted replicas = round up ( current replicas × current value / target value )
```

Example: 3 Pods, average CPU 90%, target 60%. 3 × 90 / 60 = 4.5, so **5** Pods.

- **Utilization is a percentage of the request**, not of the node or the limit. No CPU request means no scaling.
- Differences below 10% are ignored (the **tolerance**).
- With several metrics, the largest answer wins.
- Up is fast. Down waits: the highest value of the last **5 minutes** counts, so short dips don't remove Pods.

## metrics-server

The HPA reads CPU and memory from metrics-server. Many local clusters don't have it. Without it, `kubectl get hpa` shows `<unknown>`.

```bash
# no-run  (choose the line for your cluster)
minikube addons enable metrics-server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
# kind only: its kubelets have self-signed certificates, so for a local test:
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl top nodes        # works after about a minute
```

## HPA example

The app burns some CPU on each request.

```yaml
# file: app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hash
spec:
  # no "replicas" here: the HPA owns that number
  selector:
    matchLabels: {app: hash}
  template:
    metadata:
      labels: {app: hash}
    spec:
      containers:
        - name: app
          image: node:22-alpine
          command:
            - node
            - -e
            - |
              process.on('SIGTERM', () => process.exit(0));
              require('http').createServer((req, res) => {
                let x = 0;
                for (let i = 0; i < 1e7; i++) x += Math.sqrt(i);
                res.end('done\n');
              }).listen(3000);
          ports:
            - {name: http, containerPort: 3000}
          readinessProbe:
            tcpSocket: {port: http}
            periodSeconds: 2
          resources:
            requests: {cpu: 100m, memory: 64Mi}     # the HPA needs the CPU request
            limits: {cpu: 300m, memory: 128Mi}
---
apiVersion: v1
kind: Service
metadata:
  name: hash
spec:
  selector: {app: hash}
  ports:
    - {port: 80, targetPort: http}
```

```yaml
# file: hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: hash
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: hash
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: {type: Utilization, averageUtilization: 60}
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60     # default 300; short here for the demo
      policies:
        - {type: Pods, value: 1, periodSeconds: 30}    # remove at most 1 Pod per 30 s
```

```bash
kubectl create namespace adv-scale
kubectl apply -n adv-scale -f app.yaml -f hpa.yaml
kubectl rollout status -n adv-scale deployment/hash --timeout=80s
kubectl get hpa -n adv-scale
kubectl describe hpa hash -n adv-scale
```

Make load and watch it grow:

```bash
# no-run  (needs metrics-server; stop the watch with Ctrl+C)
kubectl create deployment load -n adv-scale --image=busybox:1.37 --replicas=2 \
  -- sh -c 'while true; do wget -qO- http://hash >/dev/null; done'
kubectl get hpa hash -n adv-scale --watch
kubectl delete deployment load -n adv-scale      # some minutes later the Pods go down again
```

Output looks like this (example):

```text
NAME   REFERENCE         TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
hash   Deployment/hash   cpu: 1%/60%     2         6         2          1m
hash   Deployment/hash   cpu: 240%/60%   2         6         6          2m
```

The short form without a file: `kubectl autoscale deployment hash --cpu=60% --min=2 --max=6`.

### Which metric?

| `type` | Source | Example |
|---|---|---|
| `Resource` | metrics-server | Average CPU of the Pods |
| `ContainerResource` | metrics-server | CPU of the `app` container only, without the sidecar |
| `Pods` | A custom metrics adapter | Requests per second per Pod |
| `Object` | A custom metrics adapter | Requests on one Ingress |
| `External` | An external metrics adapter | Messages in a queue |

CPU suits work that really uses CPU. An API that mostly **waits** for a database has low CPU even when it is slow; requests per second is better there. Memory is a poor metric for many apps, because runtimes don't give memory back after the load.

`autoscaling/v2beta2` from old guides was removed in v1.26. Use `autoscaling/v2`.

## VPA

The VPA watches real use and **recommends** or **sets** requests. It is a custom resource, so install it first.

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: hash
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: hash
  updatePolicy:
    updateMode: "Off"        # only recommend; read it with kubectl describe vpa hash
```

| `updateMode` | What it does |
|---|---|
| `Off` | Only writes a recommendation. A safe start |
| `Initial` | Sets values when a Pod is created |
| `Recreate` | Evicts running Pods to give them new values |
| `InPlaceOrRecreate` | Resizes in place if possible, else evicts |

`Auto` is deprecated and acts like `Recreate`.

**Don't let HPA and VPA use the same metric.** The VPA raises the CPU request, so the utilization falls, so the HPA removes Pods, and they work against each other. HPA on CPU plus VPA in `Off` mode is a good pair.

## Node autoscaling

If Pods are `Pending` because no node has room, a node autoscaler adds a machine. When nodes are nearly empty, it moves the Pods and removes the machine. It looks only at **requests**, not at real use, so wrong requests cost real money.

| | Cluster Autoscaler | Karpenter |
|---|---|---|
| Works with | Node groups that you define before | Picks a machine type that fits the waiting Pods |
| Clouds | Many | Fewer; best known on AWS |
| You configure | Min and max size per group | `NodePool` rules (types, zones, limits) |

A new node takes some time to start. To be ready for a sudden peak, keep a higher `minReplicas`.

A node can't be emptied if a [PodDisruptionBudget](09-graceful-shutdown-and-pdb.md) forbids it.

## KEDA

**KEDA** scales on events from outside: queue length, Kafka lag, a cron schedule, a Prometheus query. It creates and feeds an HPA for you, and it does the step between **0 and 1** itself.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: worker
spec:
  scaleTargetRef:
    name: worker               # a Deployment
  minReplicaCount: 0
  maxReplicaCount: 20
  triggers:
    - type: redis
      metadata:
        address: redis.shop.svc.cluster.local:6379
        listName: jobs
        listLength: "10"       # aim for 10 waiting jobs per Pod
```

Don't create your own HPA for the same Deployment.

A plain HPA can also go to 0 now: `minReplicas: 0` is beta and on by default since v1.37, but only with `Object` or `External` metrics. With CPU it is impossible, because zero Pods have no CPU to measure.

## Common mistakes

- **`replicas` in the Deployment file together with an HPA.** Each `kubectl apply` sets the number back. Remove the field.
- No CPU request: the HPA shows `<unknown>` and does nothing.
- `maxReplicas: 50` in front of a database that allows 100 connections. The database becomes the bottleneck.
- `minReplicas: 1` for a production API. One Pod is no protection.
- Autoscaling an app that can't run in several copies (sessions in memory, files on local disk).
- No graceful shutdown: every scale-down then cuts user requests. See the next topic.

## Clean up

```bash
kubectl delete namespace adv-scale
```

---

← [CPU and memory management](07-cpu-and-memory.md) | [Section overview](README.md) · [Quick view](notes.md) | [Graceful shutdown and PodDisruptionBudgets (my addition)](09-graceful-shutdown-and-pdb.md) →

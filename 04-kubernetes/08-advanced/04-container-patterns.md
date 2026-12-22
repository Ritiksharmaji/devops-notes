# Container patterns

> Part of **Advanced Kubernetes** (GeeksforGeeks Kubernetes tutorial, section 8). Notes are in my own words.

## Why put more than one container in a Pod

Containers of one Pod run on the same node, share the network (`localhost`) and can share volumes. So a **helper** can support the app without changing the app's code or image. The common ways to do this have names:

| Pattern | The helper... | Example |
|---|---|---|
| **Init container** | Runs **before** the app and must finish | Wait for the database, run a migration, download a file |
| **Sidecar** | Runs **next to** the app and adds something | Ship logs, refresh certificates, service-mesh proxy |
| **Ambassador** | Is the app's door **out**: the app calls `localhost`, the helper calls the real service | Database proxy, sharding, TLS to a remote API |
| **Adapter** | Translates the app's output **to a standard form** | Turn a private status format into Prometheus metrics |

Ambassador and adapter are special kinds of sidecar. Technically all three are written the same way.

Rule: put two things in one Pod only if they must live, move and scale **together**. An API and its database do not.

```bash
kubectl create namespace adv-patterns
```

## Init containers

They run one after another, in the order of the list. Each must exit with 0 before the next starts. The app containers start only after all of them.

```yaml
# file: init.yaml
apiVersion: v1
kind: Service
metadata:
  name: init-web
spec:
  selector: {app: init-web}
  ports:
    - {port: 80}
---
apiVersion: v1
kind: Pod
metadata:
  name: init-web
  labels: {app: init-web}
spec:
  initContainers:
    - name: wait-for-dns
      image: busybox:1.37
      command: ["sh", "-c", "until nslookup init-web.adv-patterns.svc.cluster.local; do echo waiting; sleep 1; done"]
    - name: make-page
      image: busybox:1.37
      command: ["sh", "-c", "echo built by $(hostname) > /work/index.html"]
      volumeMounts:
        - {name: page, mountPath: /work}
  containers:
    - name: web
      image: nginx:1.29-alpine
      volumeMounts:
        - {name: page, mountPath: /usr/share/nginx/html, readOnly: true}
  volumes:
    - name: page
      emptyDir: {}
```

```bash
kubectl apply -n adv-patterns -f init.yaml
kubectl wait -n adv-patterns --for=condition=Ready pod/init-web --timeout=80s
kubectl exec -n adv-patterns init-web -- cat /usr/share/nginx/html/index.html
```

In a real project the first one waits for the **database** Service, not for its own.

While they run, the Pod status shows `Init:0/2`, `Init:1/2`. If one fails, the kubelet tries it again (`Init:CrashLoopBackOff`). See why with `kubectl logs init-web -c make-page`.

- They can use another image, with tools you don't want in the app image.
- Make them safe to run twice: when the Pod restarts, all of them run again.
- With 5 replicas, a migration in an init container runs 5 times, maybe at the same moment. A **Job** before the rollout is safer.

## Sidecars, the native way

In the past a sidecar was just a second entry in `containers`. This had real problems: no start order, and in a Job the sidecar never ended, so the Job never completed.

A **native sidecar** solves both. It is an entry in **`initContainers` with `restartPolicy: Always`**. On by default since v1.29 and stable since v1.33.

| | Init container | Native sidecar | Second app container |
|---|---|---|---|
| Written in | `initContainers` | `initContainers` + `restartPolicy: Always` | `containers` |
| Starts | Before the app | Before the app | Together with the app |
| Runs | Until done | For the whole Pod life | For the whole Pod life |
| Stops | – | **After** the app containers, in reverse order | In no fixed order |
| Blocks a Job from finishing | No | No | **Yes** |
| Probes | No | Yes | Yes |

The next container starts when the sidecar has **started**. With a `startupProbe` on the sidecar, it waits until that probe passes.

### Example: a logging sidecar

Kubernetes collects only what a container writes to **stdout and stderr**. This old app writes to a file, so `kubectl logs` shows nothing. The sidecar reads the file and prints it.

```text
+------------------------- Pod --------------------------+
|  app --writes--> emptyDir /var/log/app <--reads-- logs |---> stdout -> kubectl logs, log agent
+--------------------------------------------------------+
```

```yaml
# file: logging.yaml
apiVersion: v1
kind: Pod
metadata:
  name: legacy
spec:
  terminationGracePeriodSeconds: 5
  initContainers:
    - name: logs
      image: busybox:1.37
      restartPolicy: Always            # this makes it a sidecar
      command: ["tail", "-n", "+1", "-F", "/var/log/app/app.log"]
      volumeMounts:
        - {name: logs, mountPath: /var/log/app, readOnly: true}
      resources:
        requests: {cpu: 10m, memory: 16Mi}
        limits: {memory: 32Mi}
  containers:
    - name: app
      image: busybox:1.37
      command:
        - sh
        - -c
        - |
          n=0
          while true; do
            n=$((n+1))
            echo "order $n saved" >> /var/log/app/app.log
            sleep 1
          done
      volumeMounts:
        - {name: logs, mountPath: /var/log/app}
      resources:
        requests: {cpu: 10m, memory: 16Mi}
        limits: {memory: 32Mi}
  volumes:
    - name: logs
      emptyDir: {sizeLimit: 100Mi}
```

```bash
kubectl apply -n adv-patterns -f logging.yaml
kubectl wait -n adv-patterns --for=condition=Ready pod/legacy --timeout=60s
echo "app:  [$(kubectl logs -n adv-patterns legacy -c app)]"
until kubectl logs -n adv-patterns legacy -c logs | grep "order 3"; do sleep 1; done
```

`READY` shows `2/2`, because sidecars count. `tail -F` (capital F) keeps trying when the file does not exist yet or is rotated. In production the sidecar is often Fluent Bit or Vector, which send the lines to a log store.

**Best fix first:** if you can change the app, log to stdout and drop the sidecar.

### A Job with a sidecar finishes

```yaml
# file: job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: export
spec:
  template:
    spec:
      restartPolicy: Never
      terminationGracePeriodSeconds: 5
      initContainers:
        - name: logs
          image: busybox:1.37
          restartPolicy: Always
          command: ["tail", "-n", "+1", "-F", "/work/export.log"]
          volumeMounts:
            - {name: work, mountPath: /work}
      containers:
        - name: export
          image: busybox:1.37
          command: ["sh", "-c", "echo exported 42 rows >> /work/export.log; sleep 3"]
          volumeMounts:
            - {name: work, mountPath: /work}
      volumes:
        - name: work
          emptyDir: {}
```

```bash
kubectl apply -n adv-patterns -f job.yaml
kubectl wait -n adv-patterns --for=condition=Complete job/export --timeout=80s
```

## Log sidecar or a DaemonSet agent?

A **DaemonSet** runs one Pod **per node**. It is the usual way to collect logs and node metrics: container output already lies in files under `/var/log/pods` on the node, so one agent can read the logs of all Pods.

```yaml
# file: node-agent.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels: {app: node-agent}
  template:
    metadata:
      labels: {app: node-agent}
    spec:
      terminationGracePeriodSeconds: 5
      containers:
        - name: agent
          image: busybox:1.37
          command: ["sh", "-c", "while true; do echo \"$(ls /var/log/pods | wc -l) Pods have logs on this node\"; sleep 10; done"]
          volumeMounts:
            - {name: pod-logs, mountPath: /var/log/pods, readOnly: true}
          resources:
            requests: {cpu: 10m, memory: 16Mi}
            limits: {memory: 32Mi}
      volumes:
        - name: pod-logs
          hostPath: {path: /var/log/pods}
```

```bash
kubectl apply -n adv-patterns -f node-agent.yaml
kubectl rollout status -n adv-patterns daemonset/node-agent --timeout=60s
kubectl logs -n adv-patterns daemonset/node-agent
```

| | DaemonSet agent | Logging sidecar |
|---|---|---|
| Copies | One per node | One per Pod |
| Cost | Low | Grows with every replica |
| Reads | stdout and stderr of all Pods | Files inside one Pod |
| Choose it | By default | When the app can only write files, or needs its own log pipeline |

They also work together: the sidecar prints to stdout, and the node agent collects it.

## Ambassador

The app thinks Redis is on `localhost`. The ambassador knows where the real one is. In staging or production only the proxy config changes, not the app.

```yaml
# file: ambassador.yaml
apiVersion: v1
kind: Pod
metadata:
  name: redis
  labels: {app: redis}
spec:
  containers:
    - name: redis
      image: redis:8-alpine
---
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  selector: {app: redis}
  ports:
    - {port: 6379}
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: ambassador
data:
  nginx.conf: |
    events {}
    stream {
      server {
        listen 127.0.0.1:6379;
        proxy_pass redis:6379;
      }
    }
---
apiVersion: v1
kind: Pod
metadata:
  name: shop
spec:
  terminationGracePeriodSeconds: 5
  initContainers:
    - name: ambassador
      image: nginx:1.29-alpine
      restartPolicy: Always
      command: ["nginx", "-c", "/etc/ambassador/nginx.conf", "-g", "daemon off;"]
      startupProbe:                     # the app starts only when the proxy listens
        exec: {command: ["nc", "-z", "127.0.0.1", "6379"]}
        periodSeconds: 1
        failureThreshold: 30
      volumeMounts:
        - {name: conf, mountPath: /etc/ambassador}
  containers:
    - name: app
      image: redis:8-alpine             # only for its redis-cli
      command: ["sleep", "3600"]
  volumes:
    - name: conf
      configMap: {name: ambassador}
```

```bash
kubectl apply -n adv-patterns -f ambassador.yaml
kubectl wait -n adv-patterns --for=condition=Ready pod/redis pod/shop --timeout=80s
kubectl exec -n adv-patterns shop -c app -- redis-cli -h 127.0.0.1 ping
```

The answer is `PONG`, through the proxy. The probe uses `exec` on purpose: the proxy listens only on `127.0.0.1`, and the kubelet's HTTP and TCP probes go to the **Pod IP**, so they would fail. Real examples are the Cloud SQL Auth Proxy and PgBouncer as a sidecar.

## Adapter

The app writes `orders=12;errors=1`. Prometheus wants one `name value` pair per line. The adapter translates.

```yaml
# file: adapter.yaml
apiVersion: v1
kind: Pod
metadata:
  name: billing
spec:
  terminationGracePeriodSeconds: 5
  initContainers:
    - name: adapter
      image: busybox:1.37
      restartPolicy: Always
      command:
        - sh
        - -c
        - |
          mkdir -p /www
          httpd -p 9100 -h /www
          while true; do
            if [ -f /data/status.txt ]; then
              tr ';' '\n' < /data/status.txt | sed 's/^/billing_/; s/=/ /' > /www/metrics.tmp
              mv /www/metrics.tmp /www/metrics
            fi
            sleep 2
          done
      readinessProbe:
        httpGet: {path: /metrics, port: 9100}
        periodSeconds: 2
      volumeMounts:
        - {name: data, mountPath: /data, readOnly: true}
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "while true; do echo 'orders=12;errors=1' > /data/status.txt; sleep 5; done"]
      volumeMounts:
        - {name: data, mountPath: /data}
  volumes:
    - name: data
      emptyDir: {}
```

```bash
kubectl apply -n adv-patterns -f adapter.yaml
kubectl wait -n adv-patterns --for=condition=Ready pod/billing --timeout=60s
kubectl exec -n adv-patterns billing -c app -- wget -qO- http://127.0.0.1:9100/metrics
```

It prints `billing_orders 12` and `billing_errors 1`. In practice you use a ready-made **exporter** (for Redis, PostgreSQL, nginx) instead of writing one.

## Common mistakes

- Putting a long-running helper in `initContainers` **without** `restartPolicy: Always`. The Pod hangs in `Init:0/1` for ever.
- Forgetting the cost: 50 replicas with a sidecar means 50 sidecars. Give each requests and limits.
- An `emptyDir` for logs without rotation or `sizeLimit`. It fills the node's disk.
- Two containers on the same port. They share one network, so the second fails.
- Using `kubectl logs POD` and seeing the wrong container. Add `-c NAME` or `--all-containers`.

## Clean up

```bash
kubectl delete namespace adv-patterns
```

---

← [Static Pods](03-static-pods.md) | [Section overview](README.md) · [Quick view](notes.md) | [Probes](05-probes.md) →

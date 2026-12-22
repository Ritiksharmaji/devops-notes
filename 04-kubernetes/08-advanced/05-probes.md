# Probes: startup, liveness, readiness

> Part of **Advanced Kubernetes** (GeeksforGeeks Kubernetes tutorial, section 8). Notes are in my own words.

## The problem

Without probes Kubernetes knows only one thing: is the process running? But a process can run and still be useless: it is loading, it is stuck, or it lost its database. A **probe** is a check that the **kubelet** repeats on a container.

| Probe | The question | If it fails |
|---|---|---|
| **Startup** | Has the app finished starting? | Container is **restarted** |
| **Liveness** | Is it stuck for good? | Container is **restarted** |
| **Readiness** | Can it take traffic right now? | Pod is taken **out of the Service**. No restart |

```text
container starts
   |-- startup probe runs alone -----> passes
                                         |-- liveness probe:  every N seconds, for ever
                                         |-- readiness probe: every N seconds, for ever
```

While the startup probe has not passed, the other two do not run. A probe you don't define counts as "success". Liveness does **not** wait for readiness.

## The four check types

| Type | Healthy when | Use for |
|---|---|---|
| `httpGet` | Status 200–399 | Web apps, the normal choice |
| `tcpSocket` | The port opens | Databases, brokers |
| `exec` | The command exits with 0 | No network check possible. It starts a process each time, so it costs CPU |
| `grpc` | gRPC health service says `SERVING` | gRPC apps (stable since v1.27) |

HTTP and TCP probes go from the kubelet to the **Pod IP**. So the app must listen on `0.0.0.0`, not on `127.0.0.1`.

## The settings

| Field | Default | Meaning |
|---|---|---|
| `initialDelaySeconds` | 0 | Wait before the first check |
| `periodSeconds` | 10 | Time between checks |
| `timeoutSeconds` | **1** | No answer in this time is a failure |
| `failureThreshold` | 3 | Failures in a row before action |
| `successThreshold` | 1 | Successes in a row to be healthy again. Must be 1 for liveness and startup |

Two sums to know:

- **Longest allowed start** = `failureThreshold × periodSeconds` of the startup probe. 30 × 2 = 60 seconds.
- **Time until a stuck app is restarted** ≈ the same sum for liveness. 3 × 10 = 30 seconds.

## Example

A small Node app with one endpoint per question, plus two endpoints that break it on purpose.

```yaml
# file: app.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: probe-code
data:
  server.js: |
    const http = require('http');
    let started = false, ready = true, stuck = false;
    setTimeout(() => { started = true; console.log('warm-up done'); }, 8000);

    http.createServer((req, res) => {
      const reply = (ok, text) => { res.writeHead(ok ? 200 : 503); res.end(text + '\n'); };
      if (req.url === '/healthz') return reply(started && !stuck, 'live');   // only: is this process OK?
      if (req.url === '/readyz')  return reply(started && ready, 'ready');   // may I get traffic?
      if (req.url === '/toggle-ready') { ready = !ready; return reply(true, 'ready=' + ready); }
      if (req.url === '/get-stuck')    { stuck = true;   return reply(true, 'stuck'); }
      reply(true, 'hello from ' + process.env.HOSTNAME);
    }).listen(3000, '0.0.0.0');

    process.on('SIGTERM', () => process.exit(0));
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: probe-app
spec:
  replicas: 2
  selector:
    matchLabels: {app: probe-app}
  template:
    metadata:
      labels: {app: probe-app}
    spec:
      containers:
        - name: app
          image: node:22-alpine
          command: ["node", "/app/server.js"]
          ports:
            - {name: http, containerPort: 3000}
          startupProbe:                 # up to 30 x 2 = 60 s to start
            httpGet: {path: /healthz, port: http}
            periodSeconds: 2
            failureThreshold: 30
          livenessProbe:                # restart after about 15 s of being stuck
            httpGet: {path: /healthz, port: http}
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
          readinessProbe:               # out of the Service after about 4 s
            httpGet: {path: /readyz, port: http}
            periodSeconds: 2
            timeoutSeconds: 2
            failureThreshold: 2
          volumeMounts:
            - {name: code, mountPath: /app}
          resources:
            requests: {cpu: 50m, memory: 64Mi}
            limits: {memory: 128Mi}
      volumes:
        - name: code
          configMap: {name: probe-code}
---
apiVersion: v1
kind: Service
metadata:
  name: probe-app
spec:
  selector: {app: probe-app}
  ports:
    - {port: 80, targetPort: http}
```

```bash
kubectl create namespace adv-probes
kubectl apply -n adv-probes -f app.yaml
kubectl rollout status -n adv-probes deployment/probe-app --timeout=85s
kubectl get pods -n adv-probes
```

For the first 8 seconds the Pods show `0/1 Running`: alive, but not ready. The failed startup checks in `kubectl describe pod` are normal here.

### Readiness fails: no traffic, no restart

```bash
POD=$(kubectl get pod -n adv-probes -l app=probe-app -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n adv-probes $POD -- wget -qO- http://127.0.0.1:3000/toggle-ready
kubectl wait -n adv-probes --for=condition=Ready=false pod/$POD --timeout=30s
kubectl get pods -n adv-probes
kubectl get endpointslices -n adv-probes -l kubernetes.io/service-name=probe-app \
  -o jsonpath='{range .items[*].endpoints[*]}{.targetRef.name}{" ready="}{.conditions.ready}{"\n"}{end}'
```

One Pod is `0/1`, its `RESTARTS` is still 0, and its endpoint says `ready=false`. The Service sends everything to the other Pod. Turn it back on:

```bash
for p in $(kubectl get pods -n adv-probes -l app=probe-app -o name); do
  READY=$(kubectl get $p -n adv-probes -o jsonpath='{.status.containerStatuses[0].ready}')
  if [ "$READY" = false ]; then
    kubectl exec -n adv-probes $p -- wget -qO- http://127.0.0.1:3000/toggle-ready
  fi
done
kubectl wait -n adv-probes --for=condition=Ready pod -l app=probe-app --timeout=30s
```

### Liveness fails: restart

```bash
POD=$(kubectl get pod -n adv-probes -l app=probe-app -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n adv-probes $POD -- wget -qO- http://127.0.0.1:3000/get-stuck
kubectl wait -n adv-probes --for=jsonpath='{.status.containerStatuses[0].restartCount}'=1 pod/$POD --timeout=80s
kubectl get events -n adv-probes --field-selector reason=Unhealthy
kubectl logs -n adv-probes $POD --previous
```

The container restarted **inside the same Pod**: same name, same IP, `RESTARTS` is 1. `--previous` shows the log of the container that was killed.

## Good and bad settings

| Bad | Why it hurts | Better |
|---|---|---|
| Liveness checks the **database** | The database is down for a minute, so **all** Pods restart, and the outage gets longer | Liveness checks only the process itself |
| Liveness and readiness are the same, with the same numbers | A short overload restarts Pods. The rest get more load and fail too | Same cheap endpoint is fine, but give liveness a higher `failureThreshold` |
| `timeoutSeconds: 1` (default) on a busy app or JVM | One slow garbage collection counts as failure | 2–5 seconds |
| `initialDelaySeconds: 120` for a slow start | Always waits 2 minutes, even if the app starts in 20 s | A startup probe |
| Liveness with no startup probe on a slow app | Killed while starting, then `CrashLoopBackOff` | A startup probe |
| No readiness probe | Users get errors during each rollout | Always add one to anything behind a Service |
| `exec` with `curl` every second | Many processes, and `curl` may not be in the image | `httpGet` |
| A heavy check (big query) | The probe itself makes load | Answer in milliseconds |

**Should readiness check the database?** Only if the Pod can do nothing useful without it. But if all Pods share that database, all become unready together and users see "no backend" instead of a helpful error page. Many teams keep shared services out of readiness and handle the errors in code.

**Do you need liveness at all?** If the app crashes by itself on a fatal error, Kubernetes restarts it anyway. Add liveness for apps that can hang. No liveness probe is better than a wrong one.

Spring Boot gives you both endpoints with Actuator: `/actuator/health/liveness` and `/actuator/health/readiness`.

## Common mistakes

- Wrong port or path, so the Pod never gets Ready. `kubectl describe pod` shows `Readiness probe failed: HTTP probe failed with statuscode: 404`.
- A login filter in front of `/healthz`. The probe gets 401, which is a failure.
- Thinking that a failed readiness probe restarts the Pod. It never does.
- Expecting Docker's `HEALTHCHECK` to work. Kubernetes ignores it.

## Clean up

```bash
kubectl delete namespace adv-probes
```

---

← [Container patterns](04-container-patterns.md) | [Section overview](README.md) · [Quick view](notes.md) | [StatefulSets](06-statefulsets.md) →

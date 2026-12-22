# Multiple containers in a Pod

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## When do you put two containers together?

One container per Pod is the normal case. Add another only if it is a **helper** that must sit next to the app: same node, same network, same files.

Ask one question: **"Would I ever scale these separately?"** If yes, use separate Pods.

| Good in one Pod | Bad in one Pod |
|---|---|
| App + log shipper | API + database |
| App + TLS or service mesh proxy | Frontend + backend |
| App + a job that prepares config first | Two services that only "belong to the same project" |

## Three kinds of containers

| Kind | Where in the spec | When it runs | Use it for |
|---|---|---|---|
| **App container** | `containers` | The whole life of the Pod | The app |
| **Init container** | `initContainers` | **Before** the app, one after another, each must finish | Wait for a database, prepare files, run a check |
| **Sidecar** | `initContainers` **with `restartPolicy: Always`** | Starts before the app, keeps running next to it, stops after it | Logs, proxy, config reload |

(Ephemeral containers, for debugging, are in [Running a command](04-run-a-command.md).)

### Sidecars are now built in

For years, a "sidecar" was just a second entry in `containers`. That had problems: the app could start before its proxy was ready, the proxy could stop first, and a Job never finished because the helper kept running. **Native sidecars** solve this. They are on by default since v1.29 and **stable since v1.33**. The odd-looking part is that they live under `initContainers`.

```text
time --->
init:     [prepare]
sidecar:            [log-reader ........................................]
app:                    [nginx ..............................]
                                                              ^ app stops first, sidecar after it
```

## What do they share?

| Shared | Not shared (unless you ask) |
|---|---|
| IP address and ports → talk on `localhost` | Files. Use a **volume** |
| Volumes you mount in both | Processes. Use `shareProcessNamespace: true` |
| Node, start and end of the Pod | Image, environment variables, CPU and memory limits |

So two containers in a Pod **can't use the same port**.

## Example with all three

- `build-page` (init) writes the web page into a volume.
- `log-reader` (sidecar) prints nginx's access log.
- `nginx` (app) serves the page.

```bash
kubectl create namespace obj-multi
kubectl wait --for=create serviceaccount/default -n obj-multi --timeout=30s
```

```yaml
# file: shop.yaml
apiVersion: v1
kind: Pod
metadata:
  name: shop
spec:
  volumes:
    - name: html
      emptyDir: {}            # empty folder that lives as long as the Pod
    - name: logs
      emptyDir: {}
  initContainers:
    - name: build-page        # normal init container: runs and ends
      image: busybox:1.37
      command: ["sh", "-c", "echo '<h1>Built by init</h1>' > /work/index.html"]
      volumeMounts:
        - {name: html, mountPath: /work}
    - name: log-reader        # sidecar: starts, then keeps running
      image: busybox:1.37
      restartPolicy: Always   # <- this line makes it a sidecar
      command: ["sh", "-c", "touch /logs/access.log; exec tail -F /logs/access.log"]
      volumeMounts:
        - {name: logs, mountPath: /logs}
      resources:
        requests: {cpu: 10m, memory: 16Mi}
  containers:
    - name: nginx
      image: nginx:1.29-alpine
      volumeMounts:
        - {name: html, mountPath: /usr/share/nginx/html, readOnly: true}
        - {name: logs, mountPath: /var/log/nginx}
      resources:
        requests: {cpu: 50m, memory: 32Mi}
```

```bash
kubectl apply -f shop.yaml -n obj-multi
kubectl wait --for=condition=Ready pod/shop -n obj-multi --timeout=80s
kubectl get pod shop -n obj-multi
```

Output looks like this (example). The sidecar is counted in `READY`, the finished init container is not:

```text
NAME   READY   STATUS    RESTARTS   AGE
shop   2/2     Running   0          9s
```

Test the shared network and the shared folder:

```bash
kubectl exec shop -n obj-multi -c log-reader -- wget -qO- http://localhost    # sidecar -> nginx
until kubectl logs shop -n obj-multi -c log-reader | grep "GET /"; do sleep 1; done
```

The sidecar called nginx on `localhost`, nginx wrote the log line into the volume, and the sidecar printed it.

Useful commands for Pods with many containers:

```bash
kubectl logs shop -n obj-multi --all-containers --prefix --tail=3
kubectl get pod shop -n obj-multi -o jsonpath='{.spec.initContainers[*].name} | {.spec.containers[*].name}{"\n"}'
```

## Init containers: waiting for something

A common use is "don't start the app before the database answers":

```yaml
# file: api.yaml
apiVersion: v1
kind: Pod
metadata:
  name: api
spec:
  initContainers:
    - name: wait-for-db
      image: busybox:1.37
      command: ["sh", "-c", "until nc -z -w 2 db 5432; do echo waiting for db; sleep 2; done"]
  containers:
    - name: api
      image: nginx:1.29-alpine
```

```bash
kubectl apply -f api.yaml -n obj-multi
kubectl wait --for=jsonpath='{.status.initContainerStatuses[0].state.running.startedAt}' pod/api -n obj-multi --timeout=80s
kubectl get pod api -n obj-multi          # STATUS is Init:0/1
```

There is no `db` yet, so the Pod waits. Create it and the app starts:

```yaml
# file: db.yaml
apiVersion: v1
kind: Pod
metadata:
  name: db
  labels: {app: db}
spec:
  containers:
    - name: redis
      image: redis:8-alpine
      args: ["--port", "5432"]      # a stand-in that only opens the port
---
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  selector: {app: db}
  ports:
    - port: 5432
```

```bash
kubectl apply -f db.yaml -n obj-multi
kubectl wait --for=condition=Ready pod/api -n obj-multi --timeout=80s
```

Rules for init containers:

- They run **in the order written**. The next one starts only after the previous one succeeded.
- If one fails, it is retried, unless the Pod has `restartPolicy: Never`. Then the whole Pod fails.
- They may use another image, so tools like `git` don't have to be in your app image.
- If the Pod is rebuilt, they run again. Make them safe to repeat.
- Normal init containers can't have probes. Sidecars can.

| STATUS | Meaning |
|---|---|
| `Init:1/3` | 1 of 3 init containers is done |
| `Init:Error` | One failed |
| `Init:CrashLoopBackOff` | One fails again and again. Read it with `kubectl logs POD -c INIT_NAME` |
| `PodInitializing` | Init is done, the app is about to start |

An init container checks only **once, at the start**. The database can still go away later, so the app also needs to reconnect by itself.

## Resources add up

The scheduler looks at the Pod as a whole:

- App containers and sidecars run together, so their requests are **added**.
- Normal init containers run alone, before the app, so only the **biggest** one counts, together with the sidecars that already run.
- The Pod's request is the larger of the two results.

A 100 MiB sidecar on 200 Pods costs about 20 GiB. For a job that each **node** needs once, a [DaemonSet](13-daemonsets.md) is cheaper.

## Pattern names you will hear

| Pattern | What the helper does | Example |
|---|---|---|
| **Sidecar** | Adds a feature | Ships logs |
| **Ambassador** | Handles outgoing connections | App talks to `localhost:5432`, the proxy finds the real database |
| **Adapter** | Changes the output format | Turns app stats into Prometheus metrics |

More in [Advanced Kubernetes](../08-advanced/README.md).

## Common mistakes

- Two containers on port 80 in one Pod: the second one fails with "address already in use".
- Expecting to see the other container's files without a shared volume.
- An endless helper in `containers` of a **Job**. Make it a native sidecar, or the Job never ends.
- Running database migrations in an init container of a Deployment with 5 replicas: 5 migrations may start at once. Use a [Job](12-jobs-and-cronjobs.md).
- Forgetting `-c` and reading the logs of the wrong container.

## Clean up

```bash
kubectl delete namespace obj-multi
```

---

← [Running a command in a Pod's containers](04-run-a-command.md) | [Section overview](README.md) · [Quick view](notes.md) | [Namespaces](06-namespaces.md) →

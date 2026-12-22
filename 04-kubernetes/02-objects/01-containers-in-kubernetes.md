# Containers in Kubernetes

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## What it is and why it exists

A **container** is a running copy of an image: your app, its libraries, and its own view of files, processes and network. It is the same thing you built with Docker.

Kubernetes does not change the container. It adds what one machine with Docker can't give you: many machines, automatic restarts, replacements, scaling and stable names. The basics of that are in [Basics of Kubernetes](../01-basics/README.md).

One rule is new: **you never create a container directly**. You create a **Pod**, and the Pod contains one or more containers.

```text
Deployment  ->  ReplicaSet  ->  Pod  ->  container(s)  ->  your process
 (you write)     (created)    (created)    (started by the runtime on a node)
```

## Who really starts the container?

| Piece | Where | Job |
|---|---|---|
| **kubelet** | Every node | Reads the Pods given to its node and asks for the containers |
| **CRI** (Container Runtime Interface) | Between the two | The standard language kubelet uses to talk to a runtime |
| **Container runtime** | Every node | Pulls images, starts and stops containers. Usually **containerd** or **CRI-O** |

### What about Docker?

Old tutorials show Docker on every node. Kubernetes talked to it through a piece called **dockershim**, which was **removed in v1.24**. What this means for you:

- Images built with `docker build` still work. They follow the common OCI format.
- `docker ps` on a node usually shows nothing, because containerd runs the containers. On the node, use `crictl ps`.
- Mounting `/var/run/docker.sock` into a Pod to build images does not work on such nodes.

See the runtime of your nodes in the last column:

```bash
kubectl get nodes -o wide
```

## A first container

Every topic in these notes uses its own namespace, so cleaning up is easy. The `wait` line is for scripts: a new namespace needs a moment to get its default ServiceAccount, and a Pod can't be created before that.

```bash
kubectl create namespace obj-containers
kubectl wait --for=create serviceaccount/default -n obj-containers --timeout=30s
```

```yaml
# file: web.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
spec:
  containers:
    - name: nginx                  # container name, unique inside the Pod
      image: nginx:1.29-alpine     # what to run
      ports:
        - containerPort: 80        # information only, opens nothing
      env:
        - name: APP_ENV
          value: "dev"             # env values must be strings
      resources:
        requests:                  # reserved for scheduling
          cpu: 50m
          memory: 32Mi
        limits:                    # the maximum
          cpu: 200m
          memory: 128Mi
```

```bash
kubectl apply -f web.yaml -n obj-containers
kubectl wait --for=condition=Ready pod/web -n obj-containers --timeout=80s
kubectl exec web -n obj-containers -- sh -c 'hostname; echo "$APP_ENV"'
```

The hostname is the **Pod name** (`web`), and `APP_ENV` is there.

## Docker flags and their Kubernetes fields

| `docker run` | Pod spec |
|---|---|
| `--name` | `containers[].name` (plus the Pod's own name) |
| `-e KEY=value` | `containers[].env` |
| `-p 8080:80` | Not here. A **Service** does this; for a quick test use `kubectl port-forward` |
| `-v data:/data` | `volumes` + `containers[].volumeMounts` |
| `--memory`, `--cpus` | `resources.limits` |
| `--restart always` | `restartPolicy: Always` (the default) |
| `--entrypoint` / command | `command` / `args` |
| `--user` | `securityContext.runAsUser` |

`containerPort` is like `EXPOSE`: a note for people and tools. The app is reachable inside the cluster even without it.

## Requests and limits in one minute

| | Request | Limit |
|---|---|---|
| Used by | The **scheduler**, to pick a node | The **kernel**, while the app runs |
| Too much CPU | – | The container is slowed down (**throttled**) |
| Too much memory | – | The process is killed (**OOMKilled**) |

`100m` means 0.1 of a CPU core. `128Mi` is 128 mebibytes. Write a capital `M` for memory: `128m` memory means 0.128 **bytes**.

See an OOM kill. `dd` asks for a 64 MiB buffer, but may use only 32 MiB:

```yaml
# file: oom.yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom
spec:
  restartPolicy: Never
  containers:
    - name: hungry
      image: busybox:1.37
      command: ["dd", "if=/dev/zero", "of=/dev/null", "bs=64M", "count=1"]
      resources:
        requests: {cpu: 10m, memory: 32Mi}
        limits: {memory: 32Mi}
```

```bash
kubectl apply -f oom.yaml -n obj-containers
kubectl wait --for=jsonpath='{.status.phase}'=Failed pod/oom -n obj-containers --timeout=80s
kubectl get pod oom -n obj-containers -o jsonpath='{.status.containerStatuses[0].state.terminated}{"\n"}'
```

Look for the reason `OOMKilled` and exit code `137` (128 + signal 9). Quotas and tuning are in [Advanced Kubernetes](../08-advanced/README.md).

## Lifecycle hooks

A container can run something at two moments of its life.

| Hook | When | Typical use |
|---|---|---|
| **postStart** | Right after the container is created, **at the same time** as the main process | Small setup. Prefer an init container if order matters |
| **preStop** | Before the stop signal is sent | Finish requests, leave a cluster, wait for load balancers |

The handler can be `exec` (a command), `httpGet` (a request) or `sleep` (a pause).

```yaml
# file: hooks.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hooks
spec:
  terminationGracePeriodSeconds: 20
  containers:
    - name: nginx
      image: nginx:1.29-alpine
      lifecycle:
        postStart:
          exec:
            command: ["sh", "-c", "date > /tmp/started-at"]
        preStop:
          sleep:
            seconds: 5        # let load balancers stop sending traffic first
```

```bash
kubectl apply -f hooks.yaml -n obj-containers
kubectl wait --for=condition=Ready pod/hooks -n obj-containers --timeout=80s
kubectl exec hooks -n obj-containers -- cat /tmp/started-at
```

- If a hook fails, the container is killed.
- The `preStop` time counts **inside** the grace period (30 s by default), so a long hook leaves less time for the app itself.
- Hooks may run more than once in rare cases. Make them safe to repeat.

## Containers are disposable

Files written inside a container are lost when that container is replaced, even inside the same Pod. So:

- Don't fix things by hand inside a container. Build a new image and roll it out.
- Keep data in volumes: see [Storage and security](../05-storage-and-security/README.md).
- Write logs to **stdout/stderr**, so `kubectl logs` can read them.

## Common mistakes

- **Looking for the container with `docker ps`** on a node that runs containerd.
- **Expecting `containerPort` to publish a port.** You need a Service, an Ingress or a Gateway.
- **No requests at all.** The scheduler then has no idea how big the app is and may overfill a node.
- **Numbers in `env`.** `value: 3000` is refused; write `value: "3000"`.
- **An app that listens on `127.0.0.1` only.** Other Pods can't reach it. Listen on `0.0.0.0`.

## Clean up

```bash
kubectl delete namespace obj-containers
```

---

[Section overview](README.md) · [Quick view](notes.md) | [Images](02-images.md) →

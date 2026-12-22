# Running a command in a Pod's containers

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## Two different needs

| You want to | Use |
|---|---|
| Decide **what the container runs** when it starts | `command` and `args` in the Pod spec |
| Run something **extra** in a container that already runs | `kubectl exec` |
| Get tools into a container that has no shell | `kubectl debug` |
| Run a short command in a new, temporary Pod | `kubectl run --rm` |

```bash
kubectl create namespace obj-exec
kubectl wait --for=create serviceaccount/default -n obj-exec --timeout=30s
```

## 1. The start command: command and args

| Dockerfile | Pod field | Meaning |
|---|---|---|
| `ENTRYPOINT` | `command` | The program |
| `CMD` | `args` | Its arguments |

The names are confusing: Kubernetes `command` is **not** Docker's `CMD`.

| You set | What runs |
|---|---|
| Nothing | Image `ENTRYPOINT` + image `CMD` |
| Only `args` | Image `ENTRYPOINT` + your `args` |
| Only `command` | Your `command` alone; the image `CMD` is ignored |
| Both | Your `command` + your `args` |

```yaml
# file: greet.yaml
apiVersion: v1
kind: Pod
metadata:
  name: greet
spec:
  restartPolicy: Never
  containers:
    - name: main
      image: busybox:1.37
      env:
        - name: WHO
          value: "Kubernetes"
      command: ["echo"]
      args: ["Hello", "$(WHO)"]     # Kubernetes fills in $(WHO)
```

```bash
kubectl apply -f greet.yaml -n obj-exec
kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/greet -n obj-exec --timeout=80s
kubectl logs greet -n obj-exec
```

Output looks like this (example):

```text
Hello Kubernetes
```

**No shell is involved.** So `$WHO`, `|`, `&&` and `>` mean nothing by themselves. For those, start a shell yourself:

```yaml
# file: shell.yaml
apiVersion: v1
kind: Pod
metadata:
  name: shell
spec:
  restartPolicy: Never
  containers:
    - name: main
      image: busybox:1.37
      command: ["sh", "-c"]
      args:
        - |
          echo "started on $(hostname)"
          for i in 1 2 3; do echo "step $i"; done
```

```bash
kubectl apply -f shell.yaml -n obj-exec
kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/shell -n obj-exec --timeout=80s
kubectl logs shell -n obj-exec
```

Here `$(hostname)` is not a Kubernetes variable, so Kubernetes leaves it alone, and the shell runs it. If a name could mean both, write `$$(NAME)` to stop Kubernetes from replacing it.

`command` and `args` can't be changed on an existing Pod. Create a new one.

With `kubectl run`, words after `--` become `args`. Add `--command` to make them `command`.

## 2. kubectl exec

A Pod to work with:

```yaml
# file: web.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
spec:
  containers:
    - name: nginx
      image: nginx:1.29-alpine
      resources:
        requests: {cpu: 50m, memory: 32Mi}
    - name: helper
      image: busybox:1.37
      command: ["sh", "-c", "sleep 3600"]
```

```bash
kubectl apply -f web.yaml -n obj-exec
kubectl wait --for=condition=Ready pod/web -n obj-exec --timeout=80s
```

### One command

Everything after `--` goes to the container. The `--` separates kubectl's flags from yours.

```bash
kubectl exec web -n obj-exec -c nginx -- nginx -v
kubectl exec web -n obj-exec -c helper -- wget -qO- http://localhost | grep "<title>"
```

- `-c` picks the container. Without it, kubectl uses the first one (or the one named in the annotation `kubectl.kubernetes.io/default-container`).
- The second line works because containers in a Pod share the network.

### Several commands, pipes and variables

```bash
kubectl exec web -n obj-exec -c nginx -- sh -c 'cd /usr/share/nginx/html && ls | wc -l && echo "$HOSTNAME"'
```

Use **single quotes**. With double quotes, `$HOSTNAME` is filled in by **your laptop's** shell before it is sent.

### An open shell

```bash
# no-run  (interactive)
kubectl exec -it web -n obj-exec -c nginx -- sh      # leave with exit or Ctrl+D
```

`-i` keeps the input open, `-t` gives you a terminal. Alpine and busybox images have `sh`, not `bash`.

### In scripts

`exec` returns the exit code of the command, so you can test it:

```bash
if kubectl exec web -n obj-exec -c nginx -- test -f /etc/nginx/nginx.conf; then echo "config found"; fi
echo "select 1;" | kubectl exec -i web -n obj-exec -c helper -- cat      # -i passes a pipe; no -t here
```

You can also name a controller: `kubectl exec deploy/api -- env` picks one of its Pods.

## 3. Copying files

```bash
echo "<h1>hi</h1>" > page.html
kubectl cp page.html obj-exec/web:/usr/share/nginx/html/page.html -c nginx
kubectl exec web -n obj-exec -c helper -- wget -qO- http://localhost/page.html
```

`kubectl cp` needs `tar` inside the container. The change is lost when the container is replaced, so use this for debugging, not for deploying.

## 4. A temporary Pod

Good for testing DNS or a Service from inside the cluster:

```bash
kubectl run tmp --image=busybox:1.37 --restart=Never --rm --attach --quiet -n obj-exec -- \
  nslookup kubernetes.default.svc.cluster.local
```

`--rm` deletes the Pod after the command ends. For a shell, use `-it … -- sh`.

## 5. When the image has no shell

Small and safe images (**distroless**) have no `sh`, so `exec` fails with "executable file not found". `kubectl debug` adds an **ephemeral container** with your tools to the running Pod:

```bash
kubectl debug web -n obj-exec --image=busybox:1.37 --profile=general \
  --target=nginx --container=dbg -- ps
kubectl wait --for=jsonpath='{.status.ephemeralContainerStatuses[0].state.terminated.reason}'=Completed \
  pod/web -n obj-exec --timeout=80s
kubectl logs web -n obj-exec -c dbg
```

- `--target` shares the process list of that container, so `ps` shows the nginx processes.
- For a shell: `kubectl debug -it web --image=busybox:1.37 --target=nginx -- sh`.
- An ephemeral container can't be removed from the Pod, is never restarted, and has no ports or probes. It goes away with the Pod.

If the Pod crashes at once, debug a **copy** with another command:

```bash
# no-run  (interactive)
kubectl debug web -n obj-exec -it --copy-to=web-debug --container=nginx -- sh
```

`kubectl debug node/<name> -it --image=busybox:1.37` opens a Pod on a node, with the node's disk under `/host`.

## Who may do this?

`exec` is powerful: whoever can run it can read the Secrets of the app. In production, allow it to few people with RBAC, and don't use it to change things. Changes made by hand disappear with the next restart, and nobody knows about them.

## Common mistakes

- Forgetting `--`, so kubectl tries to read your flags.
- `args: ["echo $HOME"]`: without a shell, this is one strange word.
- Setting `command` to `["npm start"]`. Each word is its own item: `["npm", "start"]`.
- Using `-t` in a CI script: "Unable to use a TTY".
- Asking for `bash` in an alpine image.

## Clean up

```bash
kubectl delete namespace obj-exec
```

---

← [Pods](03-pods.md) | [Section overview](README.md) · [Quick view](notes.md) | [Multiple containers in a Pod](05-multiple-containers-in-a-pod.md) →

# Troubleshooting guide (my addition)

> Part of **Docker vs Kubernetes** (GeeksforGeeks Docker tutorial, section 11). Notes are in my own words.

## Five steps for any broken container

```bash
# no-run (templates)
docker ps -a                                        # 1. running? which exit code?
docker logs --tail 50 NAME                          # 2. what did the app say?
docker inspect -f '{{json .State}}' NAME            # 3. exit code, OOMKilled, error
docker run --rm -it --entrypoint sh IMAGE           # 4. same image, look by hand
docker events --since 10m                           # 5. what did the daemon see?
```

Steps 1 to 3 solve most cases.

## Exit codes

| Code | Meaning | First thing to check |
|---|---|---|
| **0** | The process finished normally | Was it meant to keep running? |
| **1** and others | The app's own error | `docker logs` |
| **125** | `docker run` itself failed | Your flags, name, port, image name |
| **126** | Command found, but cannot be executed | File permission (`chmod +x`) |
| **127** | Command not found | Spelling, `PATH`, missing shell |
| **137** | 128 + 9, SIGKILL | Out of memory, or `stop` ran out of time |
| **139** | 128 + 11, segmentation fault | Crash in native code, wrong library |
| **143** | 128 + 15, SIGTERM | A normal stop, app had no handler |

**Rule:** a code above 128 usually means "killed by signal (code − 128)".

### 125: Docker could not run it

```bash
docker run --rm --no-such-flag alpine:3.22 || echo "exit code: $?"
```

```text
unknown flag: --no-such-flag
…
exit code: 125
```

### 126: found, but not executable

```bash
docker run --rm alpine:3.22 /etc/passwd || echo "exit code: $?"
```

```text
docker: Error response from daemon: … exec: "/etc/passwd": permission denied
…
exit code: 126
```

In real life this is often an entrypoint script without the execute bit. Use `COPY --chmod=755 entrypoint.sh /`.

### 127: not found

```bash
docker run --rm alpine:3.22 bash || echo "exit code: $?"
```

```text
docker: Error response from daemon: … exec: "bash": executable file not found in $PATH
…
exit code: 127
```

Alpine has no `bash`. If the file **does** exist and you see `no such file or directory`, check its first line (`#!/bin/bash` in an image without bash) and its line ends: a script saved on Windows with CRLF looks for a program named `sh\r`.

### 137: SIGKILL

Two different reasons give the same code. `OOMKilled` tells them apart.

```bash
# Reason A: more memory than the limit
docker run --name trb-oom -m 32m --memory-swap 32m python:3.13-alpine \
  python -c 'x = bytearray(200 * 1024 * 1024)' || echo "exit code: $?"

# Reason B: ignored SIGTERM until the time was over
docker run -d --name trb-kill alpine:3.22 sleep 300 > /dev/null
docker stop -t 1 trb-kill > /dev/null

docker inspect -f '{{.Name}} exit={{.State.ExitCode}} oomkilled={{.State.OOMKilled}}' trb-oom trb-kill
```

```text
exit code: 137
/trb-oom exit=137 oomkilled=true
/trb-kill exit=137 oomkilled=false
```

- **A, `oomkilled=true`:** raise `-m`, or make the app use less. Java sizes its heap from the container limit; tune it with `-XX:MaxRAMPercentage`. For Node, use `--max-old-space-size`.
- **B, `oomkilled=false`:** handle SIGTERM in the app, or add `--init`. It can also be a manual `docker kill`.

### 143: SIGTERM

```bash
docker run -d --init --name trb-term alpine:3.22 sleep 300 > /dev/null
docker stop trb-term > /dev/null
docker inspect -f '{{.Name}} exit={{.State.ExitCode}}' trb-term
```

```text
/trb-term exit=143
```

This is not a failure. An app that handles SIGTERM and closes cleanly gives **0** instead.

## The container stops at once

| Symptom | Cause | Fix |
|---|---|---|
| `Exited (0)` after a second | The main process ended: a shell without input, or a service started in the background | Run the app in the foreground (`nginx -g 'daemon off;'`, `node server.js`) |
| `Exited (1)`, stack trace in the logs | Missing variable, wrong config, database not ready | Read the logs, pass `-e`, wait with a health check |
| `Restarting (1) …` again and again | Crash plus a restart policy | `docker update --restart no NAME`, then read the logs |
| Status is `Created`, never ran | Start failed: port, mount or command | Read the error, `docker inspect -f '{{.State.Error}}' NAME` |

## Ports and network

```bash
docker run -d --name trb-one -p 8230:80 nginx:1.29-alpine > /dev/null
docker run -d --name trb-two -p 8230:80 nginx:1.29-alpine > /dev/null || echo "exit code: $?"
docker ps -a --filter name=trb-two --format '{{.Names}}: {{.Status}}'
```

```text
docker: Error response from daemon: failed to set up container networking: … Bind for :::8230 failed: port is already allocated
…
exit code: 125
trb-two: Created
```

`trb-two` was created but not started. Choose another host port, or stop the other program (`lsof -i :8230` shows it).

| Symptom | Cause | Fix |
|---|---|---|
| `port is already allocated` | Another container or program has the host port | Other host port, or stop it |
| Browser gets no answer, app runs | App listens on `127.0.0.1` **inside** the container | Listen on `0.0.0.0` |
| Still no answer | `-p` missing, or wrong container port | `docker port NAME`; the right side must be the app's port |
| App cannot reach the database at `localhost` | In a container, `localhost` is the container itself | Same network, use the container or service name |
| `could not resolve host: db` | Default bridge has no DNS for names | Create a network: `docker network create`, or use Compose |
| Container must reach a program on your computer | It is outside the container | `host.docker.internal`; on Linux add `--add-host=host.docker.internal:host-gateway` |

The `localhost` mistake is the most common one. See it, and the fix:

```bash
docker network create trb-net > /dev/null
docker run -d --name trb-web --network trb-net nginx:1.29-alpine > /dev/null

docker run --rm --network trb-net busybox:1.37 wget -qO- http://localhost || echo "localhost: failed"
docker run --rm --network trb-net busybox:1.37 \
  sh -c 'until wget -qO- http://trb-web; do sleep 0.2; done' | grep '<title>'
```

```text
wget: can't connect to remote host (127.0.0.1): Connection refused
localhost: failed
<title>Welcome to nginx!</title>
```

## Images and builds

| Symptom | Cause | Fix |
|---|---|---|
| `failed to resolve reference … not found` | Wrong name or tag | Check the tag on the registry page |
| `pull access denied` / `unauthorized` | Private image or a typing mistake | `docker login`, check the name |
| `toomanyrequests` | Docker Hub pull limit | Log in, cache images, or use a mirror |
| `exec format error` | Image is for another CPU type (amd64 / arm64) | Build with `docker buildx build --platform linux/amd64` |
| `COPY failed` / `not found` during build | File is outside the build context, or in `.dockerignore` | Check the final `.` and `.dockerignore` |
| Old code is still running | The container uses the old image | Build, then **create a new** container (`docker compose up -d --build`) |
| Every build reinstalls packages | `COPY . .` comes before `npm ci` | Copy the package files first |

## Files, volumes, permissions

| Symptom | Cause | Fix |
|---|---|---|
| `permission denied` writing to a mounted folder (Linux) | User id in the container is not the owner | `--user "$(id -u):$(id -g)"`, or change the owner |
| `node_modules` is missing at runtime | A bind mount of the project hides the image's folder | Add a volume for `/app/node_modules` |
| Data disappeared | It was in the writable layer | Use a named volume |
| PostgreSQL ignores a new `POSTGRES_PASSWORD` | It is used only when the data folder is empty | Change it with SQL, or start with a new volume |
| Init scripts do not run | Same reason | Same fix |

## The daemon and the disk

| Symptom | Cause | Fix |
|---|---|---|
| `Cannot connect to the Docker daemon` | Not started, or wrong context | Start Docker; `docker context ls`, `echo $DOCKER_HOST` |
| `permission denied` on `docker.sock` | User not in the `docker` group | Add the user, log in again |
| `no space left on device` | Images, build cache or logs | `docker system df`, then prune carefully |
| One huge file under `/var/lib/docker/containers` | No log rotation | Set `max-size` and `max-file` |
| Everything is slow on a Mac | Large bind mounts through the VM | Keep `node_modules` in a volume |

```bash
# no-run (needs a systemd Linux host)
sudo systemctl status docker
sudo journalctl -u docker --since "10 min ago"
```

## Common mistakes

- **Restarting first, reading logs later.** Read first: removing a container also removes its logs.
- **Changing three things at once.** Change one, test, then the next.
- **Using `--privileged` or `chmod 777` to make an error go away.** This hides the cause and opens a hole.

## Clean up

```bash
docker rm -f trb-oom trb-kill trb-term trb-one trb-two trb-web
docker network rm trb-net
```

---
← [Docker vs Kubernetes](01-docker-vs-kubernetes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Interview questions](03-interview-questions.md) →

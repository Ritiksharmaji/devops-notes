# Docker architecture

> Part of **Docker introduction** (GeeksforGeeks Docker tutorial, section 1). Notes are in my own words.

## The big picture

Docker is a **client–server** system. The `docker` command does very little itself: it sends HTTP requests to a background service, and that service does the work.

```text
 docker CLI / Compose / Docker Desktop            (client)
        |
        |  REST API over a Unix socket, SSH or TLS
        v
 dockerd            API, networks, volumes, builds   (daemon)      Registry
        |                                                       (Docker Hub, ECR)
        v                                                              |
 containerd         images, container lifecycle  <---- pull / push ----+
        |
        v
 containerd-shim    one per container, stays with it
        |
        v
 runc               creates the container, then exits
        |
        v
 Linux kernel       namespaces + cgroups + overlay file system
        |
        v
 your process       (nginx, node, java ...)
```

## The parts

| Part | Job |
|---|---|
| **Client** (`docker`) | Turns your command into API calls and prints the answer. Can talk to a local or a remote daemon |
| **Docker API** | HTTP API of the daemon. Compose and most Docker GUIs use the same one |
| **Daemon** (`dockerd`) | Manages containers, networks, volumes, logs; runs builds through BuildKit |
| **containerd** | Lower-level runtime service: starts and watches containers, stores images |
| **containerd-shim** | Small parent process for each container. Keeps its output streams and exit code |
| **runc** | Small program that asks the kernel to create the container, following the OCI standard. It exits once the container starts |
| **Registry** | Stores images. Docker Hub is the default |

Why so many layers? Each part can be reused. Kubernetes, for example, talks to **containerd** directly and does not need `dockerd` at all. And because the shim is the container's parent, a daemon restart does not have to kill containers when **live restore** is enabled (it is off by default).

### The client only talks to an API

You can call the API with `curl` and skip the `docker` command:

```bash
SOCK="${DOCKER_HOST:-unix:///var/run/docker.sock}"
curl -s --unix-socket "${SOCK#unix://}" http://localhost/_ping; echo
curl -s --unix-socket "${SOCK#unix://}" http://localhost/version | grep -o '"ApiVersion":"[^"]*"' | head -1
```

```text
OK
"ApiVersion":"1.54"
```

Whoever can reach this socket controls the host as root. Never expose it over plain TCP, and be careful when a container asks you to mount `/var/run/docker.sock`.

To use a remote daemon, create a **context** over SSH:

```bash
# no-run (needs a server you can reach)
docker context create my-server --docker "host=ssh://user@server.example.com"
docker --context my-server ps
```

## What happens on `docker run`

```bash
docker run -d --name arch-web --memory 64m --cpus 0.5 --pids-limit 50 -p 8020:80 nginx:1.29-alpine
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8020 | grep '<title>'
```

```text
d922c6c8140b…
<title>Welcome to nginx!</title>
```

Behind that one command:

1. The **client** reads the flags and sends "create container" to the daemon.
2. If the image is **not present** locally, it is pulled: first the manifest, then only the missing layers.
3. The **daemon** creates the container: name, settings and a new empty **writable layer** on top of the image layers. State is now `created`.
4. The client sends "start container".
5. The daemon connects the container to a **network** (the default bridge here), gives it an IP address and sets up the port mapping.
6. **containerd** starts a **shim**, and the shim calls **runc**.
7. **runc** creates the namespaces and cgroup, switches to the container's root file system, and starts the main process as **PID 1**.
8. runc exits. The shim stays as the parent. With `-d` the client prints the id and returns; without it, the client stays attached to the output.

So `docker run` = `pull` (if needed) + `create` + `start` (+ `attach`).

The daemon records these steps as events:

```bash
docker events --since 1m --until "$(date +%s)" --filter container=arch-web --format '{{.Type}} {{.Action}}'
```

```text
container create
container start
```

And on the host you can see that a container is only a process with a shim as its parent. (`--pid host` lets this helper container see all processes of the Docker host.)

```bash
docker run --rm --pid host alpine:3.22 ps -o pid,ppid,args \
  | grep -E 'dockerd|bin/containerd$|nginx: master' | cut -c1-90
```

```text
 1460     1 /usr/bin/containerd
 1539     1 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock …
 5942  5902 nginx: master process nginx -g daemon off;
```

There is no `runc` in the list: it has already finished its job.

## Namespaces: what a process can see

A **namespace** gives a process its own view of one part of the system.

| Namespace | Gives the container its own… |
|---|---|
| **pid** | Process list. The main process is PID 1 |
| **net** | Network interfaces, IP address, ports |
| **mnt** | File system mounts |
| **uts** | Host name |
| **ipc** | Shared memory and message queues |
| **cgroup** | View of the cgroup tree |
| **user** | User ids. **Not separated by default**: root in the container is root on the host, with fewer rights. Rootless mode or `userns-remap` changes this |

```bash
echo "Inside the container:"
docker exec arch-web ps
echo "host name: $(docker exec arch-web hostname)"
echo "Same nginx master, seen from the host:"
docker top arch-web -o pid,ppid,args | head -2
```

```text
Inside the container:
PID   USER     TIME  COMMAND
    1 root      0:00 nginx: master process nginx -g daemon off;
   30 nginx     0:00 nginx: worker process
   …
   33 root      0:00 ps
host name: d922c6c8140b
Same nginx master, seen from the host:
PID                 PPID                COMMAND
5942                5902                nginx: master process nginx -g daemon off;
```

The same process has **PID 1** inside and a normal, bigger PID outside.

## Cgroups: how much a process can use

**Control groups (cgroups)** limit and measure CPU, memory, number of processes and disk I/O. The flags on `docker run` become plain values in the container's cgroup:

```bash
docker exec arch-web sh -c 'cd /sys/fs/cgroup; echo "memory.max $(cat memory.max)"; echo "cpu.max    $(cat cpu.max)"; echo "pids.max   $(cat pids.max)"'
```

```text
memory.max 67108864
cpu.max    50000 100000
pids.max   50
```

- `memory.max` is 64 MB in bytes. A container that goes over it is killed (exit code 137).
- `cpu.max` means 50 ms of CPU time in every 100 ms, so half a CPU. A container over the limit is slowed down, not killed.
- Without flags there is **no limit**: one container can use all the memory of the host.

These paths are for cgroup v2, which current Linux distributions use.

Short version: **namespaces decide what you can see, cgroups decide how much you can use.** Docker adds more protection on top: a reduced list of root **capabilities**, a **seccomp** filter that blocks risky system calls, and AppArmor or SELinux where available.

## The layered file system

An image is a stack of read-only layers. A container adds one writable layer. The kernel's **overlay** file system shows them as one folder.

```text
 writable layer   (this container only; deleted with it)
 ---------------
 image layer 3    COPY . .
 image layer 2    RUN npm ci          read-only, shared by all
 image layer 1    base image          containers of this image
```

- **Reading** a file: the top-most layer that has it wins.
- **Changing** an image file: it is first copied up into the writable layer (**copy-on-write**). The image never changes.
- **Deleting** an image file: only a "hidden" marker is written; the image keeps the file.

`docker diff` shows what is in the writable layer. `A` is added, `C` is changed, `D` is deleted:

```bash
docker exec arch-web sh -c 'echo hi > /tmp/new.txt; rm /usr/share/nginx/html/50x.html'
docker diff arch-web | grep -E 'new.txt|50x'
```

```text
D /usr/share/nginx/html/50x.html
A /tmp/new.txt
```

Since Docker 29, fresh installations keep images in the **containerd image store** (`docker info` shows storage driver `overlayfs`). Older and upgraded ones may still show `overlay2`. Daily commands are the same.

## On Mac and Windows

The CLI runs on your Mac or Windows. The daemon and all containers run in a **Linux VM**. So the "host" in this page is that VM, and paths like `/var/lib/docker` exist inside the VM, not on your Mac.

## Common mistakes

- **Saying "Docker is the container runtime of Kubernetes".** Kubernetes talks to containerd or CRI-O. Your Docker-built images still work, because the format is standard.
- **Thinking an image is copied for each container.** Layers are shared. Ten containers from one image add only ten thin writable layers.
- **Forgetting limits.** Set `--memory` in production.
- **Mounting the Docker socket into a container without thinking.** That container can then control the whole host.

## Clean up

```bash
docker rm -f arch-web
```

---
← [Installing Docker](02-installing-docker.md) | [Section overview](README.md) · [Quick view](notes.md)

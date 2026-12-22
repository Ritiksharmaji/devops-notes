# Docker introduction

> Part of **Docker introduction** (GeeksforGeeks Docker tutorial, section 1). Notes are in my own words.

## What Docker is

**Docker** is a tool that packs an application together with everything it needs (runtime, libraries, system files, settings) into one **image**, and runs that image as an isolated process called a **container**.

If a machine can run Docker, it can run your app. You do not have to install Node, Java or PostgreSQL on that machine first.

## The problem it solves

Think of a Node API that works on your laptop and fails on the server. The usual reasons:

| Problem without containers | What goes wrong | How Docker helps |
|---|---|---|
| Different runtime versions | Laptop has Node 22, server has Node 18 | The Node version is inside the image |
| Missing system packages | A native module needs a library the server lacks | The library is inside the image |
| Two apps on one server need different versions | One upgrade breaks the other app | Each container has its own files |
| Long setup for a new developer | A page of steps, one of them is always old | `docker compose up` starts everything |
| "What exactly is running in production?" | Nobody is sure | You deploy one image with a known tag or digest |

What you test is what you ship: the **same image** goes from laptop to CI to production. Only the configuration (environment variables, secrets, volumes) changes.

Docker does not fix everything. The image must match the **CPU architecture** (amd64 or arm64), and wrong configuration or bad data still breaks an app in a container.

## Containers vs virtual machines

A **virtual machine (VM)** imitates a whole computer and boots its own operating system. A **container** is a normal process on the host, and the kernel limits what that process can see and use.

```text
   Virtual machines                      Containers

 +-------+ +-------+               +-------+ +-------+ +-------+
 | App A | | App B |               | App A | | App B | | App C |
 | libs  | | libs  |               | libs  | | libs  | | libs  |
 | guest | | guest |               +-------+ +-------+ +-------+
 |  OS   | |  OS   |               |      Container engine      |
 +-------+ +-------+               +----------------------------+
 |   Hypervisor    |               |  Host OS (one shared kernel)|
 +-----------------+               +----------------------------+
 |    Hardware     |               |          Hardware          |
 +-----------------+               +----------------------------+
```

| Point | Virtual machine | Container |
|---|---|---|
| What is isolated | A full machine | A process (or a few) |
| Kernel | Its own | Shared with the host |
| Typical size | Gigabytes | A few MB to several hundred MB |
| Start time | Boots an OS: often tens of seconds | Starts a process: usually under a second |
| Isolation | Stronger (hardware level) | Good, but a kernel bug can affect all |
| Different OS kernel | Yes, for example Windows on Linux | No: Linux containers need a Linux kernel |
| Best for | Strong separation, other kernels, full servers | Packing and running applications |

They work well **together**. Most cloud containers run inside VMs. On Mac and Windows, Docker runs a small Linux VM for you, because Linux containers need a Linux kernel.

## See it: different systems, one kernel

These two images contain different Linux distributions, but report the same kernel, because both use the kernel of the Docker host.

```bash
docker run --rm alpine:3.22 cat /etc/os-release | head -3
docker run --rm postgres:17-alpine postgres --version
echo "kernel seen by alpine:   $(docker run --rm alpine:3.22 uname -r)"
echo "kernel seen by busybox:  $(docker run --rm busybox:1.37 uname -r)"
```

```text
NAME="Alpine Linux"
ID=alpine
VERSION_ID=3.22.8
postgres (PostgreSQL) 17.12
kernel seen by alpine:   6.8.0-117-generic
kernel seen by busybox:  6.8.0-117-generic
```

You also ran a PostgreSQL program without installing PostgreSQL. `--rm` deletes the container when it exits.

## See it: an image is a template, a container is an instance

If you know Java or JavaScript, an image is like a **class** and a container is like an **object**. One image can start many containers, and each one has its own writable files.

```bash
docker run -d --name intro-a alpine:3.22 sleep 300
docker run -d --name intro-b alpine:3.22 sleep 300

docker exec intro-a sh -c 'echo "only in A" > /note.txt'

docker exec intro-a cat /note.txt
docker exec intro-b cat /note.txt || true      # B never got this file
```

```text
ab0f576f7d2e…
35da67504f7b…
only in A
cat: can't open '/note.txt': No such file or directory
```

(The two long lines are container ids.)

When you remove a container, its writable layer goes with it. A new container starts clean from the image:

```bash
docker rm -f intro-a
docker run --rm alpine:3.22 ls /note.txt || true
```

```text
intro-a
ls: /note.txt: No such file or directory
```

This is why real data goes into a **volume** ([section 09](../09-docker-volumes/README.md)).

## Key terms

| Term | Meaning |
|---|---|
| **Image** | Read-only template: files plus settings such as the default command. Built in layers |
| **Layer** | One set of file changes in an image. Layers are cached and shared between images |
| **Container** | A running (or stopped) instance of an image, with its own thin writable layer |
| **Dockerfile** | Text file with the steps to build an image |
| **Tag** | A readable label for an image version, such as `node:22-alpine`. It can be moved to another image |
| **Digest** | `sha256:…` hash of the content. It never points to anything else |
| **Registry** | Server that stores images, such as Docker Hub or Amazon ECR |
| **Repository** | One named set of images in a registry, such as `yourname/app` |
| **Docker Engine** | The daemon, its API and the CLI |
| **Docker Desktop** | App for Mac, Windows and Linux: Engine in a VM, plus a GUI and tools |
| **Volume** | Storage managed by Docker that outlives a container |
| **Network** | Virtual network that lets containers talk to each other |
| **Compose** | Tool to describe and run several containers from one YAML file |
| **Orchestrator** | Runs containers across many machines: Kubernetes, Swarm, Amazon ECS |

The normal flow:

```text
Dockerfile --build--> Image --push--> Registry --pull--> Image on server --run--> Container
```

## Where it is used

- **Local development**: start PostgreSQL and Redis for a project with one command.
- **CI**: build and test in a clean, repeatable environment.
- **Deployment**: ship one image to a server, Amazon ECS or Kubernetes.
- **Microservices**: each service has its own runtime and release cycle.
- **Trying tools**: run something once and leave nothing installed.

When it may not help: a desktop GUI app, a program that needs a different kernel, or a tiny static site that a hosting service already handles.

## Docker and the open standard

Docker made containers popular in 2013, but it does not own the idea. The **Open Container Initiative (OCI)** defines the image format and how to run it. So an image you build with Docker also runs on containerd, Podman, CRI-O and Kubernetes.

## Common mistakes

- **Thinking a container is a small VM.** It is a process. When its main process ends, the container stops.
- **Keeping data inside a container.** It is lost when the container is removed. Use a volume.
- **Changing a running container by hand.** The next container will not have the change. Edit the Dockerfile and build again.
- **Trusting `latest`.** It is only a default tag name, not "the newest version". Name the version you want.
- **Assuming containers are fully secure.** They share the kernel. Run as a non-root user and give only the rights the app needs.

## Clean up

```bash
docker rm -f intro-b
```

---
[Section overview](README.md) · [Quick view](notes.md) | [Installing Docker](02-installing-docker.md) →

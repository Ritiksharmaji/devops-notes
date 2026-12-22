# Docker introduction — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Docker introduction](01-docker-introduction.md) | Pack an app with everything it needs into an image, run it as an isolated process |
| 2 | [Installing Docker](02-installing-docker.md) | Servers: Docker Engine from Docker's apt repository. Mac and Windows: Docker Desktop |
| 3 | [Docker architecture](03-docker-architecture.md) | CLI → API → dockerd → containerd → shim → runc → kernel |

## The flow

```text
Dockerfile --build--> Image --push--> Registry --pull--> Image --run--> Container
```

## Words to know

| Term | Short meaning |
|---|---|
| Image | Read-only template, built in layers |
| Container | Running or stopped instance, with its own writable layer |
| Registry | Server that stores images (Docker Hub, ECR) |
| Tag / digest | Movable label / fixed content hash |
| Volume | Data that outlives the container |
| Daemon (`dockerd`) | Background service that does the work |
| containerd | Starts and watches containers, stores images |
| runc | Creates the container with the kernel, then exits |
| OCI | Open standard for images and runtimes |

## Cheat sheet

```bash
# no-run  (templates)
docker version                    # client and server versions
docker info                       # storage driver, limits, counts
docker run hello-world            # full test
docker context ls                 # which daemon am I talking to?

# Ubuntu, after adding Docker's apt repository
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"   # then log out and in; same power as root

# limits (cgroups)
docker run -d --memory 512m --cpus 1 --pids-limit 200 IMAGE
```

## Container or virtual machine?

| | Container | VM |
|---|---|---|
| Isolates | A process | A whole machine |
| Kernel | Shared with host | Its own |
| Start | Usually under a second | Boots an OS |
| Size | MBs | GBs |
| Isolation | Good | Stronger |
| Choose it for | Packing and running apps | Another kernel, strong separation |

## Namespaces or cgroups?

| | Question it answers | Examples |
|---|---|---|
| **Namespaces** | What can the process **see**? | pid, net, mnt, uts, ipc, cgroup, user |
| **Cgroups** | How much can it **use**? | memory, CPU, number of processes, disk I/O |

## `docker run` in seven steps

1. CLI sends the request to the daemon's API.
2. Image missing? Pull the manifest and the missing layers.
3. Create the container: settings and a writable layer.
4. Connect the network, IP address and ports.
5. containerd starts a shim, the shim calls runc.
6. runc sets up namespaces and cgroups and starts PID 1.
7. runc exits; the shim stays with the container.

## Traps to remember

- A container stops when its **main process** ends.
- `docker rm` deletes the writable layer. Data belongs in a volume.
- `latest` is only the default tag name, not the newest version.
- The `docker` group and `docker.sock` give root power on the host.
- Published ports bypass **ufw**. Use `127.0.0.1:` for private ones.
- No limits by default: set `--memory`.
- The default `json-file` logs grow without a limit.
- Root in the container is host root with fewer rights, unless you use rootless mode or user namespaces.
- `apt-key` and `docker-compose` (with a dash) are old. Use a keyring file and `docker compose`.

### One line to remember

**A container is a normal Linux process with a limited view (namespaces), a limited budget (cgroups) and its own files (image layers plus one writable layer).**

## Practice questions

<details><summary>1. Why does a container start faster than a VM?</summary>

A VM boots a complete operating system. A container only starts a process on a kernel that is already running.
</details>

<details><summary>2. Two containers from different distributions show the same `uname -r`. Why?</summary>

An image contains files and libraries, not a kernel. Both containers use the kernel of the Docker host.
</details>

<details><summary>3. How can Linux containers run on a Mac?</summary>

Docker Desktop (or Colima, OrbStack) runs a small Linux VM. The daemon and the containers live in that VM; only the CLI runs on the Mac.
</details>

<details><summary>4. What do dockerd, containerd and runc each do?</summary>

dockerd offers the API and manages networks, volumes, logs and builds. containerd manages the container lifecycle and images. runc asks the kernel to create one container and then exits.
</details>

<details><summary>5. A file from the image is deleted inside a container. Is the image smaller now?</summary>

No. Image layers are read-only. The container's writable layer only gets a marker that hides the file. A new container sees the file again.
</details>

<details><summary>6. Why should you be careful with the `docker` group?</summary>

A member can start a container that mounts the host's `/` and change anything as root. It is the same trust level as `sudo`.
</details>

<details><summary>7. What happens when a container passes its memory limit? And its CPU limit?</summary>

Memory: the kernel kills a process, normally the main one, and the container exits with 137. CPU: the container is only slowed down.
</details>

---
[Section overview](README.md) · Next section: [Docker commands](../02-docker-commands/README.md)

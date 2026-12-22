# Docker interview questions (my addition)

> Part of **Docker vs Kubernetes** (GeeksforGeeks Docker tutorial, section 11). Notes are in my own words.

30 questions over all 11 sections. Say your answer aloud first, then open it. A good interview answer has three parts: **the definition, the reason, and one example from your own work.**

## Basics and architecture

<details><summary>1. What is Docker, and which problem does it solve?</summary>

Docker packs an application with its runtime and libraries into an image and runs it as an isolated container. It solves "works on my machine": the same image runs on the laptop, in CI and in production. Only configuration changes between them.
</details>

<details><summary>2. How is a container different from a virtual machine?</summary>

A VM has its own operating system and kernel, on top of a hypervisor. A container is a process on the host that shares the host's kernel. So containers are smaller and start faster, while VMs isolate more strongly. In the cloud, both are often used together: containers inside VMs.
</details>

<details><summary>3. What is the difference between an image and a container?</summary>

An image is a read-only template made of layers. A container is an instance of it: the image layers plus one thin writable layer, settings and a process. One image can start many containers.
</details>

<details><summary>4. What happens when you run `docker run nginx`?</summary>

The CLI calls the daemon's API. If the image is missing, the daemon pulls it. It creates the container with a writable layer, and connects it to the default bridge network. containerd starts a shim, which calls runc. runc sets up namespaces and cgroups and starts the main process as PID 1. Then runc exits and the shim stays.
</details>

<details><summary>5. What are namespaces and cgroups?</summary>

Both are Linux kernel features. **Namespaces** limit what a process can see: its own processes, network, mounts and host name. **Cgroups** limit how much it can use: memory, CPU, number of processes. Isolation comes from the first, resource limits from the second.
</details>

## Commands and daily work

<details><summary>6. `docker run`, `docker start` and `docker exec`: when do you use each?</summary>

`run` creates and starts a **new** container from an image. `start` starts an **existing** stopped one with its old settings and files. `exec` runs an extra command inside a container that is **already running**.
</details>

<details><summary>7. What is the difference between `docker stop` and `docker kill`?</summary>

`stop` sends SIGTERM, waits (10 seconds by default) and then sends SIGKILL, so the app can finish its requests. `kill` sends SIGKILL at once. If an app always takes the full 10 seconds, it probably does not receive or handle SIGTERM: check the shell form of `CMD` and PID 1.
</details>

<details><summary>8. A container exits right after it starts. How do you find the reason?</summary>

`docker ps -a` for the exit code, `docker logs` for the message, `docker inspect` for `OOMKilled` and the command. Code 0 means the main process simply ended, 126 or 127 is a wrong command, 137 is SIGKILL (often memory). If it is still not clear, start the same image with `--entrypoint sh` and try by hand.
</details>

## Dockerfile and images

<details><summary>9. What is the difference between CMD and ENTRYPOINT?</summary>

`ENTRYPOINT` is the program that always runs. `CMD` is the default command, or the default **arguments** when an entrypoint exists. Words after the image name in `docker run` replace `CMD`, but not `ENTRYPOINT` (for that you need `--entrypoint`). Use the exec form, `["node","server.js"]`, so that the app is PID 1 and gets signals.
</details>

<details><summary>10. COPY or ADD?</summary>

Use `COPY` for normal files. `ADD` can also unpack a local tar file and download from a URL or a Git repository. That extra behaviour can surprise people, so use `ADD` only when you need it.
</details>

<details><summary>11. How does the build cache work, and how do you order a Dockerfile for it?</summary>

Each step is cached. A step is reused when the instruction, its input files and all earlier steps are unchanged. After the first change, everything below runs again. So put rare changes first: base image, then `package*.json`, then `npm ci`, and `COPY . .` at the end. A code change then does not install the packages again.
</details>

<details><summary>12. What is a multi-stage build, and why use it?</summary>

A Dockerfile with several `FROM` lines. The first stage has the compiler and build tools; the last stage copies only the result, for example a `dist` folder or a jar file. The final image is smaller, and has fewer packages that could be attacked.
</details>

<details><summary>13. How do you make an image smaller?</summary>

Choose a small base (alpine or slim), use a multi-stage build, install only production dependencies, delete package caches **in the same `RUN`**, and use a `.dockerignore`. Deleting files in a later layer does not help, because the earlier layer still contains them.
</details>

<details><summary>14. What is the difference between ARG and ENV?</summary>

`ARG` exists only during the build. `ENV` is stored in the image and is visible to the running app. Neither is safe for secrets: build arguments can show up in the image history. For build secrets use `RUN --mount=type=secret`.
</details>

## Registries and Docker Hub

<details><summary>15. What is the difference between a registry, a repository, a tag and a digest?</summary>

A registry is the server (Docker Hub, ECR). A repository is one named set of images in it. A tag is a label that can be moved to another image. A digest is a hash of the content, so it always means exactly the same image. For a deployment you can repeat, use a digest or a tag you never move.
</details>

<details><summary>16. Why should you not deploy the `latest` tag?</summary>

`latest` is only the default name, and it can point to something new tomorrow. You cannot tell which version runs, two servers can have different code, and a rollback has no clear target. Tag with a version or the Git commit.
</details>

<details><summary>17. When would you use a private registry, and which ones do you know?</summary>

For company code, to control access, to be near the servers, to scan images and to avoid public pull limits. Options: Amazon ECR, GitHub Container Registry, Google Artifact Registry, Azure Container Registry, Harbor, or the open-source `registry` image that you host yourself. A self-hosted one needs TLS, authentication and backups.
</details>

## Docker Compose

<details><summary>18. What is Docker Compose good for, and what is it not?</summary>

It describes several services, networks and volumes in one YAML file and starts them with `docker compose up -d`. It is great for development, tests and one small server. It manages **one machine** only: no failover to another host and no automatic scaling.
</details>

<details><summary>19. Does `depends_on` wait until the database is ready?</summary>

Not in the short form: it only waits until the container has **started**. For "ready", give the database a `healthcheck` and use `depends_on` with `condition: service_healthy`. The app should still retry its connection, because a database can also restart later.
</details>

<details><summary>20. How do containers in one Compose project find each other?</summary>

Compose creates one network for the project, and Docker's DNS resolves **service names**. The API connects to `db:5432`, using the container port. `localhost` would be the API container itself, and published ports are only needed for access from outside.
</details>

## Storage and volumes

<details><summary>21. What is the difference between a volume, a bind mount and tmpfs?</summary>

A **volume** is managed by Docker and is the normal choice for data such as a database. A **bind mount** shows a host folder inside the container, which is good for source code in development. **tmpfs** lives in memory only and is gone when the container stops.
</details>

<details><summary>22. What happens to data when a container is stopped, and when it is removed?</summary>

After `stop`, the writable layer is kept, and `start` brings the files back. After `rm`, that layer is deleted. Data in named volumes and bind mounts stays in both cases. `docker compose down` keeps named volumes too, but `down -v` deletes them.
</details>

<details><summary>23. How do you back up a volume?</summary>

Start a small helper container that mounts the volume read-only and a host folder, and write a tar file. For a database, stop it first, or better, use its own tool, such as `docker exec db pg_dump …`: copying files of a running database can give a broken backup. Also test the restore.
</details>

## Networking

<details><summary>24. Which network drivers do you know?</summary>

`bridge` (default, private network on one host), `host` (uses the host's network directly), `none` (no network), `overlay` (across several hosts, for Swarm), and `macvlan` / `ipvlan` (containers get addresses on the physical network). For apps on one host, use a **user-defined bridge**.
</details>

<details><summary>25. Why create your own bridge network if there is already a default one?</summary>

On a user-defined bridge, containers find each other **by name** through DNS. It also separates projects from each other, and you can connect or disconnect a running container. The default bridge has no name resolution, except with the old `--link`.
</details>

<details><summary>26. What is the difference between EXPOSE and `-p`?</summary>

`EXPOSE` is only documentation in the image; it opens nothing. `-p 8080:3000` publishes container port 3000 on host port 8080. Containers on the same network do not need either one to talk to each other. Without an address, `-p` listens on all interfaces, so use `127.0.0.1:` for private ports.
</details>

## Swarm and security

<details><summary>27. What is Docker Swarm?</summary>

The cluster mode built into Docker Engine. Managers keep the desired state, workers run the tasks. You define **services** with a number of replicas, and you get rolling updates, a routing mesh and secrets. It is much simpler than Kubernetes, but has no automatic scaling and a much smaller ecosystem.
</details>

<details><summary>28. How do you make a container more secure?</summary>

- Use a small, trusted base image; update and scan it (Docker Scout, Trivy).
- Run as a non-root `USER`.
- Drop rights: `--cap-drop ALL`, `--security-opt no-new-privileges`, `--read-only`.
- Set memory, CPU and process limits.
- Keep secrets out of images and Git.
- Never use `--privileged` or mount `docker.sock` without a strong reason.
- Publish only the ports you need.
</details>

## Docker and Kubernetes

<details><summary>29. Docker or Kubernetes: how do they relate?</summary>

They do different jobs. Docker builds images and runs containers on one machine. Kubernetes runs containers on many machines and keeps the desired state: scheduling, scaling, self-healing and rolling updates. Typical flow: Docker builds the image in CI, a registry stores it, Kubernetes pulls and runs it.
</details>

<details><summary>30. Kubernetes removed Docker support in 1.24. Do Docker images still work?</summary>

Yes. Only the **dockershim** adapter for Docker Engine was removed. Nodes now use containerd or CRI-O, and those run any OCI image, including ones built with Docker. What broke were pods that used the node's `docker.sock`, and scripts that ran `docker` commands on the nodes (use `crictl`).
</details>

## Practical tasks you may get

1. Write a Dockerfile for a Node API: multi-stage, non-root, good cache order. → [Section 03](../03-dockerfile-and-images/README.md)
2. Start an API, PostgreSQL and Redis with Compose, with health checks and a volume. → [Section 05](../05-docker-compose/README.md)
3. "The API cannot reach the database": find the reason. → [Troubleshooting guide](02-troubleshooting-guide.md)
4. Explain each part of `docker run -d --name api -p 127.0.0.1:8080:3000 -m 512m --init --restart unless-stopped yourname/api:1.4.0`. → [Container lifecycle](../02-docker-commands/02-container-lifecycle.md)

---
← [Troubleshooting guide](02-troubleshooting-guide.md) | [Section overview](README.md) · [Quick view](notes.md)

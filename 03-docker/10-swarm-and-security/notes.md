# Docker Swarm and security — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Docker Swarm](01-docker-swarm.md) | Many Docker hosts act as one; you state the wish, Swarm keeps it true |
| 2 | [Security best practices](02-security-best-practices.md) | Non-root, no capabilities, read-only, limits, no secrets in images |
| 3 | [Security tools](03-security-tools.md) | Lint the Dockerfile, scan the image, list its contents, check the host |

## Cheat sheet

```bash
# no-run  (templates)
# --- Swarm ---
docker swarm init --advertise-addr 10.0.0.10
docker swarm join-token worker
docker node ls
docker service create --name web --replicas 3 -p 80:8080 yourname/app:1.0
docker service ls
docker service ps web
docker service logs -f web
docker service scale web=5
docker service update --image yourname/app:1.1 web
docker service rollback web
printf '%s' "$VALUE" | docker secret create db_password -
docker stack deploy -c stack.yaml shop
docker stack services shop
docker stack rm shop
docker node update --availability drain node-3
docker swarm leave                              # --force on the last manager deletes the cluster

# --- Hardened run ---
docker run -d --user 1000:1000 --read-only --tmpfs /tmp \
  --cap-drop ALL --security-opt no-new-privileges \
  --memory 256m --cpus 0.5 --pids-limit 100 \
  -p 127.0.0.1:8080:3000 yourname/app:1.0

# --- Tools ---
docker build --check .
docker run --rm -i hadolint/hadolint < Dockerfile
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 yourname/app:1.0
docker scout cves yourname/app:1.0
docker buildx build --sbom=true --provenance=true -t yourname/app:1.0 --push .
```

## Compose, Swarm or Kubernetes

| | Compose | Swarm | Kubernetes |
|---|---|---|---|
| Machines | One | Several | Several to thousands |
| Setup | None | One command | A cluster, or a cloud service |
| Self-healing | `restart:` only, on one host | Yes, also moves to other nodes | Yes |
| Rolling update | No | Yes | Yes |
| Autoscaling | No | **No** | Yes |
| Secrets | Files | Encrypted store | Secret objects |
| Jobs and ecosystem | Everyone uses it for dev | Small | The standard |

## Swarm words

| Word | Short meaning |
|---|---|
| Service | The wish (image, copies, ports) |
| Task | One copy, on one node |
| Stack | Services from one file |
| Manager / worker | Decides / only runs |
| Routing mesh | A published port works on every node |
| Quorum | Majority of managers: 3 can lose 1, 5 can lose 2 |

## Which security setting stops what

| Setting | Stops |
|---|---|
| `USER` / `--user` | Being root after a break-in |
| `--cap-drop ALL` | Using root's special powers |
| `no-new-privileges` | Becoming root through setuid files |
| `--read-only` | Dropping and changing files |
| Memory, CPU, PID limits | One container starving the host |
| Secrets as files | Leaks through images, `inspect` and logs |
| Rootless mode | An escaped process being root on the host |

## Which tool when

| I want to… | Use |
|---|---|
| Check the Dockerfile | `docker build --check`, Hadolint |
| Find known holes | Trivy, Docker Scout, Grype |
| Know what is inside | SBOM (BuildKit, Syft, Trivy, Scout) |
| Check the server | Docker Bench for Security |
| Watch running containers | Falco |
| Sign images | Cosign |

## Traps to remember

- `docker stack deploy` ignores `build:`, `depends_on` and `container_name`. Push images first.
- Two managers are **not** safer than one.
- Local volumes do not follow a task to another node.
- Mounting `docker.sock`, even with `:ro`, gives root on the host. The `docker` group does too.
- `--privileged` is never the right fix.
- A secret in `ENV`, `ARG` or an earlier layer stays in the image, even after `unset` or `rm`.
- "0 CVEs" is not "secure", and a clean scan gets old.
- Tags can be moved. Pin third-party GitHub Actions to a full commit SHA.

### One line to remember

**Swarm keeps the number of containers right; hardening keeps each one harmless.**

## Practice questions

**1. What is the difference between a service, a task and a container?**

<details><summary>Answer</summary>

A service is the wish ("3 copies of this image"). Swarm makes one task per copy and places it on a node. Each task runs one container. If the container dies, Swarm makes a **new** task.

</details>

**2. A swarm has 4 managers. How many can fail?**

<details><summary>Answer</summary>

One. The majority of 4 is 3. That is the same as with 3 managers, so the fourth brings no extra safety. Use odd numbers.

</details>

**3. A swarm of 5 nodes runs `web` with 2 replicas on port 80. You open a node that has no replica. What happens?**

<details><summary>Answer</summary>

It works. The routing mesh listens on port 80 of every node and forwards the request to a running copy.

</details>

**4. Is Docker Swarm dead? Answer as in an interview.**

<details><summary>Answer</summary>

No. It ships with Docker Engine, still gets fixes, and Mirantis supports it in its paid product until at least 2030. But Kubernetes is the industry standard, with autoscaling, managed cloud services and a far bigger ecosystem. Swarm fits a small team with a few servers.

</details>

**5. The container runs as root but with `--cap-drop ALL`. Why still add `USER`?**

<details><summary>Answer</summary>

UID 0 still owns root's files, in the image and in host folders that you mount. After an escape it is UID 0 on the host. Layers of defence work together; one of them may fail.

</details>

**6. A colleague mounts `/var/run/docker.sock:ro` in a dashboard container and says it is read-only. What do you reply?**

<details><summary>Answer</summary>

`:ro` protects only the socket file. API calls still go through it, so the container can ask Docker to start a new one that mounts the host's `/`. That is root on the host.

</details>

**7. A Dockerfile has `COPY .npmrc .`, then `RUN npm ci`, then `RUN rm .npmrc`. Is the token safe?**

<details><summary>Answer</summary>

No. The `COPY` layer still holds the file. Use `RUN --mount=type=secret,id=npmrc,target=/app/.npmrc npm ci`, and change the token that leaked.

</details>

**8. Your image passed the scan last month and nobody changed it. Today it has 3 critical CVEs. Why, and what now?**

<details><summary>Answer</summary>

New holes were found in packages you already had. Rebuild on an updated base image, scan again and redeploy. Do it on a schedule. With an SBOM you can see quickly which images are affected.

</details>

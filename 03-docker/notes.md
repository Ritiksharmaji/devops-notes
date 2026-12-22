# Docker — quick review

The whole of Docker on one page. Each section links to its full notes. Start from the [index](README.md) if you are new.

## The big idea

```
Dockerfile ──build──► Image ──run──► Container
 (recipe)            (read-only      (image + writable layer
                      layers)         + a running process)
                        │
                   push │ pull
                        ▼
                     Registry (Docker Hub, ECR ...)
```

- A container is **a normal Linux process** with a limited view (**namespaces**), a limited budget (**cgroups**) and its own files.
- It shares the host's **kernel**. That is why it starts fast, and why it is a weaker wall than a virtual machine.
- `docker run` goes: CLI → API → `dockerd` → `containerd` → `runc` → your process.

Full notes: [introduction](01-introduction/README.md)

## Commands you use every day

```bash
# no-run  (templates)
docker run -d --name web -p 8080:80 nginx:1.29-alpine    # new container, in the background
docker ps -a                                             # all containers, stopped ones too
docker logs -f web                                       # follow the logs
docker exec -it web sh                                   # shell inside a running container
docker inspect web                                       # every setting, as JSON
docker stats --no-stream                                 # CPU and memory now
docker cp web:/etc/nginx/nginx.conf .                    # copy a file out
docker stop web && docker rm web                         # SIGTERM, then remove
docker build -t yourname/app:1.0 .                       # build an image
docker push yourname/app:1.0                             # send it to the registry
docker system df                                         # what uses the disk
```

| `run` | `start` | `exec` |
|---|---|---|
| New container from an image | Wakes a stopped container | Extra command in a running container |

Full notes: [commands](02-docker-commands/README.md)

## Dockerfile

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

| Pair | Difference |
|---|---|
| `CMD` / `ENTRYPOINT` | `CMD` is the default, easily replaced on `run`. `ENTRYPOINT` is the fixed program, and `CMD` becomes its arguments |
| `ARG` / `ENV` | `ARG` exists only during the build. `ENV` stays in the running container |
| `COPY` / `ADD` | Use `COPY`. `ADD` also downloads URLs and unpacks local tar files |
| Exec form / shell form | `["node","x.js"]` gets signals directly. `node x.js` runs through `sh`, which may not pass them on |

**Small, fast and safe images:** small base, multi-stage build, dependencies copied **before** the source code, a `.dockerignore`, a non-root `USER`, and **never a secret in any layer**.

Full notes: [Dockerfile and images](03-dockerfile-and-images/README.md)

## Compose: many containers, one file

```yaml
services:
  api:
    build: .
    ports: ["127.0.0.1:3000:3000"]
    environment:
      DB_HOST: db
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:?set it in .env}
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 10
volumes:
  pgdata:
```

- `docker compose up -d` starts it, `down` removes it, and **`down -v` also deletes the data**.
- Services find each other by **service name** (`db`), not `localhost`.
- Plain `depends_on` waits only for the **start**. Use `service_healthy` to wait until it is **ready**.
- `docker compose` (with a space) is the current tool, and the `version:` key is no longer needed.

Full notes: [Docker Compose](05-docker-compose/README.md)

## Data

| | Volume | Bind mount | tmpfs | Writable layer |
|---|---|---|---|---|
| Lives in | Docker's own area | A folder you choose | Memory | The container |
| Survives `docker rm` | Yes | Yes | No | **No** |
| Use for | Databases, app data | Source code in development, config files | Secrets, temp files | Nothing important |

- `docker commit`, `save` and `export` **never include volume data**. Back up a volume with a helper container and `tar`, or a database with its own dump tool.

Full notes: [storage and backup](06-engine-and-storage/README.md), [volumes](09-docker-volumes/README.md)

## Networking

| Driver | Use |
|---|---|
| **User-defined bridge** | The normal choice on one host: names work, and projects are separated |
| Default bridge | What you get if you say nothing: **no names** |
| host | No network isolation; shares the host's ports |
| none | No network |
| overlay | Many hosts (Swarm) |

- `-p 8080:80` = **host:container**. `EXPOSE` alone opens nothing.
- `-p 8080:80` listens on **every** interface and can bypass `ufw`. Use `-p 127.0.0.1:8080:80` for local only.
- Inside a container, `localhost` means **that container**.

Full notes: [networking](07-networking/README.md)

## Registries

- Full image name: `registry/namespace/repository:tag`. With no registry it means Docker Hub; with no tag it means `latest`.
- `latest` is **only a name**, not "the newest". Deploy a fixed version or a **digest** (`@sha256:…`).
- Log in with an **access token**, not your password. Docker Hub limits how many images you can pull.
- Built on an Apple Silicon Mac for an x86 server? Use `--platform linux/amd64`.

Full notes: [Docker Hub](04-docker-hub/README.md), [private registry](08-docker-registry/README.md)

## Security checklist

- [ ] Run as a **non-root** user
- [ ] `--cap-drop ALL`, then add back only what is needed
- [ ] `--security-opt no-new-privileges` and `--read-only` where possible
- [ ] Set `--memory`, `--cpus` and `--pids-limit`
- [ ] Never mount `/var/run/docker.sock` into a container you don't fully trust: it gives **root on the host**
- [ ] No secrets in the image, build arguments or Git
- [ ] Pin base images, rebuild often, and scan in CI

Full notes: [Swarm and security](10-swarm-and-security/README.md)

## When it breaks

| Sign | Meaning |
|---|---|
| Exit 0 at once | The main process finished. A container lives only as long as **PID 1** |
| Exit 125 | Docker itself failed, such as a wrong option |
| Exit 126 / 127 | Command can't be executed / not found |
| Exit 137 | `SIGKILL`: out of memory, or it ignored `SIGTERM` |
| Exit 143 | Ended by `SIGTERM`, a normal stop |
| `port is already allocated` | Another container or program uses that host port |
| `exec format error` | Image built for another CPU type |
| Works on the host, not from the container | You used `localhost`; use the service name |

**Order to debug:** `docker ps -a` → `docker logs` → `docker inspect` → `docker exec`.

Full notes: [troubleshooting](11-docker-vs-kubernetes/02-troubleshooting-guide.md)

## Docker, Swarm or Kubernetes?

| | Docker + Compose | Swarm | Kubernetes |
|---|---|---|---|
| Machines | One | Several | Many |
| Heals and scales | Restart policies only | Yes, but no built-in autoscaling | Yes, with autoscaling |
| Effort to learn | Low | Low to medium | High |
| Good for | Development, small apps | Small teams with a few servers | Larger production systems |

Kubernetes doesn't replace images: it runs the **same images** you build with Docker.

## Ten lines to remember

1. Image = template. Container = running copy.
2. A container ends when its main process ends.
3. Containers are disposable, and data goes in **volumes**.
4. Copy dependencies first and code last, for a fast cache.
5. Multi-stage builds keep build tools out of the final image.
6. Use your own network, and call containers **by name**.
7. Publish only the ports the outside needs.
8. Never deploy `latest`.
9. Never run as root, and never bake in secrets.
10. `down -v` and `prune --volumes` delete data for good.

## Test yourself

30 questions with answers: [interview questions](11-docker-vs-kubernetes/03-interview-questions.md). Each section's `notes.md` also ends with practice questions.

# Docker commands — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Docker commands](01-docker-commands.md) | `docker OBJECT VERB [options] IMAGE [command]`; image commands |
| 2 | [Container lifecycle](02-container-lifecycle.md) | created → running → exited → removed; signals and restart policies |
| 3 | [Inspect, logs, copy, clean up](03-inspect-logs-copy-cleanup.md) | Find out what a container is doing, and free disk space safely |
| 4 | [Running commands inside](04-running-commands-inside-a-container.md) | `run` for a new container, `exec` for a running one |

## Cheat sheet

```bash
# no-run  (templates)
# --- images
docker pull nginx:1.29-alpine
docker image ls
docker build -t yourname/app:1.0 .
docker tag yourname/app:1.0 yourname/app:stable
docker history yourname/app:1.0
docker push yourname/app:1.0
docker image rm yourname/app:1.0
docker save -o app.tar yourname/app:1.0 && docker load -i app.tar

# --- run
docker run -d --name api -p 8080:3000 -e NODE_ENV=production --restart unless-stopped yourname/app:1.0
docker run --rm -it alpine:3.22 sh
docker run --rm -v "$PWD":/app -w /app node:22-alpine npm test

# --- lifecycle
docker ps -a
docker stop api
docker start api
docker restart api
docker rm -f api

# --- look inside
docker logs -f --tail 100 api
docker inspect -f '{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}' api
docker stats --no-stream
docker top api
docker port api
docker diff api
docker cp api:/app/report.json .

# --- run commands in it
docker exec -it api sh
docker exec -u root api id
docker exec -i db psql -U app < seed.sql
docker exec api sh -c 'ls /app | wc -l'

# --- clean up
docker system df
docker container prune
docker image prune
docker system prune
```

## Which one when

| You want to | Use | Not |
|---|---|---|
| Start a new container | `run` | `start` |
| Start a stopped one again | `start` | `run` |
| A shell in a running container | `exec -it … sh` | `attach`, `run` |
| Read output | `logs -f` | `attach` |
| Stop it politely | `stop` | `kill` |
| Change ports or variables | Remove, then `run` again | – |
| Move an **image** as a file | `save` / `load` | `export` |
| Get a **container's** files as a tar | `export` or `cp` | `save` |
| Change what every container has | Dockerfile + `build` | `exec`, `commit` |

## Restart policies

| Policy | Crash | You stopped it, daemon restarts |
|---|---|---|
| `no` | Down | Down |
| `on-failure:3` | Up to 3 tries | Down |
| `always` | Restart | **Starts again** |
| `unless-stopped` | Restart | Down |

## Traps to remember

- Options go **before** the image name; what follows it is the container's command.
- `-p` is `HOST:CONTAINER`.
- `docker ps` hides stopped containers. Use `-a`.
- `docker stop` = SIGTERM, 10 seconds, then SIGKILL. An app that ignores SIGTERM ends with 137.
- PID 1 without a signal handler ignores SIGTERM. Add `--init` or handle the signal.
- `exec` has no shell: `&&`, `|` and `$VAR` need `sh -c '…'`, with **single** quotes.
- `-it` in CI fails. Use `-i` only, or nothing.
- Alpine has `sh`, not `bash`.
- Ctrl+C in `attach` stops the container. Detach with Ctrl+P, Ctrl+Q.
- Changes made with `exec` or `cp` are gone when the container is removed.
- `docker volume prune -a` and `system prune -a --volumes` can delete data.

### One line to remember

**`run` makes a new container, `start` wakes an old one, `exec` goes inside a running one, and everything ends when PID 1 ends.**

## Practice questions

<details><summary>1. `docker run -d alpine:3.22` prints an id, but `docker ps` is empty. Why?</summary>

The default command is a shell. Without a terminal it has no input, so it ends at once, and the container with it. `docker ps -a` shows it as `Exited (0)`.
</details>

<details><summary>2. What is wrong with `docker run nginx:1.29-alpine -p 8080:80`?</summary>

`-p` is after the image name, so it is passed to the container as arguments and no port is published. Options go before the image.
</details>

<details><summary>3. `docker stop` always takes 10 seconds for your Node app. Name two likely causes.</summary>

(1) The app runs as PID 1 and has no SIGTERM handler. (2) It was started through a shell or `npm start`, so the signal does not reach Node. Fix: `CMD ["node","server.js"]`, handle SIGTERM, or use `--init`.
</details>

<details><summary>4. What is the difference between `docker exec api echo $HOME` and `docker exec api sh -c 'echo $HOME'`?</summary>

In the first, your own shell replaces `$HOME` before Docker runs. In the second, the shell in the container replaces it.
</details>

<details><summary>5. A container crashed. In which order do you look?</summary>

`docker ps -a` (exit code), `docker logs NAME`, `docker inspect` (OOMKilled, command, mounts), then start the same image with `--entrypoint sh` to test by hand.
</details>

<details><summary>6. How do you add an environment variable to a running container?</summary>

You cannot. Create a new container with `-e NAME=value`. `docker exec -e` sets it only for that one extra command.
</details>

<details><summary>7. `docker image rm app:1.0` says the image is in use, but nothing is running. Why?</summary>

A **stopped** container still uses it. Find it with `docker ps -a --filter ancestor=app:1.0`, remove it, then remove the image.
</details>

<details><summary>8. How do you debug a container whose image has no shell?</summary>

Start a helper that shares its namespaces: `docker run --rm -it --pid container:NAME --network container:NAME busybox:1.37 sh`.
</details>

---
[Section overview](README.md) · Next section: [Dockerfile and images](../03-dockerfile-and-images/README.md)

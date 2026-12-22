# Inspect, logs, stats, copy and clean up

> Part of **Docker commands** (GeeksforGeeks Docker tutorial, section 2). Notes are in my own words.

These are the commands you use when something is running and you want to know **what it is doing**.

## Set up two containers

```bash
docker run -d --name look-web --label app=look -p 8045:80 -m 64m nginx:1.29-alpine > /dev/null
docker run --name look-done --label app=look alpine:3.22 sh -c 'echo to-stdout; echo to-stderr >&2; exit 2' || true
curl -s -o /dev/null --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8045/
curl -s -o /dev/null http://localhost:8045/missing
```

## `docker ps`: list containers

```bash
echo "running only:"; docker ps    --filter label=app=look --format '{{.Names}}'
echo "all:";          docker ps -a --filter label=app=look --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

```text
running only:
look-web
all:
NAMES       STATUS                              PORTS
look-done   Exited (2) Less than a second ago
look-web    Up Less than a second               0.0.0.0:8045->80/tcp, [::]:8045->80/tcp
```

| Option | Meaning |
|---|---|
| `-a` | Also stopped containers |
| `-q` | Ids only |
| `-l` | The latest created container |
| `-s` | Show disk size |
| `--filter` | `status=exited`, `name=web`, `label=app=look`, `ancestor=nginx:1.29-alpine`, `health=unhealthy` |
| `--format` | Choose columns, or `json` |

**A container that is "missing" is usually just stopped.** Look with `-a`.

## `docker logs`: what the app printed

Docker collects what the main process writes to **stdout** and **stderr**. It keeps logs of stopped containers too.

```bash
docker logs look-done
echo "--- only stdout:"
docker logs look-done 2>/dev/null
echo "--- last 2 lines of nginx:"
docker logs --tail 2 look-web 2>&1 | cut -c1-110
```

```text
to-stderr
to-stdout
--- only stdout:
to-stdout
--- last 2 lines of nginx:
2026/12/22 11:10:51 [error] 31#31: *2 open() "/usr/share/nginx/html/missing" failed (2: No such file or direct
172.17.0.1 - - [22/Dec/2026:11:10:51 +0000] "GET /missing HTTP/1.1" 404 153 "-" "curl/8.14.1" "-"
```

| Option | Meaning |
|---|---|
| `-f` | Follow new lines (Ctrl+C stops watching, not the container) |
| `--tail 100` | Only the last 100 lines |
| `--since 10m`, `--until` | A time window |
| `-t` | Add timestamps |

If your app writes to a file inside the container, `docker logs` shows nothing. Log to stdout. The nginx image does this with links: `/var/log/nginx/access.log` points to `/dev/stdout`.

To search errors too, join the streams: `docker logs api 2>&1 | grep -i error`.

## `docker inspect`: every detail

`inspect` prints a long JSON. Use `-f` (a Go template) to take one value.

```bash
docker inspect -f 'image:   {{.Config.Image}}
status:  {{.State.Status}}
command: {{json .Config.Cmd}}
memory:  {{.HostConfig.Memory}} bytes
restart: {{.HostConfig.RestartPolicy.Name}}' look-web

docker inspect -f 'exit={{.State.ExitCode}} oom={{.State.OOMKilled}}' look-done
```

```text
image:   nginx:1.29-alpine
status:  running
command: ["nginx","-g","daemon off;"]
memory:  67108864 bytes
restart: no
exit=2 oom=false
```

Handy templates:

| You want | Template |
|---|---|
| IP address on each network | `{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}` |
| Mounts | `{{json .Mounts}}` |
| Environment | `{{json .Config.Env}}` |
| Health | `{{.State.Health.Status}}` (only with a health check) |

Environment variables are visible here to anyone who can use Docker, so they are not a safe place for secrets.

## `stats`, `top`, `port`

```bash
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.PIDs}}' look-web
docker port look-web
docker top look-web -o pid,args | head -2
```

```text
NAME       CPU %     MEM USAGE / LIMIT   PIDS
look-web   0.00%     3.898MiB / 64MiB    4
80/tcp -> 0.0.0.0:8045
80/tcp -> [::]:8045
PID                 COMMAND
6809                nginx: master process nginx -g daemon off;
```

- `stats` is live by default, like `top` in Linux. `--no-stream` prints once.
- `port` shows the published ports. `[::]` is IPv6.
- `top` shows processes without needing `ps` in the image.

`docker events` streams what the daemon does (start, die, oom, health changes). Keep it open in a second terminal while you debug.

## `docker cp`: copy files

It works in both directions, and also with **stopped** containers.

```bash
echo '<h1>copied in</h1>' > index.html
docker cp index.html look-web:/usr/share/nginx/html/index.html
curl -s http://localhost:8045/

docker cp look-web:/etc/nginx/nginx.conf ./nginx.conf
wc -l nginx.conf
```

```text
<h1>copied in</h1>
      32 nginx.conf
```

Good for taking out a report or a crash dump. It is **not** a way to deploy: the change is gone with the container. Use `COPY` in the Dockerfile, or a mount.

## `diff`, `commit`, `export`

```bash
docker diff look-web | grep html
docker commit -m "changed page" look-web look-snapshot:1 > /dev/null
docker run --rm look-snapshot:1 cat /usr/share/nginx/html/index.html
docker export look-web | tar -t | grep -c '^etc/nginx/'
```

```text
C /usr/share/nginx/html
C /usr/share/nginx/html/index.html
<h1>copied in</h1>
10
```

- `commit` makes an image from a container. It is useful to keep a broken container for study. Do not build real images like this: nobody can see or repeat the steps. Use a Dockerfile.
- `export` writes the container's file system as a tar. Neither command includes data in **volumes**.

## Clean up disk space

See what uses space first:

```bash
docker system df | cut -c1-60
```

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          9         3         1.072GB   730.7MB (68%)
Containers      6         4         221.2kB   12.29kB (5%)
Local Volumes   0         0         0B        0B
Build Cache     31        0         74.2MB    228kB
```

(Your numbers will be different. "Reclaimable" is what no container uses.)

| Command | Removes | Risk |
|---|---|---|
| `docker rm name` | One stopped container | Its writable layer |
| `docker rm -v name` | Also its anonymous volumes | Data in those volumes |
| `docker container prune` | All stopped containers | Their logs and files |
| `docker image prune` | Dangling images (no tag) | Low |
| `docker image prune -a` | All images without a container | You must pull or build again |
| `docker builder prune` | Unused build cache | Next build is slower |
| `docker network prune` | Unused networks | Low |
| `docker volume prune` | Unused **anonymous** volumes | Data loss |
| `docker volume prune -a` | Unused named volumes too | **Data loss** |
| `docker system prune` | Stopped containers, unused networks, dangling images, unused build cache | Medium |
| `docker system prune -a --volumes` | The same, all unused images, and anonymous volumes | High |

```bash
# no-run (these act on everything on the machine, not only your project)
docker container prune
docker image prune -a --filter "until=168h"     # not used and older than 7 days
docker system prune
```

A safer way is to remove by **label** or name, so you touch only your own things:

```bash
docker ps -aq --filter label=app=look | xargs docker rm -f
docker image rm look-snapshot:1 > /dev/null
docker ps -aq --filter label=app=look | wc -l
```

```text
40c5ad83d577
e19eddafcafe
       0
```

## Common mistakes

- **Debugging with `docker ps` only.** The crashed container is in `docker ps -a`, and its reason is in `docker logs`.
- **Using `--rm` while debugging a crash.** The container and its logs are deleted at once. Leave `--rm` out until it works.
- **Running `docker system prune -a --volumes` to "fix" something.** You may delete data. Check `docker system df` first.
- **Letting logs grow forever.** The default `json-file` driver has no size limit. Set `max-size` (see [installation](../01-introduction/02-installing-docker.md)).

---
← [Container lifecycle](02-container-lifecycle.md) | [Section overview](README.md) · [Quick view](notes.md) | [Running commands inside a container](04-running-commands-inside-a-container.md) →

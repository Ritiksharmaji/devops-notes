# Docker commands: the map and image commands

> Part of **Docker commands** (GeeksforGeeks Docker tutorial, section 2). Notes are in my own words.

## How a command is built

```text
docker  container  run   -d --name web   nginx:1.29-alpine   nginx -g 'daemon off;'
        (object)   (verb) (options)       (image)             (command, optional)
```

**Order matters.** Options go **before** the image name. Everything after the image name is the command for the container.

Docker first had short commands (`docker ps`). Later, commands were grouped by object (`docker container ls`). **Both forms work** and do the same thing.

| Short form | Grouped form | What it does |
|---|---|---|
| `docker run` | `docker container run` | Create and start a container |
| `docker ps` | `docker container ls` | List containers |
| `docker rm` | `docker container rm` | Remove containers |
| `docker exec` | `docker container exec` | Run a command in a container |
| `docker images` | `docker image ls` | List images |
| `docker rmi` | `docker image rm` | Remove images |
| `docker pull` / `push` | `docker image pull` / `push` | Download / upload an image |
| `docker build` | `docker buildx build` | Build an image |

The grouped form is easy to explore: `docker container --help` shows every verb for containers. For one command use `docker run --help`.

## The whole map

| Group | Commands | Where in these notes |
|---|---|---|
| Images | `pull`, `images`, `build`, `tag`, `history`, `push`, `save`, `load`, `rmi` | This page and [section 03](../03-dockerfile-and-images/README.md) |
| Container life | `run`, `create`, `start`, `stop`, `restart`, `kill`, `pause`, `wait`, `rm` | [Container lifecycle](02-container-lifecycle.md) |
| Look inside | `ps`, `logs`, `inspect`, `stats`, `top`, `port`, `diff`, `events` | [Inspect, logs, copy, clean up](03-inspect-logs-copy-cleanup.md) |
| Files | `cp`, `export`, `commit` | [Inspect, logs, copy, clean up](03-inspect-logs-copy-cleanup.md) |
| Run in a container | `exec`, `attach` | [Running commands inside a container](04-running-commands-inside-a-container.md) |
| Registry | `login`, `logout`, `search`, `push`, `pull` | [Section 04](../04-docker-hub/README.md) |
| Many containers | `docker compose …` | [Section 05](../05-docker-compose/README.md) |
| Networks | `docker network …` | [Section 07](../07-networking/README.md) |
| Volumes | `docker volume …` | [Section 09](../09-docker-volumes/README.md) |
| System | `version`, `info`, `system df`, `system prune`, `context` | [Inspect, logs, copy, clean up](03-inspect-logs-copy-cleanup.md) |

## Reading an image name

```text
registry.example.com:5000 / team/shop-api : 1.4.0  @sha256:…
        registry             repository     tag      digest
```

| You write | Docker uses |
|---|---|
| `nginx` | `docker.io/library/nginx:latest` |
| `nginx:1.29-alpine` | `docker.io/library/nginx:1.29-alpine` |
| `yourname/app:1.0` | `docker.io/yourname/app:1.0` |

No tag means the tag called `latest`. It does **not** mean "newest", it is only the default name.

## Pull and list images

```bash
docker pull -q alpine:3.22
docker image ls alpine
docker image ls --filter reference='nginx:*' --format '{{.Repository}}:{{.Tag}}'
docker image ls -q alpine:3.22
```

```text
docker.io/library/alpine:3.22
IMAGE         ID             DISK USAGE   CONTENT SIZE   EXTRA
alpine:3.22   49340b346798       13.4MB         4.22MB   U
nginx:1.29-alpine
49340b346798
```

Useful options for `docker image ls`: `-q` (ids only, for scripts), `--filter`, `--format`, `--digests`, and `--tree` (shows platforms).

## Build, tag, history

A tiny image to practise with:

```dockerfile
# file: Dockerfile
FROM alpine:3.22
LABEL org.opencontainers.image.title="cmd-demo"
RUN echo "hello from the image" > /hello.txt
CMD ["cat", "/hello.txt"]
```

```bash
docker build -q -t cmd-demo:1.0 .
docker run --rm cmd-demo:1.0
```

```text
sha256:d1839a317c5d…
hello from the image
```

`-t` sets the name and tag. The final `.` is the **build context**: the folder whose files the build may use.

A **tag** is only a second name for the same image. No data is copied, and both names have the same id:

```bash
docker tag cmd-demo:1.0 cmd-demo:stable
docker image inspect -f '{{.Id}}' cmd-demo:1.0 cmd-demo:stable | uniq | wc -l
```

```text
1
```

One unique id for two names. `docker history` shows the layers, newest first:

```bash
docker history --format '{{.Size}}\t{{.CreatedBy}}' cmd-demo:1.0
```

```text
0B      CMD ["cat" "/hello.txt"]
8.19kB  RUN /bin/sh -c echo "hello from the image" >…
0B      LABEL org.opencontainers.image.title=cmd-demo
0B      CMD ["/bin/sh"]
9.2MB   ADD alpine-minirootfs-3.22.8-aarch64.tar.gz …
```

Instructions such as `CMD` and `LABEL` only change settings, so they take 0 bytes. Anyone with the image can read this list: **never put a secret in a Dockerfile**.

To read the settings of an image:

```bash
docker image inspect -f 'cmd={{json .Config.Cmd}} os={{.Os}} labels={{json .Config.Labels}}' cmd-demo:1.0
```

```text
cmd=["cat","/hello.txt"] os=linux labels={"org.opencontainers.image.title":"cmd-demo"}
```

## Move an image without a registry

`save` writes an image to a tar file and `load` reads it back. This helps for a server with no internet.

```bash
docker save -o cmd-demo.tar cmd-demo:1.0
docker image rm cmd-demo:1.0 cmd-demo:stable
docker load -i cmd-demo.tar
docker run --rm cmd-demo:1.0
```

```text
Untagged: cmd-demo:1.0
Untagged: cmd-demo:stable
Deleted: sha256:d1839a317c5d…
Loaded image: cmd-demo:1.0
hello from the image
```

Do not mix these pairs up:

| Pair | Works on | Keeps layers and settings? |
|---|---|---|
| `save` / `load` | An **image** | Yes |
| `export` / `import` | A **container's** file system | No: one flat layer, no `CMD`, `ENV` and so on |

## Remove images

```bash
docker run --name cmd-old cmd-demo:1.0
docker image rm cmd-demo:1.0 || true        # refused: a container still uses it
docker rm cmd-old
docker image rm cmd-demo:1.0
```

```text
hello from the image
Error response from daemon: conflict: unable to delete cmd-demo:1.0 (must be forced) - container d6a0c109a44e is using its referenced image d1839a317c5d
cmd-old
Untagged: cmd-demo:1.0
Deleted: sha256:d1839a317c5d…
```

- An image used by any container, **even a stopped one**, is not removed. Remove the container first.
- If an image has several tags, `rmi` only removes the tag ("Untagged"). The data goes with the last tag.
- A **dangling** image has no tag, usually because you rebuilt with the same tag. It shows as `<none>`. `docker image prune` removes these.

## Registry commands

```bash
# no-run (needs an account)
docker login
docker tag cmd-demo:1.0 yourname/cmd-demo:1.0
docker push yourname/cmd-demo:1.0
docker search nginx --limit 5
docker logout
```

Details are in [Docker Hub](../04-docker-hub/README.md).

## Common mistakes

- **Option after the image name.** In `docker run nginx -d`, the `-d` goes to the container as its command. Write `docker run -d nginx`.
- **Port order.** It is `-p HOST:CONTAINER`.
- **Forgetting the dot** in `docker build -t app .`.
- **`docker rmi -f` as a habit.** Remove the container that uses the image instead.
- **Using `latest` in production.** You cannot tell which version is running. Use a version tag.

---
[Section overview](README.md) · [Quick view](notes.md) | [Container lifecycle](02-container-lifecycle.md) →

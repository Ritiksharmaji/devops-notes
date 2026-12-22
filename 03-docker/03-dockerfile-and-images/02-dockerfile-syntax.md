# Dockerfile syntax

> Part of **Dockerfile and Images** (GeeksforGeeks Docker tutorial, section 3). Notes are in my own words.

## Basic rules

```text
INSTRUCTION arguments
```

- Steps run **top to bottom**.
- Instructions are not case-sensitive, but everyone writes them in **CAPITALS**.
- A line starting with `#` is a comment. A `#` later in the line is not a comment, it is part of the argument.
- `\` at the end of a line continues it on the next line.
- The first instruction must be `FROM`. Only comments, parser directives and `ARG` may come before it.
- A **parser directive** is a special comment at the very top. `# syntax=docker/dockerfile:1` picks the version of the Dockerfile language.

## All common instructions

| Instruction | What it does | When it acts |
|---|---|---|
| `FROM` | Picks the base image, starts a new stage | Build |
| `WORKDIR` | Sets the current folder, creates it if missing | Build and run |
| `COPY` | Copies files from the context, another stage or an image | Build |
| `ADD` | Like `COPY`, and also unpacks local tar files and downloads URLs or Git repos | Build |
| `RUN` | Runs a command and saves the file changes as a layer | Build |
| `ARG` | A variable for the build only | Build |
| `ENV` | An environment variable, kept in the image | Build and run |
| `USER` | The user for later `RUN` steps and for the container | Build and run |
| `EXPOSE` | Documents the port the app listens on | Information |
| `VOLUME` | Marks a folder that gets a volume | Run |
| `LABEL` | Adds metadata such as a version or source URL | Information |
| `HEALTHCHECK` | A command that tests if the app is healthy | Run |
| `ENTRYPOINT` | The main program of the container | Run |
| `CMD` | The default command, or default arguments | Run |
| `STOPSIGNAL` | The signal `docker stop` sends (default `SIGTERM`) | Run |
| `SHELL` | Changes the shell used by the shell form | Build and run |
| `ONBUILD` | A step that runs later, when another image uses this one as its base | Child build |
| `MAINTAINER` | **Deprecated.** Use `LABEL org.opencontainers.image.authors=...` | - |

## FROM

```dockerfile
# image and tag
FROM node:22-alpine
# the same, with a name for this stage (multi-stage builds)
FROM node:22-alpine AS build
# an empty image, for a single static binary
FROM scratch
```

## WORKDIR

Use `WORKDIR /app`, not `RUN cd /app`. Each `RUN` starts a new shell, so a `cd` is forgotten in the next step.

## COPY vs ADD

| | `COPY` | `ADD` |
|---|---|---|
| Files from the context | Yes | Yes |
| From another stage (`--from=build`) | Yes | No |
| Unpacks a local `.tar.gz` | No | Yes, automatically |
| Downloads a URL or Git repo | No | Yes (a remote tar is **not** unpacked by default) |
| Use it for | Almost everything | A local tar, or a download with `--checksum` |

**Rule: use `COPY` unless you need the extra power of `ADD`.** Useful flags for both: `--chown=user:group` and `--chmod=755`.

```dockerfile
# file: copyadd.Dockerfile
FROM alpine:3.22
WORKDIR /demo
COPY site.tar.gz ./copied/
ADD  site.tar.gz ./added/
CMD ["find", ".", "-type", "f"]
```

```bash
echo "<h1>hi</h1>" > index.html
COPYFILE_DISABLE=1 tar -czf site.tar.gz index.html
docker build -q -f copyadd.Dockerfile -t df-copyadd .
docker run --rm df-copyadd
```

```text
./added/index.html
./copied/site.tar.gz
```

`ADD` unpacked the archive, `COPY` did not. (`COPYFILE_DISABLE=1` only stops macOS from adding its hidden `._` files. Linux ignores it.)

A trailing `/` matters: `COPY a.txt /data/` puts the file inside a folder, but `COPY a.txt /data` makes a file called `data` (if no such folder exists). And `COPY src /app` copies what is **inside** `src`, not the folder itself.

## RUN

`RUN` executes a command at build time. Join steps that belong together, so that cleaning up happens in the same layer:

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
```

A **here-document** is a cleaner way to write several lines. Add `set -e`, or only the last command decides if the step failed:

```dockerfile
RUN <<EOT
set -e
apk add --no-cache curl
mkdir -p /app/logs
EOT
```

## ARG vs ENV

| | `ARG` | `ENV` |
|---|---|---|
| Exists during the build | Yes | Yes |
| Exists in the container | **No** | **Yes** |
| Set from outside | `docker build --build-arg` | `docker run -e` |
| Typical use | Base version, build number | `NODE_ENV`, `PORT` |

```dockerfile
# file: args.Dockerfile
ARG ALPINE_VERSION=3.22
FROM alpine:${ALPINE_VERSION}
ARG APP_VERSION=dev
ENV APP_MODE=production
ENV RELEASE=$APP_VERSION
RUN echo "building $APP_VERSION" > /build.txt
CMD ["sh", "-c", "cat /build.txt; echo \"ARG=[$APP_VERSION] ENV=[$APP_MODE] RELEASE=[$RELEASE]\""]
```

```bash
docker build -q -f args.Dockerfile --build-arg APP_VERSION=1.4 -t df-args .
docker run --rm df-args
docker run --rm -e APP_MODE=test df-args
```

```text
building 1.4
ARG=[] ENV=[production] RELEASE=[1.4]
building 1.4
ARG=[] ENV=[test] RELEASE=[1.4]
```

What to notice:

- `APP_VERSION` was there during the build, but is empty in the container.
- To keep an `ARG` value, copy it into an `ENV`, as `RELEASE` does.
- An `ARG` written **before** `FROM` works only in `FROM` lines. To use it inside a stage, write `ARG ALPINE_VERSION` again after `FROM`.
- **Neither is safe for secrets.** `ENV` is visible in `docker inspect`, and `ARG` values can show up in `docker history`. Use `RUN --mount=type=secret`.

## Shell form vs exec form

`RUN`, `CMD` and `ENTRYPOINT` can be written in two ways:

| | Shell form | Exec form |
|---|---|---|
| Looks like | `CMD node server.js` | `CMD ["node", "server.js"]` |
| Really runs | `/bin/sh -c "node server.js"` | `node server.js` directly |
| Expands `$PORT`, `&&`, `\|` | Yes | No, no shell is there |
| Main process (PID 1) | Usually the shell | Your program |
| Gets `SIGTERM` from `docker stop` | Not safely | Yes |
| Best for | `RUN` | `CMD` and `ENTRYPOINT` |

The exec form is JSON, so use **double quotes**. With single quotes Docker treats the line as shell form.

See it for real. Both images run the same Node program, which stops politely when it gets `SIGTERM`:

```js
// file: app.js
process.on("SIGTERM", () => { console.log("SIGTERM received, closing"); process.exit(0); });
console.log("started as PID", process.pid);
setInterval(() => {}, 1000);
```

```dockerfile
# file: shell.Dockerfile
FROM node:22-alpine
COPY app.js .
CMD node app.js; echo "app ended"
```

```dockerfile
# file: exec.Dockerfile
FROM node:22-alpine
COPY app.js .
CMD ["node", "app.js"]
```

```bash
for form in shell exec; do
  docker build -q -f $form.Dockerfile -t df-$form . > /dev/null
  docker run -d --name df-$form-c df-$form > /dev/null
  until docker logs df-$form-c 2>&1 | grep -q started; do sleep 0.2; done
  docker stop -t 3 df-$form-c > /dev/null
  echo "== $form form, exit code $(docker inspect -f '{{.State.ExitCode}}' df-$form-c)"
  docker logs df-$form-c
done
```

```text
== shell form, exit code 137
started as PID 7
== exec form, exit code 0
started as PID 1
SIGTERM received, closing
```

In the shell form, `sh` was PID 1 and did not pass the signal on. Docker waited (3 seconds here, 10 by default) and then killed everything: exit code **137** = 128 + 9 (`SIGKILL`). In the exec form the app closed cleanly. If you need a start script, end it with `exec node app.js` so Node replaces the shell.

A surprise: a plain `CMD node app.js` on Alpine often works, because its small shell replaces itself with the last command. Do not depend on that; it changes with the shell and the command. The exec form is always right.

## CMD vs ENTRYPOINT

- **`ENTRYPOINT`** = the program that always runs.
- **`CMD`** = the default command, or the default arguments for the entrypoint. Whatever you write after the image name in `docker run` **replaces** it.

```dockerfile
# file: greet.Dockerfile
FROM alpine:3.22
ENTRYPOINT ["echo", "Hello"]
CMD ["world"]
```

```bash
docker build -q -f greet.Dockerfile -t df-greet . > /dev/null
docker run --rm df-greet
docker run --rm df-greet Docker
docker run --rm --entrypoint date df-greet +%Y > /dev/null && echo "entrypoint replaced"
```

```text
Hello world
Hello Docker
entrypoint replaced
```

| Dockerfile has | `docker run img` runs | `docker run img X` runs |
|---|---|---|
| `CMD ["a","b"]` | `a b` | `X` |
| `ENTRYPOINT ["e"]` | `e` | `e X` |
| `ENTRYPOINT ["e"]` + `CMD ["a"]` | `e a` | `e X` |
| `ENTRYPOINT e` (shell form) + `CMD` | `sh -c "e"` | `sh -c "e"`, both `CMD` and `X` are ignored |

**Which one?** For a web app, `CMD` alone is enough and makes debugging easy (`docker run -it img sh`). For an image that acts like a tool, use `ENTRYPOINT` + `CMD`. Only the **last** `CMD` and the last `ENTRYPOINT` in a file count.

## EXPOSE, USER, VOLUME, LABEL, HEALTHCHECK

```dockerfile
# file: rest.Dockerfile
FROM node:22-alpine
LABEL org.opencontainers.image.title="df-rest" \
      org.opencontainers.image.version="1.0"
WORKDIR /app
COPY --chown=node:node app.js .
USER node
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD node -e "process.exit(0)"
CMD ["node", "app.js"]
```

```bash
docker build -q -f rest.Dockerfile -t df-rest . > /dev/null
docker image inspect df-rest --format 'user={{.Config.User}} ports={{json .Config.ExposedPorts}} title={{index .Config.Labels "org.opencontainers.image.title"}}'
docker run --rm df-rest id -un
```

```text
user=node ports={"3000/tcp":{}} title=df-rest
node
```

- **`EXPOSE` does not open a port.** It is documentation. You still need `docker run -p 8080:3000`. (`-P` publishes every exposed port on random host ports.)
- **`USER`**: without it the app runs as root. The Node image already has a user called `node`. On plain Alpine, create one: `RUN adduser -D app`.
- **`HEALTHCHECK`**: exit code 0 is healthy, 1 is unhealthy. A real check would call `/health`. Docker only **marks** the container; plain Docker does not restart an unhealthy one. Kubernetes ignores this instruction and uses its own probes.
- **`VOLUME /data`** creates an **anonymous volume** for every container. Most app images should skip it and let the person running the container choose with `-v`.

## Common mistakes

- `RUN cd /app` and expecting the next line to be there. Use `WORKDIR`.
- `CMD ['node', 'app.js']` with single quotes: not JSON, so it becomes shell form and breaks.
- `CMD ["echo", "$HOME"]` prints `$HOME`, because no shell expands it.
- Starting the server with `RUN npm start`: the build hangs. It must be `CMD`.
- Two `CMD` lines, hoping both run. Only the last one does.
- `apt-get update` in one `RUN` and `apt-get install` in another: the cached package list gets old and installs fail.

## Clean up

```bash
docker rm df-shell-c df-exec-c
docker image rm df-copyadd df-args df-shell df-exec df-greet df-rest
```

---
← [What is a Dockerfile?](01-what-is-a-dockerfile.md) | [Section overview](README.md) · [Quick view](notes.md) | [What is a Docker image?](03-what-is-a-docker-image.md) →

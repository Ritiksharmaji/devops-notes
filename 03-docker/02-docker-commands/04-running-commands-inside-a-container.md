# Running commands inside a container

> Part of **Docker commands** (GeeksforGeeks Docker tutorial, section 2). Notes are in my own words.

## Four ways

| Way | Which container | New process? | Use it for |
|---|---|---|---|
| `docker run IMAGE cmd` | A **new** one | It becomes PID 1 | One-off tasks, trying an image |
| `docker exec NAME cmd` | A **running** one | Yes, next to PID 1 | Debugging, admin tasks, migrations |
| `docker attach NAME` | A **running** one | No, connects to PID 1 | Seeing or typing into the main process |
| `RUN cmd` in a Dockerfile | A build step | Only during the build | Installing things into the image |

**Short rule:** new container → `run`. Already running → `exec`. `attach` is rare.

## `docker run`: a command in a new container

The words after the image name replace the image's default command (`CMD`).

```bash
docker run --rm node:22-alpine node -p '"Node " + process.versions.node.split(".")[0]'
echo 'console.log(6 * 7)' | docker run --rm -i node:22-alpine node -
```

```text
Node 22
42
```

The second line uses `-i` so the container can read **stdin** through the pipe.

Use your current folder without installing the tool on your machine:

```bash
echo '{"name":"demo","version":"2.1.0"}' > package.json
docker run --rm -v "$PWD":/app -w /app node:22-alpine node -p 'require("./package.json").version'
```

```text
2.1.0
```

If the image has an **ENTRYPOINT**, your words become its arguments instead. Replace it with `--entrypoint`, and note that the arguments go after the image name:

```bash
docker run --rm --entrypoint nginx nginx:1.29-alpine -v
```

```text
nginx version: nginx/1.29.8
```

## `docker exec`: a command in a running container

```bash
docker run -d --name execdemo -e APP_ENV=dev nginx:1.29-alpine > /dev/null
docker exec execdemo nginx -t
docker exec execdemo ls /etc/nginx/conf.d
```

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
default.conf
```

For an interactive shell, add `-it`:

```bash
# no-run (interactive)
docker exec -it execdemo sh      # type exit to leave; the container keeps running
```

| Option | Meaning |
|---|---|
| `-i` | Keep stdin open |
| `-t` | Give a terminal (prompt, colours, Ctrl+C) |
| `-d` | Run in the background |
| `-u` | User, for example `-u root` or `-u 1000:1000` |
| `-e`, `--env-file` | Extra environment variables for this command only |
| `-w` | Working folder |

**`-i` and `-t` are two things.** Use `-it` when a person types. Use only `-i` in scripts and pipes. With `-t` in a CI job you get `cannot attach stdin to a TTY-enabled container because stdin is not a terminal` (older versions said `the input device is not a TTY`).

```bash
# good: stdin through a pipe, no -t
echo 'echo "script ran as $(whoami)"' | docker exec -i execdemo sh
```

```text
script ran as root
```

A daily example is loading a SQL file: `docker exec -i db psql -U app < seed.sql`.

## Several commands, pipes and variables

`exec` starts **one program**. It does not start a shell, so `&&`, `|`, `>` and `$VAR` need `sh -c`. The quotes decide **who** replaces the variable:

```bash
export APP_ENV=laptop
docker exec execdemo sh -c 'echo "single quotes: $APP_ENV"'      # the container's value
docker exec execdemo sh -c "echo \"double quotes: $APP_ENV\""    # your computer's value
docker exec execdemo echo 'no shell: $APP_ENV'                   # nobody replaces it
docker exec execdemo sh -c 'cd /etc/nginx && ls | grep conf | wc -l'
```

```text
single quotes: dev
double quotes: laptop
no shell: $APP_ENV
3
```

This is also a trap: in `docker exec execdemo ls /etc > list.txt`, the file is written on **your computer**, because your own shell handles `>`.

## Users

By default `exec` uses the user of the container (`USER` in the image, or `run -u`). If none is set, it is **root**.

```bash
docker exec execdemo id -un
docker exec -u nginx execdemo id -un
docker exec -u nginx execdemo touch /etc/test || true
docker run --rm -u 1000:1000 node:22-alpine id
```

```text
root
nginx
touch: /etc/test: Permission denied
uid=1000(node) gid=1000(node) groups=1000(node)
```

If an image runs as a normal user and you need root for a moment, use `docker exec -u root`. Do not install tools in production containers this way: the change disappears and nobody knows about it.

## Environment variables

`-e` on `exec` affects only that one command:

```bash
docker exec -e APP_ENV=test execdemo printenv APP_ENV
docker exec execdemo printenv APP_ENV
```

```text
test
dev
```

You cannot change the environment of a process that is already running. Create a new container with new values.

A Dockerfile `ENV` or `run -e` value is seen by every `exec`. A value that an **entrypoint script** exports is seen only by that script and its children, not by `exec`.

## Which shell?

| Image type | Shell |
|---|---|
| Alpine, BusyBox | `sh` only |
| Debian, Ubuntu based | `bash` and `sh` |
| Distroless, `scratch` | None |

```bash
docker exec execdemo bash || echo "exit code $?"
```

```text
OCI runtime exec failed: exec failed: unable to start container process: exec: "bash": executable file not found in $PATH
exit code 127
```

`sh` works almost everywhere, so try it first. For an image with **no shell**, start a helper container that shares the target's process and network namespaces:

```bash
docker run --rm --pid container:execdemo --network container:execdemo busybox:1.37 \
  sh -c 'ps | grep "nginx: master" | grep -v grep; wget -qO- http://127.0.0.1 | grep "<title>"'
```

```text
    1 root      0:00 nginx: master process nginx -g daemon off;
<title>Welcome to nginx!</title>
```

`127.0.0.1` in the helper is the target container, because they share a network. Docker Desktop also has `docker debug` for this job.

## `docker attach`

`attach` connects your terminal to the **main process**: its output, its input and its signals.

- It shows only **new** output. Use `docker logs -f` to read logs, it is safer.
- **Ctrl+C goes to the main process** and normally stops the container.
- To leave without stopping it, press **Ctrl+P, then Ctrl+Q**. This works only if the container was started with `-it`.

```bash
# no-run (interactive)
docker run -dit --name attachdemo alpine:3.22 sh
docker attach attachdemo         # Ctrl+P Ctrl+Q to detach, "exit" stops the container
docker rm -f attachdemo
```

| Question | `exec` | `attach` |
|---|---|---|
| New process? | Yes | No |
| What happens on `exit`? | Only your shell ends | PID 1 ends, the container stops |
| Several people at once? | Each has an own session | All share the same screen |

## `exec` is not `RUN`

`RUN` runs while the image is built, and its file changes are saved in the image. `exec` changes one container only. If every container needs `curl`, put it in the Dockerfile.

## `exec` needs a running container

```bash
docker stop execdemo > /dev/null
docker exec execdemo ls || true
```

```text
Error response from daemon: container 81454efc76cb… is not running
```

For a container that crashes at start, use one of these:

```bash
docker logs --tail 3 execdemo                                   # why did it stop?
docker cp execdemo:/etc/nginx/nginx.conf - | tar -t             # read files from a stopped container
docker run --rm --entrypoint sh nginx:1.29-alpine -c 'nginx -t' # same image, different start command
```

## Common mistakes

- **Using `run` when you mean `exec`.** `docker run -it api sh` opens a **new** container without the state of the one you want to check.
- **Typing `exec -it` in a CI script.** Drop `-t`.
- **Leaving `attach` with Ctrl+C.** This stops the service.
- **Fixing production with `exec`.** Change the image or the settings, then deploy again.

## Clean up

```bash
docker rm -f execdemo
```

---
← [Inspect, logs, copy, clean up](03-inspect-logs-copy-cleanup.md) | [Section overview](README.md) · [Quick view](notes.md)

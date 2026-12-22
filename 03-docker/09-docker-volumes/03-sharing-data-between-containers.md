# Sharing data between containers

> Part of **Docker Volumes** (GeeksforGeeks Docker tutorial, section 9). Notes are in my own words.

## The idea

Each container has its own file system, so it cannot see the files of another. To share files, mount **the same volume** in both. There is no other setup: the same name means the same data.

```text
 [ worker ]  -- writes --> ( volume: share-www ) <-- reads --  [ nginx ]
                              /out     =      /usr/share/nginx/html
```

The path may be **different** in each container. Only the volume name must be equal.

## Example: one container makes pages, another serves them

```bash
docker volume create share-www > /dev/null

docker run -d --name share-worker -v share-www:/out alpine:3.22 sh -c '
  n=0
  while true; do
    n=$((n+1))
    echo "report number $n" > /out/.new && mv /out/.new /out/index.html
    sleep 1
  done' > /dev/null

docker run -d --name share-web -p 8180:80 \
  -v share-www:/usr/share/nginx/html:ro nginx:1.29-alpine > /dev/null

until curl -sf http://localhost:8180 | grep -q 'report number'; do sleep 0.5; done
A=$(curl -s http://localhost:8180)
until [ "$(curl -s http://localhost:8180)" != "$A" ]; do sleep 0.5; done
echo "the page changed while nginx was running"
```

```text
the page changed while nginx was running
```

Three good habits are in this example:

- **One writer, many readers.** The web server mounts it with `:ro`.
- **Write to a temporary file, then `mv`.** A rename in the same folder happens in one step. A reader never sees a half-written file.
- **Changes show at once.** Nothing is copied, because both containers use the same folder on the host.

## Example: prepare data, then start the app

Often one container does a job **once**, and the app starts after it: download a model, run a build, unpack files. In Compose:

```yaml
# file: compose.yaml
name: share-init
services:
  prepare:
    image: alpine:3.22
    command: sh -c 'mkdir -p /shared/config && echo "region=eu" > /shared/config/app.conf'
    volumes:
      - shared:/shared
  app:
    image: alpine:3.22
    command: cat /shared/config/app.conf
    depends_on:
      prepare:
        condition: service_completed_successfully
    volumes:
      - shared:/shared:ro
volumes:
  shared:
```

```bash
docker compose up 2>&1 | grep region
docker compose ps -a --format '{{.Service}}: {{.State}}'
```

```text
app-1      | region=eu
app: exited
prepare: exited
```

`service_completed_successfully` makes `app` wait until `prepare` has ended with exit code 0. On Kubernetes the same idea is called an **init container**.

## The older way: `--volumes-from`

This flag takes over **all** mounts of another container, with the same paths:

```bash
docker run --rm --volumes-from share-worker alpine:3.22 ls /out
```

```text
index.html
```

The other container does not even need to run. Old guides build "data-only containers" on this: a container that exists only to hold volumes. Named volumes replaced them. Today `--volumes-from` is still handy for a quick look or a backup:

```bash
mkdir -p backups
docker run --rm --volumes-from share-worker:ro -v "$(pwd)/backups:/to" alpine:3.22 tar czf /to/out.tar.gz -C /out index.html
tar -tzf backups/out.tar.gz
```

```text
index.html
```

## Two writers: where it goes wrong

A volume is a shared folder. Docker does **no locking**. If two containers change the same file, they can destroy each other's work. This runs four containers that each add 1 to a counter 200 times:

```bash
docker volume create share-count > /dev/null
docker run --rm -v share-count:/c alpine:3.22 sh -c 'echo 0 > /c/n'
JOB='i=0; while [ $i -lt 200 ]; do v=$(cat /c/n); echo $((${v:-0}+1)) > /c/n; i=$((i+1)); done'
for k in 1 2 3 4; do docker run --rm -v share-count:/c alpine:3.22 sh -c "$JOB" & done; wait
N=$(docker run --rm -v share-count:/c alpine:3.22 cat /c/n)
[ "${N:-0}" -lt 800 ] && echo "expected 800, updates were lost" || echo "lucky run: $N"
```

```text
expected 800, updates were lost
```

Each container read the number, added 1, and wrote it back, but another one had written in between. With a lock (`flock`) that both sides respect, the result is right:

```bash
docker run --rm -v share-count:/c alpine:3.22 sh -c 'echo 0 > /c/n'
JOB='i=0; while [ $i -lt 200 ]; do flock /c/lock sh -c "echo \$((\$(cat /c/n)+1)) > /c/n"; i=$((i+1)); done'
for k in 1 2 3 4; do docker run --rm -v share-count:/c alpine:3.22 sh -c "$JOB" & done; wait
docker run --rm -v share-count:/c alpine:3.22 cat /c/n
```

```text
800
```

In a real project, do not build this yourself. Put shared **state** in a database, Redis or a queue: they are made for many writers. **Never let two database servers use the same volume.**

## Is a shared volume the right tool?

| You want to share | Use |
|-------------------|-----|
| Files that one makes and another reads | **A shared volume** |
| Records, counters, sessions | A database or Redis |
| Jobs and messages | A queue |
| Requests and answers | The [network](../07-networking/README.md): call the other service |
| Uploaded files, with many servers | Object storage (S3), or a network file system |
| Settings and passwords | Env variables, Compose `configs` and `secrets` |
| A fast channel on the same machine | A shared volume with a **Unix socket** in it |

And remember: a `local` volume is shared **only on one host**. Two containers on two servers that use the same volume name get two different volumes.

## Permissions when you share

Both containers see the same owner **numbers**. If the writer runs as ID 1000 and the reader as ID 101 (the nginx user), the reader needs at least "read for others".

```bash
docker run --rm -u 1000 -v share-count:/c alpine:3.22 sh -c 'echo x > /c/new' || true
docker run --rm -v share-count:/c alpine:3.22 chown 1000:1000 /c
docker run --rm -u 1000 -v share-count:/c alpine:3.22 sh -c 'umask 022; echo hello > /c/new'
docker run --rm -u 101 -v share-count:/c:ro alpine:3.22 cat /c/new
```

```text
sh: can't create /c/new: Permission denied
hello
```

See [permissions](02-mounting-a-volume.md#permissions-permission-denied) for the clean way to do this in a Dockerfile.

## Common mistakes

- **The names are not equal in Compose.** In two different projects, `data` becomes `a_data` and `b_data`. Use an `external` volume to share between projects.
- **The app starts before the data is ready.** Plain `depends_on` waits only for the start. Use a condition.
- **Everything mounted read-write.** Add `:ro` for the readers.
- **Sharing files where an API would be better.** Shared files tie two services together: both must agree on names and formats.

## Clean up

```bash
docker compose down -v > /dev/null 2>&1
docker rm -f share-worker share-web
docker volume rm share-www share-count > /dev/null
```

---
← [Mounting a volume in a container](02-mounting-a-volume.md) | [Section overview](README.md) · [Quick view](notes.md) | [Bind mounts](04-bind-mounts.md) →

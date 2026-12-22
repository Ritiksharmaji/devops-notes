# Docker Volumes — quick view

## Topics at a glance

| # | Topic | In one line |
|---|-------|-------------|
| 1 | [What is a Docker volume?](01-what-is-a-volume.md) | A folder managed by Docker that outlives the container |
| 2 | [Mounting a volume](02-mounting-a-volume.md) | `-v` or `--mount`, options, and permissions |
| 3 | [Sharing data between containers](03-sharing-data-between-containers.md) | The same volume name in both; one writer, many readers |
| 4 | [Bind mounts](04-bind-mounts.md) | Your own folder inside the container, great for development |
| 5 | [Volumes vs bind mounts](05-volumes-vs-bind-mounts.md) | The app's data in a volume, your files in a bind mount |

## How Docker reads `-v`

```text
-v shop:/data          named volume
-v ./shop:/data        bind mount (starts with ./ or /)
-v /data               anonymous volume
-v shop:/data:ro       read-only
```

## Cheat sheet

```bash
# no-run  (templates)
docker run -v VOL:/data IMAGE
docker run --mount type=volume,src=VOL,dst=/data IMAGE
docker run --mount type=volume,src=VOL,dst=/data,ro IMAGE
docker run --mount type=volume,src=VOL,dst=/data,volume-subpath=web IMAGE
docker run --mount type=volume,src=VOL,dst=/data,volume-nocopy IMAGE

docker run -v "$(pwd)/src:/app" IMAGE
docker run --mount type=bind,src="$(pwd)/src",dst=/app,ro IMAGE
docker run -u "$(id -u):$(id -g)" -v "$(pwd)/out:/out" IMAGE     # files belong to me

docker run --mount type=tmpfs,dst=/tmp,tmpfs-size=64m IMAGE
docker run --volumes-from OTHER IMAGE                            # all mounts of OTHER

docker inspect C --format '{{json .Mounts}}'                     # what is mounted?
```

```yaml
services:
  db:
    image: postgres:17-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data    # volume
      - ./init:/docker-entrypoint-initdb.d:ro   # bind mount
volumes:
  pgdata:
```

## Volume or bind mount?

| | Volume | Bind mount |
|---|--------|-----------|
| Managed by | Docker | You |
| Use for | Database, uploads, `node_modules` | Source code, config, reports |
| Empty source hides the image's files? | No, they are copied in | **Yes** |
| Missing source | Created | `-v` creates a folder, `--mount` gives an error |
| Works on every machine | Yes | Needs the same folder |
| Mac and Windows speed | Fast | Slower |
| Danger for the host | Low | Can change host files |

## Traps to remember

- **An empty volume is filled from the image, but only once.** A volume over your code folder keeps serving the old release.
- **A missing `./`** turns a bind mount into a named volume.
- **`-v` with a missing file** creates a **folder** with that name.
- **Mounts are fixed at creation.** `docker restart` does not change them.
- **PostgreSQL path:** `/var/lib/postgresql/data` up to 17, `/var/lib/postgresql` from 18.
- **Init scripts and `POSTGRES_PASSWORD`** count only when the volume is empty.
- **Permission denied:** create the folder in the Dockerfile, `chown` it, then `USER`.
- **Docker does no locking.** Two writers on one file lose data.
- **A local volume is only on one host.** It does not follow the container to another server.
- **Mounting `docker.sock` gives away the host**, also with `:ro`.

### One line to remember

> **Code in the image, data in a volume, and bind mounts for the files you edit.**

## Practice questions

1. What is the difference between a named and an anonymous volume?

<details><summary>Answer</summary>

You choose the name of a named volume, so the next container can use it again. An anonymous one has a random name, is not used again by a new container, and is deleted with `docker rm -v` or `--rm`.

</details>

2. You deploy a new image, but the website still shows the old pages. The folder with the pages is a volume. Why?

<details><summary>Answer</summary>

The volume was filled from the first image and is not empty now. So it hides the new files in the image. Do not put a volume over code; keep the pages in the image.

</details>

3. `docker run -v config:/etc/app myapp` shows an empty folder, but you have a folder `config` next to you. What is wrong?

<details><summary>Answer</summary>

Without `./` or an absolute path, `config` is the name of a volume. Write `-v ./config:/etc/app` or `-v "$(pwd)/config:/etc/app"`.

</details>

4. Your container runs as user `node` and cannot write to its volume. How do you fix it the right way?

<details><summary>Answer</summary>

In the Dockerfile: `RUN mkdir -p /data && chown node:node /data`, then `USER node`. A new empty volume takes over this owner. Repair an existing volume once with a root container and `chown`.

</details>

5. How do two containers share files, and what should you watch out for?

<details><summary>Answer</summary>

Mount the same volume in both. Let one write and mount it read-only in the others. Write to a temporary file and rename it. Docker does no locking, and a local volume works only on one host.

</details>

6. Why do people mount a volume on `/app/node_modules` in development?

<details><summary>Answer</summary>

The bind mount of the project hides the `node_modules` of the image. The extra volume on the deeper path keeps the Linux packages of the container visible, and it is faster on a Mac.

</details>

7. Which storage survives `docker rm`: writable layer, volume, bind mount, tmpfs?

<details><summary>Answer</summary>

Volume (named) and bind mount. The writable layer is deleted with the container, and tmpfs is already gone when it stops.

</details>

---
[Section overview](README.md)

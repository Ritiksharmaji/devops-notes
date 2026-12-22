# What is a Docker volume?

> Part of **Docker Volumes** (GeeksforGeeks Docker tutorial, section 9). Notes are in my own words.

## What it is and why it exists

A **volume** is a folder that **Docker creates and looks after**, outside of any container. You attach it to a path in a container. Whatever the app writes to that path lands in the volume.

A container is temporary, and a volume is not. So you can replace the container (new version, new settings) and keep the data:

```text
 before:   [ postgres 17.1 ] ---> volume "shop-db"
                 X deleted              |  still here
 after:    [ postgres 17.2 ] ---> volume "shop-db"
```

The other places where a container can keep files (writable layer, bind mount, tmpfs) are compared in [the storage overview](../06-engine-and-storage/01-docker-storage-overview.md). This section goes deep into volumes and bind mounts.

## Why a volume and not the container itself

| | Writable layer of the container | Volume |
|---|---|---|
| After `docker rm` | Gone | Still there |
| Speed | Slower (goes through layers) | Speed of the host disk |
| Shared with other containers | No | Yes |
| Easy to back up | No | Yes |
| Seen by `docker volume ls` | No | Yes |

## See the difference

A database is the best example. First, start PostgreSQL with a **named volume** and add a row:

```bash
start_db() {
  docker run -d --name vol-db -e POSTGRES_PASSWORD=demo-only \
    -v vol-pgdata:/var/lib/postgresql/data postgres:17-alpine > /dev/null
  for i in $(seq 60); do docker exec vol-db pg_isready -q -h 127.0.0.1 -U postgres && return; sleep 1; done
}
start_db
docker exec vol-db psql -q -U postgres -c "CREATE TABLE orders(item text); INSERT INTO orders VALUES ('tea');"

docker rm -f vol-db          # the container is destroyed
start_db                     # a completely new container
docker exec vol-db psql -U postgres -tAc 'SELECT item FROM orders'
```

```text
vol-db
tea
```

The first line is the name printed by `docker rm`. Then `tea`: the row lived in the volume, so the new container found it.

**The path matters.** The volume must be mounted where the app **really** writes. For PostgreSQL up to version 17 that is `/var/lib/postgresql/data`. From **version 18** on, the official image wants the volume at `/var/lib/postgresql`. The page of each image on Docker Hub tells you the path.

## Named and anonymous volumes

| | Named | Anonymous |
|---|-------|-----------|
| How you make it | `-v shop-db:/data` | `-v /data` (no name), or a `VOLUME` line in the image |
| Name | Yours | 64 random characters |
| Used again by the next container | Yes, with the same name | No, each container gets a new one |
| Deleted by `docker rm -v` or `--rm` | No | **Yes** |
| Good for | All real data | Scratch data |

Here is an anonymous one that you did not ask for. The PostgreSQL image contains the line `VOLUME /var/lib/postgresql/data`:

```bash
docker run -d --name vol-anon -e POSTGRES_PASSWORD=demo-only postgres:17-alpine > /dev/null
docker inspect vol-anon --format '{{range .Mounts}}{{.Type}} at {{.Destination}}, name has {{len .Name}} characters{{end}}'
docker rm -fv vol-anon > /dev/null
```

```text
volume at /var/lib/postgresql/data, name has 64 characters
```

So the data was in a volume, but one that you would hardly find again. **Always give a name to storage that matters.** (Not every image declares a volume: the Redis 8 image I tested does not, so its data stays in the writable layer. `-v` in `docker rm -fv` removes the anonymous volume together with the container.)

## The life of a volume

```text
 create            use                 unused              remove
 docker volume  -> docker run -v    -> docker rm C      -> docker volume rm V
 create V          V:/data             V stays!            (now it is gone)
 (or let docker run create it)
```

- A volume **starts** when you create it, or when a container asks for a name that does not exist yet.
- It is **not tied** to the container that used it first.
- It **ends** only when you remove it. Docker never deletes a named volume by itself.
- Docker refuses to remove it while a container uses it, also a stopped one.

The commands for this are in [Managing volumes with the CLI](../06-engine-and-storage/03-managing-volumes-with-the-cli.md).

## An empty volume is filled from the image

This is special to volumes and surprises many people. If the volume is **empty** and the image has files at the mount path, Docker **copies them into the volume** first.

```bash
docker run --rm -v vol-html:/usr/share/nginx/html nginx:1.29-alpine true
docker run --rm -v vol-html:/v alpine:3.22 ls /v
```

```text
50x.html
index.html
```

We never wrote these files. They came from the nginx image.

It happens **only while the volume is empty**. After that, the volume wins, and the image's files at that path are hidden:

```bash
docker run --rm -v vol-html:/v alpine:3.22 sh -c 'rm /v/*; echo "my page" > /v/index.html'
docker run --rm -v vol-html:/usr/share/nginx/html nginx:1.29-alpine ls /usr/share/nginx/html
```

```text
index.html
```

**The trap:** you put your built website into the image and also mount a volume there. The first deployment works. The second one still shows the **old** website, because the volume is no longer empty. The rule: **code belongs in the image, data belongs in the volume.**

## `VOLUME` in a Dockerfile

```dockerfile
FROM alpine:3.22
VOLUME /data
```

This line makes sure that `/data` is always a volume. If the user gives no `-v`, Docker makes an anonymous one.

- You **cannot** choose a name or a host path in the Dockerfile. That is decided at `docker run`.
- For your own apps it is often better to leave it out and to declare a named volume in `compose.yaml`. It avoids volumes that nobody knows about.

## Volumes in Compose

```yaml
services:
  db:
    image: postgres:17-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
volumes:
  pgdata:
```

The name must appear **twice**: at the service and in the `volumes:` list at the bottom. The real name gets the project in front, for example `shop_pgdata`. `docker compose down` keeps it, and `docker compose down -v` deletes it.

## Where the files are

On a Linux host they are in `/var/lib/docker/volumes/<name>/_data`. On macOS and Windows this folder is inside Docker's virtual machine. Do not work in it directly; use a container that mounts the volume.

A volume of the default `local` driver lives on **one machine**. In a cluster, a container that moves to another host does **not** find its data there. For that you need network storage (NFS, EFS) or a managed database.

## Common mistakes

- **Mounting the wrong path.** Everything seems fine, and the data is lost at the next update. Test it: remove the container, start it again, and look.
- **A volume over the app's code folder.** Your new release does not show up.
- **Believing that a volume is a backup.** `docker compose down -v` deletes it in a second. See [backing up](../06-engine-and-storage/02-backing-up-a-container.md).
- **Two databases on one volume.** They will damage each other's files.

## Clean up

```bash
docker rm -f vol-db
docker volume rm vol-pgdata vol-html
```

---
[Section overview](README.md) · [Quick view](notes.md) | [Mounting a volume](02-mounting-a-volume.md) →

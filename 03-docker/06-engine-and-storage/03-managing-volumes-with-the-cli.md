# Managing volumes with the CLI

> Part of **Docker Engine and Storage** (GeeksforGeeks Docker tutorial, section 6). Notes are in my own words.

This page is about looking after volumes from the terminal. For how to **use** them in containers, see [section 9](../09-docker-volumes/README.md).

## The five commands

| Command | What it does |
|---------|--------------|
| `docker volume create NAME` | Make a volume |
| `docker volume ls` | List volumes |
| `docker volume inspect NAME` | Show the details as JSON |
| `docker volume rm NAME` | Delete one or more volumes |
| `docker volume prune` | Delete unused volumes |

There is **no** command to rename, copy, resize or back up a volume. Below are the usual ways around that.

## Create

```bash
docker volume create cli-orders
docker volume create --label app=shop --label env=dev cli-uploads
docker volume create --label app=shop --label env=test cli-cache
docker volume create > anon.txt
wc -c < anon.txt | tr -d ' '
```

```text
cli-orders
cli-uploads
cli-cache
65
```

- The command prints the name. With no name, Docker makes up a random one with 64 characters (65 with the line end). That is an **anonymous** volume.
- **Labels** are your own notes on a volume. They make it easy to find and clean up later.
- Creating a volume that already exists is not an error, and it does not touch the data.
- You often skip this step: `docker run -v name:/path` creates a missing volume by itself. That also means a **typing mistake creates a new, empty volume** without a warning.

## List and filter

```bash
docker volume ls --filter label=app=shop
echo "--- names only"
docker volume ls -q --filter name=cli-
echo "--- own format"
docker volume ls --filter label=app=shop --format '{{.Name}} is for {{.Label "env"}}'
```

```text
DRIVER    VOLUME NAME
local     cli-cache
local     cli-uploads
--- names only
cli-cache
cli-orders
cli-uploads
--- own format
cli-cache is for test
cli-uploads is for dev
```

| Filter | Finds |
|--------|-------|
| `name=cli-` | The name **contains** this text |
| `label=app` or `label=app=shop` | Has the label, or the label with this value |
| `dangling=true` | Not used by any container, running or stopped |
| `driver=local` | Made by this driver |

`-q` prints only names, which is right for scripts.

## Inspect

```bash
docker volume inspect cli-uploads
```

```text
[
    {
        "CreatedAt": "2026-12-22T16:43:11+05:30",
        "Driver": "local",
        "Labels": {
            "app": "shop",
            "env": "dev"
        },
        "Mountpoint": "/var/lib/docker/volumes/cli-uploads/_data",
        "Name": "cli-uploads",
        "Options": null,
        "Scope": "local"
    }
]
```

- **Mountpoint** is the folder on the Docker host. On macOS and Windows it is inside Docker's virtual machine.
- **Driver `local`** means it is stored on this machine.

One value only:

```bash
docker volume inspect cli-uploads --format '{{.Labels.env}}'
```

```text
dev
```

## Look inside a volume

You do not need to open the mountpoint folder. Start a small helper container:

```bash
docker run --rm -v cli-orders:/v alpine:3.22 sh -c 'echo "order 1" > /v/orders.txt; mkdir /v/2026; dd if=/dev/zero of=/v/2026/big.bin bs=1M count=3 2>/dev/null'
docker run --rm -v cli-orders:/v:ro alpine:3.22 sh -c 'ls -l /v; du -sh /v'
```

```text
total 8
drwxr-xr-x    2 root     root          4096 Dec 22 11:13 2026
-rw-r--r--    1 root     root             8 Dec 22 11:13 orders.txt
3.0M	/v
```

`docker system df -v` also lists the size of every volume on the machine.

To copy one file out, use `docker cp` with a container that mounts the volume. The container does not need to run:

```bash
docker create --name cli-helper -v cli-orders:/v alpine:3.22 > /dev/null
docker cp -q cli-helper:/v/orders.txt ./orders.txt
docker rm cli-helper > /dev/null
cat orders.txt
```

```text
order 1
```

## Who is using this volume?

```bash
docker run -d --name cli-user -v cli-orders:/data alpine:3.22 sleep 300 > /dev/null
docker ps -a --filter volume=cli-orders --format '{{.Names}} ({{.State}})'
```

```text
cli-user (running)
```

And the other way round, which mounts does a container have:

```bash
docker inspect cli-user --format '{{range .Mounts}}{{.Type}} {{.Name}} -> {{.Destination}} rw={{.RW}}{{end}}'
```

```text
volume cli-orders -> /data rw=true
```

## Remove

Docker refuses to delete a volume that a container uses, **even if that container is stopped**:

```bash
docker stop -t 0 cli-user > /dev/null
docker volume rm cli-orders 2>&1 | sed -E 's/[0-9a-f]{64}/<container id>/' || true
docker volume rm -f cli-orders 2>&1 | sed -E 's/[0-9a-f]{64}/<container id>/' || true
```

```text
Error response from daemon: remove cli-orders: volume is in use - [<container id>]
Error response from daemon: remove cli-orders: volume is in use - [<container id>]
```

`-f` does not help here. It only stops the error for a volume that **does not exist**. Remove the container first, then the volume:

```bash
docker rm cli-user
docker volume ls -q --filter name=cli-orders
```

```text
cli-user
cli-orders
```

The container is gone and the volume is still there. This is on purpose: **removing a container never deletes a named volume.**

### What deletes which volume

| Command | Anonymous volumes | Named volumes |
|---------|-------------------|---------------|
| `docker rm C` | Kept (and forgotten) | Kept |
| `docker rm -v C` | **Deleted** | Kept |
| `docker run --rm ...` when it ends | **Deleted** | Kept |
| `docker compose down` | Kept | Kept |
| `docker compose down -v` | **Deleted** | **Deleted** (those in the file, not `external` ones) |
| `docker volume prune` | **Deleted** if unused | Kept |
| `docker volume prune -a` | **Deleted** if unused | **Deleted** if unused |
| `docker system prune --volumes` | **Deleted** if unused | Kept |

There is no undo and no trash can for volumes.

## Prune

```bash
# no-run  (deletes volumes on the whole machine)
docker volume ls --filter dangling=true          # look first
docker volume prune                              # unused anonymous volumes
docker volume prune -a --filter label=env=test   # unused volumes with this label, named ones too
docker volume prune -a --filter 'label!=keep'    # everything unused, except the label "keep"
```

"Unused" means that **no container exists** that mounts it. After `docker compose down` your database volume counts as unused, so `prune -a` deletes it. In older Docker versions (before 23), plain `prune` deleted named volumes too. Old tutorials still say so.

A safer cleanup removes only what you select by label:

```bash
docker volume rm $(docker volume ls -q --filter label=env=test)
```

```text
cli-cache
```

## Copy or "rename" a volume

Create a new one and copy the files over with a helper:

```bash
docker volume create cli-orders-v2 > /dev/null
docker run --rm -v cli-orders:/from:ro -v cli-orders-v2:/to alpine:3.22 cp -a /from/. /to/
docker run --rm -v cli-orders-v2:/v:ro alpine:3.22 ls /v
```

```text
2026
orders.txt
```

`cp -a` keeps owners, permissions and times. Stop the app first, so that nothing changes during the copy. To put the copy in a file, see [backing up](02-backing-up-a-container.md#way-3-back-up-the-volume-the-important-one).

## Drivers and options

The `local` driver can do more than a plain folder. With `-o` you give it the same options as the Linux `mount` command.

A volume in memory, with a size limit:

```bash
docker volume create -o type=tmpfs -o device=tmpfs -o o=size=10m cli-memory > /dev/null
docker run --rm -v cli-memory:/m alpine:3.22 df -h /m
```

```text
Filesystem                Size      Used Available Use% Mounted on
tmpfs                    10.0M         0     10.0M   0% /m
```

A volume on an **NFS** server, so that several hosts can use the same files:

```bash
# no-run  (needs an NFS server)
docker volume create -o type=nfs -o o=addr=10.0.0.5,rw,nfsvers=4 -o device=:/exports/uploads shared-uploads
```

Things to know:

- A normal local volume has **no size limit**. It can fill the host disk.
- Options are fixed at creation. To change them, delete and create again.
- Docker checks NFS options only when a container **mounts** the volume. `create` succeeds even with a wrong address.
- Other storage (cloud disks, for example) needs a **volume plugin**. On Kubernetes this job is done by CSI drivers.

## Common mistakes

- **Many volumes with random names.** They come from images with a `VOLUME` line that you run without `-v`. Name your volumes, or use `--rm` or `docker rm -v`.
- **A typing mistake in the name.** The app starts with an empty database. Check `docker volume ls`.
- **`docker compose down -v` "to restart cleanly".** It deletes the database.
- **Changing `POSTGRES_PASSWORD` and nothing happens.** The variable is read only when the volume is empty. The old data, with the old password, is still there.

## Clean up

```bash
docker volume rm cli-orders cli-orders-v2 cli-uploads cli-memory "$(cat anon.txt)" > /dev/null
```

---
← [Backing up a container](02-backing-up-a-container.md) | [Section overview](README.md) · [Quick view](notes.md)

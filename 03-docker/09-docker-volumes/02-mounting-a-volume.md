# Mounting a volume in a container

> Part of **Docker Volumes** (GeeksforGeeks Docker tutorial, section 9). Notes are in my own words.

**Mounting** means: "show this storage at that path inside the container". You decide it when you **create** the container. You cannot add or remove a mount later. To change it, remove the container and run a new one.

## Two ways to write it

```text
-v       shop-data : /app/data : ro
         volume      path in     options
                     container

--mount  type=volume , src=shop-data , dst=/app/data , ro
```

Both do the same here:

```bash
docker run --rm -v mnt-data:/app/data alpine:3.22 sh -c 'echo "written with -v" > /app/data/a.txt'
docker run --rm --mount type=volume,src=mnt-data,dst=/app/data alpine:3.22 cat /app/data/a.txt
```

```text
written with -v
```

The volume `mnt-data` did not exist. The first command created it.

| | `-v` / `--volume` | `--mount` |
|---|---|---|
| Style | Short, the order matters | Long, `key=value`, any order |
| Easy to read | Less | More |
| Missing **host folder** (bind mount) | Creates it silently | **Error**, which is safer |
| All options (`volume-subpath`, `volume-opt`) | No | Yes |
| Swarm services | No | Yes |

Docker's docs prefer `--mount`. In daily work you see `-v` everywhere, so learn both.

### How Docker reads `-v`

The same flag makes three different things. The **first part** decides:

| You write | You get |
|-----------|---------|
| `-v shop:/data` | Named volume `shop` |
| `-v ./shop:/data` or `-v /home/me/shop:/data` | **Bind mount** of a host folder |
| `-v /data` | Anonymous volume |

One missing `./` changes a bind mount into a named volume, with no error. If a container shows an empty folder, look here first.

## The options of `--mount type=volume`

| Option | Meaning |
|--------|---------|
| `src` (`source`) | Name of the volume. Leave it out for an anonymous one |
| `dst` (`target`, `destination`) | Path in the container. Must be absolute |
| `ro` (`readonly`) | The container cannot write to it |
| `volume-nocopy` | Do not fill an empty volume with files from the image |
| `volume-subpath` | Mount only a folder inside the volume |
| `volume-opt` | Options for the volume driver |

### Read-only

Give each container only what it needs. A web server that only serves files should not be able to change them:

```bash
docker run --rm --mount type=volume,src=mnt-data,dst=/app/data,ro alpine:3.22 \
  sh -c 'cat /app/data/a.txt; echo hack > /app/data/a.txt' || true
```

```text
written with -v
sh: can't create /app/data/a.txt: Read-only file system
```

### Do not copy the image's files

Normally an empty volume is [filled from the image](01-what-is-a-volume.md#an-empty-volume-is-filled-from-the-image). `volume-nocopy` turns that off:

```bash
docker run --rm --mount type=volume,src=mnt-empty,dst=/usr/share/nginx/html,volume-nocopy \
  nginx:1.29-alpine sh -c 'ls /usr/share/nginx/html | wc -l'
```

```text
0
```

### Only a part of the volume

`volume-subpath` lets several apps use one volume without seeing each other's files. The folder **must exist already**:

```bash
docker run --rm -v mnt-data:/v alpine:3.22 sh -c 'mkdir -p /v/api /v/web; echo api-file > /v/api/x; echo web-file > /v/web/x'
docker run --rm --mount type=volume,src=mnt-data,dst=/data,volume-subpath=web alpine:3.22 cat /data/x
docker run --rm --mount type=volume,src=mnt-data,dst=/data,volume-subpath=nope alpine:3.22 true 2>&1 \
  | grep -o 'no such file or directory' || true
```

```text
web-file
no such file or directory
```

## Check what is mounted

From outside:

```bash
docker run -d --name mnt-app \
  --mount type=volume,src=mnt-data,dst=/data \
  --mount type=tmpfs,dst=/cache \
  alpine:3.22 sleep 300 > /dev/null
docker inspect mnt-app --format '{{range .Mounts}}{{printf "%-7s %-9s %-7s rw=%v\n" .Type .Name .Destination .RW}}{{end}}'
```

```text
volume  mnt-data  /data   rw=true
tmpfs             /cache  rw=true
```

From inside the container:

```bash
docker exec mnt-app sh -c 'grep -E " /(data|cache) " /proc/mounts | cut -d" " -f2,3'
```

```text
/cache tmpfs
/data ext4
```

A container can have many mounts, as this one does. The volume shows the file system of the **host disk**, because it is a plain folder there.

## Permissions: "Permission denied"

This is the most common volume problem. It appears when your image runs as a **normal user**, which is right, but the volume belongs to root.

A new volume that is mounted on a path **that does not exist in the image** belongs to root:

```bash
docker run --rm -u node -v mnt-perm1:/data node:22-alpine sh -c 'ls -ld /data; touch /data/x' || true
```

```text
drwxr-xr-x    2 root     root          4096 Dec 22 11:19 /data
touch: /data/x: Permission denied
```

**The fix is in the Dockerfile:** create the folder and give it to your user **before** `USER`. When the empty volume is filled from the image, it also takes over the **owner** of the folder:

```dockerfile
# file: Dockerfile
FROM node:22-alpine
RUN mkdir -p /data && chown node:node /data
USER node
CMD ["sh", "-c", "touch /data/x && ls -ld /data && echo written"]
```

```bash
docker build -q -t mnt-perm-app . > /dev/null
docker run --rm -v mnt-perm2:/data mnt-perm-app
```

```text
drwxr-xr-x    2 node     node          4096 Dec 22 11:19 /data
written
```

A volume that already has the wrong owner needs a single repair as root:

```bash
docker run --rm -u root -v mnt-perm1:/data alpine:3.22 chown -R 1000:1000 /data
docker run --rm -u node -v mnt-perm1:/data node:22-alpine sh -c 'touch /data/x && echo "works now"'
```

```text
works now
```

The kernel compares only **numbers** (user ID 1000), not names. The user `node` has ID 1000 in the Node image. Another image may use another number, so two containers that share a volume should run with the same ID.

Do not "fix" it with `chmod 777` or by running the app as root.

## The same in Compose

```yaml
# file: compose.yaml
name: mnt-compose
services:
  writer:
    image: alpine:3.22
    command: sh -c 'echo "from compose" > /data/note.txt'
    volumes:
      - notes:/data                 # short form, like -v
  reader:
    image: alpine:3.22
    command: cat /data/note.txt
    depends_on:
      writer:
        condition: service_completed_successfully
    volumes:
      - type: volume                # long form, like --mount
        source: notes
        target: /data
        read_only: true
volumes:
  notes:
```

```bash
docker compose up 2>&1 | grep 'from compose'
docker volume ls -q --filter name=mnt-compose
```

```text
reader-1  | from compose
mnt-compose_notes
```

To use a volume that was made outside of this project, mark it as **external**. Compose then never creates it and never deletes it:

```yaml
volumes:
  notes:
    external: true
    name: company-notes
```

This protects a production database from an accidental `docker compose down -v`.

## Common mistakes

- **Changing `-v` and only restarting.** `docker restart` keeps the old mounts. Remove the container and run it again. `docker compose up -d` does this for you.
- **A relative path in the container:** `-v data:app/data` is refused. The target must start with `/`.
- **Spaces after the commas in `--mount`.** The shell splits it into two arguments. Write it with no spaces.
- **Mounting a volume on `/`, `/etc` or `/usr`.** You hide the system files, and the container cannot start.

## Clean up

```bash
docker compose down -v > /dev/null 2>&1
docker rm -f mnt-app
docker volume rm mnt-data mnt-empty mnt-perm1 mnt-perm2 > /dev/null
docker image rm mnt-perm-app > /dev/null
```

---
← [What is a Docker volume?](01-what-is-a-volume.md) | [Section overview](README.md) · [Quick view](notes.md) | [Sharing data between containers](03-sharing-data-between-containers.md) →

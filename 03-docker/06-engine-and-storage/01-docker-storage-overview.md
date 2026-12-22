# Docker storage: the big picture

> Part of **Docker Engine and Storage** (GeeksforGeeks Docker tutorial, section 6). Notes are in my own words.

## The problem

A container is meant to be **thrown away**. You delete it and start a new one for each release. But some data must live on: database rows, uploaded files, logs. So the first question for any app in Docker is: **where does this file really go?**

There are four possible places:

```text
                     container
   +------------------------------------------+
   |  /app/tmp.txt   /data    /src    /cache  |
   +------|------------|--------|--------|----+
          |            |        |        |
   writable layer   volume   bind mount  tmpfs
   (dies with the   (Docker  (a folder   (memory only,
    container)       area)    you chose)  gone at stop)
```

| Place | Where the bytes are | Lives after `docker rm`? | Use it for |
|-------|--------------------|--------------------------|------------|
| **Writable layer** | Docker's internal storage | **No** | Small temporary files |
| **Volume** | A folder that Docker manages | Yes | Databases, uploads, anything important |
| **Bind mount** | Any folder on your host | Yes (it is your folder) | Source code, config files |
| **tmpfs** | Host memory | No, gone when the container **stops** | Secrets in use, fast scratch space |

## Image layers and the writable layer

An image is a stack of **read-only layers**. Each Dockerfile step that changes files adds one. When a container starts, Docker puts one thin **writable layer** on top. The container sees them all as one file system.

```text
 container A: writable layer        container B: writable layer
        \                                /
         +--------- image layers -------+
         |  COPY server.js              |  read-only,
         |  RUN npm ci                  |  shared by all
         |  node + alpine files         |  containers
         +------------------------------+
```

- **Reading** a file: Docker looks from the top layer down and uses the first copy it finds.
- **Changing** a file from the image: the file is first copied up to the writable layer, and then changed. This is **copy-on-write**. The first change to a large file is therefore slow.
- **Deleting** a file from the image: Docker writes a small "this is gone" marker (a *whiteout*). The file still takes up space in the image.

### See it happen

```bash
docker run -d --name store-layer alpine:3.22 sh -c \
  'echo "my data" > /note.txt; echo "changed" >> /etc/motd; rm /etc/issue; touch /ready; sleep 300' > /dev/null
until docker exec store-layer test -f /ready; do sleep 0.2; done
docker diff store-layer
```

```text
C /etc
C /etc/motd
D /etc/issue
A /ready
A /note.txt
```

`docker diff` lists what is in the writable layer: **A** added, **C** changed, **D** deleted.

A second container from the same image has its own empty layer, so it sees none of this:

```bash
docker run --rm alpine:3.22 ls /note.txt || true
```

```text
ls: /note.txt: No such file or directory
```

And the size of the layer:

```bash
docker ps -s --filter name=store-layer --format '{{.Names}}: {{.Size}}'
```

```text
store-layer: 20.5kB (virtual 9.24MB)
```

The first number is the writable layer. *Virtual* also counts the shared image, which exists only once on disk no matter how many containers use it.

### Stop is not delete

A **stopped** container keeps its writable layer. A **removed** one loses it.

```bash
docker exec store-layer sh -c 'echo "typed by hand" > /manual.txt'
docker restart -t 0 store-layer > /dev/null
docker exec store-layer cat /manual.txt
docker rm -f store-layer > /dev/null
docker run --name store-layer alpine:3.22 cat /manual.txt || true
```

```text
typed by hand
cat: can't open '/manual.txt': No such file or directory
```

The new container has the same name, but it is a new container. The data is gone.

## Storage drivers

Something has to make many layers look like one file system. That is the job of the **storage driver** (in the newer design, a **snapshotter**).

```bash
docker info --format 'driver: {{.Driver}}
detail: {{.DriverStatus}}
root:   {{.DockerRootDir}}'
```

```text
driver: overlayfs
detail: [[driver-type io.containerd.snapshotter.v1]]
root:   /var/lib/docker
```

| Name | What to know |
|------|--------------|
| **containerd image store** with `overlayfs` | Default on **new** installs of Docker Engine 29 and later. Can hold multi-platform images and build attestations. Uses more disk, because it keeps layers both compressed and unpacked |
| `overlay2` | The classic default. An engine **upgraded** from an older version keeps using it until you switch |
| `btrfs`, `zfs` | Only if the host disk already uses that file system |
| `fuse-overlayfs` | Rootless Docker on old kernels |
| `vfs` | No copy-on-write: copies everything. For tests only |

Old tutorials also list `aufs` and `devicemapper`. Both have been removed from Docker, so skip them.

**Switching the driver hides your existing images and containers.** They stay on disk, but the new driver cannot see them. Push or `docker save` your images first.

A storage driver is about the **writable layer and images**. **Volumes and bind mounts do not go through it.** They are normal folders on the host, and that is why a database is faster on a volume.

## The three kinds of mount

A **mount** puts some other storage at a path inside the container. The form is the same for all three: `--mount type=...,...`.

### Volume

```bash
docker volume create store-vol > /dev/null
docker run --rm --mount type=volume,src=store-vol,dst=/data alpine:3.22 sh -c 'echo "order 1" > /data/orders.txt'
docker run --rm --mount type=volume,src=store-vol,dst=/data alpine:3.22 cat /data/orders.txt
```

```text
order 1
```

Two different containers, the same data. The first one was already deleted when the second one started.

### Bind mount

```bash
mkdir -p site
echo "<h1>from my laptop</h1>" > site/index.html
docker run --rm --mount type=bind,src="$(pwd)/site",dst=/site,ro alpine:3.22 cat /site/index.html
```

```text
<h1>from my laptop</h1>
```

The container reads a folder from your machine. `ro` means read-only.

### tmpfs

```bash
docker run --rm --mount type=tmpfs,dst=/cache,tmpfs-size=16m alpine:3.22 \
  sh -c 'df -h /cache; echo secret > /cache/token; ls /cache'
```

```text
Filesystem                Size      Used Available Use% Mounted on
tmpfs                    16.0M         0     16.0M   0% /cache
token
```

A tmpfs mount is memory. Nothing is written to the writable layer, and it cannot be shared with another container. Two warnings: it **counts toward the memory limit** of the container, and the kernel may still move it to **swap** on disk.

### They all hide what was there

If the image already has files at the mount path, a bind mount or a tmpfs **hides** them. A volume does too, with one exception: an **empty** volume is first filled with the image's files. [Section 9](../09-docker-volumes/README.md) shows this in detail.

## Where is all this on disk?

On a Linux host, Docker keeps its data under `/var/lib/docker`, and volumes are in `/var/lib/docker/volumes/<name>/_data`. With the containerd image store, the **images are in containerd's own folder**, usually `/var/lib/containerd`. That matters when you move Docker to a bigger disk: move both.

On **macOS and Windows** there is a small Linux virtual machine. These paths are **inside the VM**, so you will not find them in Finder or Explorer. Never edit these folders by hand on any system.

### How much space is used

```bash
# no-run  (output depends on your machine)
docker system df            # totals: images, containers, volumes, build cache
docker system df -v         # one line for each image, container and volume
docker ps -as               # writable layer size of every container
```

And how to get space back. These commands **delete** things, so read the question they ask:

```bash
# no-run  (deletes data on the whole machine)
docker container prune      # all stopped containers
docker image prune          # untagged images; add -a for all unused images
docker builder prune        # build cache, often the biggest part
docker volume prune         # unused ANONYMOUS volumes; -a also takes named ones
docker system prune         # containers, networks, untagged images, build cache. Not volumes
```

**Container logs** are the hidden space eater. The default `json-file` log driver has no size limit. Set `max-size` and `max-file` in `/etc/docker/daemon.json`, or per container:

```bash
docker run -d --name store-logs --log-opt max-size=10m --log-opt max-file=3 alpine:3.22 sleep 60 > /dev/null
docker inspect store-logs --format '{{.HostConfig.LogConfig.Config}}'
```

```text
map[max-file:3 max-size:10m]
```

## Which one should I use?

```text
Must the data survive the container?
 ├── no  -> secret or very fast scratch?  -> tmpfs
 |          anything else small           -> writable layer
 └── yes -> do you edit the files on the host yourself?
            ├── yes (code, config)        -> bind mount
            └── no  (database, uploads)   -> volume
```

A strong pattern for production: run the container with `--read-only` and mount storage only where the app must write.

```bash
docker run --rm --read-only --tmpfs /tmp alpine:3.22 \
  sh -c 'touch /tmp/ok && echo "tmp works"; touch /etc/x || echo "the rest is locked"'
```

```text
tmp works
touch: /etc/x: Read-only file system
the rest is locked
```

## Common mistakes

- **Running a database with no volume.** It works until the first `docker rm`.
- **Thinking restart loses data.** Only removing the container does. But `docker compose down` and a new release both remove it.
- **Writing a lot to the writable layer.** Slow, and it grows on the host unseen.
- **Deleting a big file in a later Dockerfile step.** The image does not get smaller. Delete it in the same `RUN`.
- **Keeping the only copy on one host.** A volume is not a backup. See the [next page](02-backing-up-a-container.md).

## Clean up

```bash
docker rm -f store-layer store-logs
docker volume rm store-vol
```

---
[Section overview](README.md) · [Quick view](notes.md) | [Backing up a container](02-backing-up-a-container.md) →

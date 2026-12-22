# Docker Engine and Storage — quick view

## Topics at a glance

| # | Topic | In one line |
|---|-------|-------------|
| 1 | [Docker storage: the big picture](01-docker-storage-overview.md) | Four places for a file: writable layer, volume, bind mount, tmpfs |
| 2 | [Backing up a container](02-backing-up-a-container.md) | Back up the volumes; `commit`, `save` and `export` never include them |
| 3 | [Managing volumes with the CLI](03-managing-volumes-with-the-cli.md) | `create`, `ls`, `inspect`, `rm`, `prune`, and helper containers for the rest |

## Where a file goes

```text
 writable layer : dies with the container (docker rm), slow for many writes
 volume         : Docker's folder, stays        -> data
 bind mount     : your folder, stays            -> code, config
 tmpfs          : memory, gone when it stops    -> secrets, scratch
```

## Cheat sheet

```bash
# no-run  (templates)
docker diff C                       # what changed in the writable layer (A, C, D)
docker ps -s                        # size of the writable layers
docker system df -v                 # disk space by image, container, volume

# image and container files
docker commit C img:backup          # container -> image (no volumes!)
docker save img | gzip > img.tar.gz # image -> file
docker load < img.tar.gz            # file -> image
docker export C -o files.tar        # container files -> flat tar, no settings
docker import files.tar img:flat

# volume backup and restore
docker run --rm -v VOL:/from:ro -v "$PWD:/to" alpine:3.22 tar czf /to/vol.tar.gz -C /from .
docker run --rm -v NEW:/to -v "$PWD:/from:ro" alpine:3.22 tar xzf /from/vol.tar.gz -C /to

# database backup
docker exec DB pg_dump -U postgres -Fc shop > shop.dump
docker exec -i DB pg_restore -U postgres -d shop < shop.dump

# volumes
docker volume create --label app=shop VOL
docker volume ls --filter label=app=shop
docker volume ls --filter dangling=true          # not used by any container
docker volume inspect VOL
docker ps -a --filter volume=VOL                 # who uses it?
docker volume rm VOL
docker volume prune                              # unused anonymous volumes
docker volume prune -a                           # ALL unused volumes
```

## commit, save or export?

| | Input | Output | Layers | Settings | Volumes |
|---|-------|--------|--------|----------|---------|
| `commit` | Container | Image | Yes | Yes | No |
| `save` / `load` | Image | Tar | Yes | Yes | No |
| `export` / `import` | Container | Flat tar | One | No | No |
| `tar` in a helper container | Volume | Tar | – | – | **Yes** |

## What deletes a volume?

| Command | Anonymous | Named |
|---------|-----------|-------|
| `docker rm` | No | No |
| `docker rm -v`, or `docker run --rm` | Yes | No |
| `docker compose down` | No | No |
| `docker compose down -v` | Yes | Yes |
| `docker volume prune` | Yes, if unused | No |
| `docker volume prune -a` | Yes, if unused | Yes, if unused |

## Traps to remember

- **Stop keeps the writable layer. Remove deletes it.**
- **`docker commit` does not save your database.** The data is in a volume.
- **Copying the files of a running database** gives a broken backup. Use its dump tool.
- **`docker volume rm -f` does not delete a volume in use.** Remove the container first.
- **"Unused" means no container exists.** After `compose down`, your database volume is "unused".
- **A typing mistake in a volume name** makes a new, empty volume without a warning.
- **Switching the storage driver hides all images and containers.** New installs of Engine 29 use the containerd image store; upgraded ones keep `overlay2`.
- **`docker exec -t` with `>`** can break a dump file. Leave out `-t`.
- **Logs have no size limit** with the default driver. Set `max-size`.

### One line to remember

> The container is disposable: **the image is in a registry, the settings are in Git, and the data is in a volume with a tested backup.**

## Practice questions

1. You write a file in a container. Is it there after `docker restart`? And after `docker rm` and `docker run`?

<details><summary>Answer</summary>

After a restart, yes: the writable layer stays. After `rm` and `run`, no: a new container starts with a new, empty layer.

</details>

2. What is copy-on-write?

<details><summary>Answer</summary>

Image layers are read-only and shared. When a container changes a file from the image, the file is first copied to the container's own writable layer and changed there. Other containers still see the original.

</details>

3. A colleague backs up PostgreSQL every night with `docker commit`. What do you say?

<details><summary>Answer</summary>

The backup has no data. The image declares a volume for the data folder, and `commit` never includes volumes. Use `pg_dump`, and test the restore.

</details>

4. You `docker export` a container, `docker import` it, and `docker run` fails with "no command specified". Why?

<details><summary>Answer</summary>

`export` saves only files. `CMD`, `ENTRYPOINT`, `ENV` and `WORKDIR` are lost. Give the command at `docker run`, or set it with `docker import --change`. To keep everything, use `commit` and `save`.

</details>

5. `docker volume rm data` says "volume is in use", but `docker ps` shows nothing. Why?

<details><summary>Answer</summary>

A stopped container still uses it. Find it with `docker ps -a --filter volume=data`, remove it, and then remove the volume.

</details>

6. How do you copy a volume to another server?

<details><summary>Answer</summary>

Stop the app, pack the volume with `tar` in a helper container, copy the file with `scp`, create a volume on the new server, and unpack into it. For databases, a dump is better.

</details>

7. Is `docker system prune` dangerous for your database?

<details><summary>Answer</summary>

By itself, no: it does not touch volumes. With `--volumes` it deletes unused **anonymous** volumes, which can hold your data if you never gave the volume a name. `docker volume prune -a` deletes unused named volumes as well.

</details>

---
[Section overview](README.md)

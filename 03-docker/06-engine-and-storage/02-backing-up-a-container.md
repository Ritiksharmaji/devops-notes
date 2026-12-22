# Backing up a container

> Part of **Docker Engine and Storage** (GeeksforGeeks Docker tutorial, section 6). Notes are in my own words.

## First: what is worth backing up?

"Back up the container" is really four different things. Most of the time only the second needs a backup:

| Part | Where it should live | How to protect it |
|------|---------------------|-------------------|
| The app and its packages | The **image** | Dockerfile in Git, image in a registry |
| **Your data** | **Volumes** | A real backup, made on a schedule |
| How it is started (ports, env, mounts) | `compose.yaml` | Git |
| Files changed by hand inside | The writable layer | Better: do not have any |

If the first and third are in Git, you can rebuild the container at any time. Then a backup of the volumes is enough.

Docker has **no single backup command** that saves all of it. It has three tools, and each saves something different:

| Command | Saves | Layers and history | Settings (`CMD`, `ENV` ...) | Volume data |
|---------|-------|--------------------|-----------------------------|-------------|
| `docker commit` | Container's files → new **image** | Yes | Yes | **No** |
| `docker save` | **Image** → tar file | Yes | Yes | **No** |
| `docker export` | Container's files → one flat tar | No | **No** | **No** |

**None of them includes volumes.** Forgetting this is the classic way to lose a database.

## The example container

One file goes in the writable layer and one in a volume, so that we can follow both:

```bash
docker volume create bak-data > /dev/null
docker run -d --name bak-app -e MODE=demo -w /srv -v bak-data:/data alpine:3.22 sh -c \
  'echo "edited by hand" > /srv/config.txt; echo "order 1" > /data/orders.txt; touch /ready; sleep 600' > /dev/null
until docker exec bak-app test -f /ready; do sleep 0.2; done
docker exec bak-app cat /srv/config.txt /data/orders.txt
```

```text
edited by hand
order 1
```

## Way 1: commit, then save

**`docker commit`** freezes the container's file system into a new image. The container is paused for a moment, so that the files do not change during the copy.

```bash
docker commit -m "before the upgrade" bak-app bak-app-image:2026-12-22 > /dev/null
docker image ls bak-app-image --format '{{.Repository}}:{{.Tag}}  {{.Size}}'
docker run --rm bak-app-image:2026-12-22 sh -c 'cat /srv/config.txt; echo "MODE=$MODE"; ls /data | wc -l'
```

```text
bak-app-image:2026-12-22  13.4MB
edited by hand
MODE=demo
0
```

The file and the environment variable are there. `/data` has **0** files: the volume was not included.

**`docker save`** writes the image to a file that you can copy anywhere, and **`docker load`** reads it back:

```bash
docker save bak-app-image:2026-12-22 | gzip > bak-app-image.tar.gz
docker image rm bak-app-image:2026-12-22 > /dev/null
docker load < bak-app-image.tar.gz
```

```text
Loaded image: bak-app-image:2026-12-22
```

- `load` restores the name and the tag too.
- To send an image to another machine without a registry: `docker save IMAGE | gzip | ssh user@server docker load`.
- Another way is to push the committed image to a [private registry](../08-docker-registry/README.md).

**When to use it:** to keep a broken container for debugging, or before you do something risky to an old container that nobody can rebuild. It is **not** a way to make images. A committed image has no Dockerfile, so nobody knows how it was made. It can also contain secrets from the running container.

## Way 2: export and import

**`docker export`** writes the container's files as one plain tar. **`docker import`** turns such a tar into an image with a single layer.

```bash
docker export bak-app -o bak-app-files.tar
tar -tf bak-app-files.tar | grep -E '^srv/'
docker import bak-app-files.tar bak-flat:1 > /dev/null
for i in bak-app-image:2026-12-22 bak-flat:1; do
  docker image inspect $i --format '{{index .RepoTags 0}}  layers={{len .RootFS.Layers}} cmd={{.Config.Cmd}} workdir={{.Config.WorkingDir}}'
done
```

```text
srv/
srv/config.txt
bak-app-image:2026-12-22  layers=2 cmd=[sh -c echo "edited by hand" > /srv/config.txt; echo "order 1" > /data/orders.txt; touch /ready; sleep 600] workdir=/srv
bak-flat:1  layers=1 cmd=[] workdir=
```

The flat image lost its command, its environment and its working directory. To run it, you must give the command, or set it again while importing:

```bash
docker import --change 'CMD ["cat","/srv/config.txt"]' bak-app-files.tar bak-flat:2 > /dev/null
docker run --rm bak-flat:2
```

```text
edited by hand
```

**When to use it:** to look at the files of a container, or to move a file system to something that is not Docker.

### The pairs, once more

```text
image     -- save   --> tar -- load   --> image (same layers, settings, name)
container -- export --> tar -- import --> image (one layer, no settings)
```

Do not mix them. A tar from `export` cannot be loaded with `load`, and `import` on a tar from `save` gives an image full of layer files that cannot run.

## Way 3: back up the volume (the important one)

A volume has no "save" command. The trick is a **short-lived helper container** that mounts the volume and a host folder, and runs `tar` between them:

```text
 volume bak-data  --ro-->  [ helper: tar ]  -->  ./backups on the host
```

```bash
mkdir -p backups
docker run --rm \
  -v bak-data:/from:ro \
  -v "$(pwd)/backups:/to" \
  alpine:3.22 tar czf /to/bak-data-2026-12-22.tar.gz -C /from .
tar -tzf backups/bak-data-2026-12-22.tar.gz
```

```text
./
./orders.txt
```

- `:ro` means the helper cannot damage the source.
- `-C /from .` stores relative paths, so you can unpack to any place.
- In a script, use `$(date +%F)` in place of the fixed date.

### Restore it

Always restore into a **new** volume. Then a bad backup cannot destroy what you still have.

```bash
docker volume create bak-restored > /dev/null
docker run --rm \
  -v bak-restored:/to \
  -v "$(pwd)/backups:/from:ro" \
  alpine:3.22 tar xzf /from/bak-data-2026-12-22.tar.gz -C /to
docker run --rm -v bak-restored:/data:ro alpine:3.22 cat /data/orders.txt
```

```text
order 1
```

`tar` run as root inside the container also keeps the owner and the permissions of the files. Databases need this.

### Stop the writer first

If the app writes while `tar` reads, you can get a file that is half old and half new. Choose one:

1. `docker stop app`, back up, `docker start app`. Simple, with a short break.
2. `docker pause` / `docker unpause` around it. Shorter, but data the app holds only in memory is not in the backup.
3. For databases: use the database's own tool. This is the best way.

## Way 4: databases, use a dump

Copying the files of a **running** PostgreSQL or MySQL gives a broken backup. Use `pg_dump` or `mysqldump`. They give a consistent copy with no downtime, and the result can also be restored into a newer version.

```bash
docker run -d --name bak-pg -e POSTGRES_PASSWORD=demo-only -e POSTGRES_DB=shop postgres:17-alpine > /dev/null
for i in $(seq 60); do docker exec bak-pg pg_isready -q -h 127.0.0.1 -U postgres && break; sleep 1; done
docker exec bak-pg psql -q -U postgres -d shop -c \
  "CREATE TABLE orders(id int, item text); INSERT INTO orders VALUES (1,'tea'),(2,'rice');"
docker exec bak-pg pg_dump -U postgres -Fc shop > backups/shop.dump
ls backups
```

```text
bak-data-2026-12-22.tar.gz
shop.dump
```

Now restore into a second, empty database, and check that the rows are there:

```bash
docker exec bak-pg createdb -U postgres shop_test
docker exec -i bak-pg pg_restore -U postgres -d shop_test < backups/shop.dump
docker exec bak-pg psql -U postgres -d shop_test -c 'SELECT * FROM orders'
```

```text
 id | item
----+------
  1 | tea
  2 | rice
(2 rows)
```

- `-Fc` is PostgreSQL's compressed format, and `pg_restore` reads it.
- **No `-t`** on `docker exec` when you redirect the output. A terminal changes line endings and breaks the file. For the restore, use `-i` so that the input reaches the command.

## Move a whole app to another machine

```bash
# no-run  (needs a second machine)
# on the old machine
docker compose stop
docker run --rm -v shop_db:/from:ro -v "$PWD:/to" alpine:3.22 tar czf /to/shop_db.tar.gz -C /from .
scp compose.yaml shop_db.tar.gz user@new-server:~/shop/

# on the new machine
cd ~/shop
docker volume create shop_db
docker run --rm -v shop_db:/to -v "$PWD:/from:ro" alpine:3.22 tar xzf /from/shop_db.tar.gz -C /to
docker compose up -d
```

Compose names a volume `<project>_<volume>`, so check the real name with `docker volume ls` first. It also warns when a volume was not made by Compose; `external: true` in the file makes that clear. For a database, keep the **same major version** of the image, or move a dump instead.

## A backup you can trust

- **Automatic:** run it from cron or a scheduled job. People forget.
- **Off the machine:** copy it to S3 or another server. A backup on the same disk dies with the disk.
- **Old ones are deleted:** for example keep 7 daily and 4 weekly copies.
- **Protected:** a dump contains all your users' data. Encrypt it and limit who can read it.
- **Tested:** restore it to a scratch volume now and then. **A backup that was never restored is only a hope.**

## Common mistakes

- **`docker commit` as a database backup.** The database is in a volume, so the image has none of it. The official PostgreSQL and MySQL images declare the volume themselves, so this is true even if you did not add one.
- **`docker export` and then wondering why the container does not start.** The settings are gone.
- **Restoring over the live volume.** Restore to a new one, check it, then switch.
- **Backing up `/var/lib/docker` as a whole.** It is not consistent while Docker runs, and hard to restore somewhere else.

## Clean up

```bash
docker rm -fv bak-app bak-pg
docker volume rm bak-data bak-restored
docker image rm bak-app-image:2026-12-22 bak-flat:1 bak-flat:2 > /dev/null
```

---
← [Docker storage: the big picture](01-docker-storage-overview.md) | [Section overview](README.md) · [Quick view](notes.md) | [Managing volumes with the CLI](03-managing-volumes-with-the-cli.md) →

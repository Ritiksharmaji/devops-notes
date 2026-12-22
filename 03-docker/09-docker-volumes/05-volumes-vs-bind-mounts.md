# Volumes vs bind mounts

> Part of **Docker Volumes** (GeeksforGeeks Docker tutorial, section 9). Notes are in my own words.

## The short answer

- **Volume:** Docker owns the folder. For **data the app makes**.
- **Bind mount:** you own the folder. For **files you make** (code, config).

Both keep data after the container is gone, and both are normal folders on a disk. The difference is **who manages the folder** and how much the container depends on your machine.

## Side by side

| | Volume | Bind mount |
|---|--------|-----------|
| Where on the host | Docker's own area | Any path you choose |
| Managed with | `docker volume ...` | Your normal file tools |
| How it looks in `-v` | `shop-db:/data` | `./src:/app` or `/abs/path:/app` |
| Missing source | Created | `-v`: creates a folder. `--mount`: error |
| Empty source, image has files there | **Image files are copied in** | Image files are **hidden** |
| Edit the files from the host | Not easy | Easy |
| Works the same on every machine | Yes, only a name | No, needs the same folders |
| Speed on Linux | Disk speed | Disk speed |
| Speed on macOS / Windows | Fast (inside the VM) | Slower (crosses the VM border) |
| Owner of the files | Can be taken from the image | The host's owner. Often a source of errors |
| Risk for the host | Low | The container can change host files |
| Other storage (NFS, cloud) | Yes, with a driver | Only if the host has mounted it |
| Backup | With a helper container | With any host tool |
| Typical use | Databases, uploads, caches | Source code, config, results |

## The difference in one experiment

The same image and the same path. One time with an empty volume, one time with an empty folder:

```bash
mkdir -p vs-empty-dir
echo "volume:     $(docker run --rm -v vs-empty-vol:/usr/share/nginx/html nginx:1.29-alpine sh -c 'ls /usr/share/nginx/html | wc -l') files"
echo "bind mount: $(docker run --rm -v "$(pwd)/vs-empty-dir:/usr/share/nginx/html" nginx:1.29-alpine sh -c 'ls /usr/share/nginx/html | wc -l') files"
```

```text
volume:     2 files
bind mount: 0 files
```

And how Docker describes them:

```bash
docker create --name vs-both -v vs-empty-vol:/a -v "$(pwd)/vs-empty-dir:/b:ro" alpine:3.22 > /dev/null
docker inspect vs-both --format '{{range .Mounts}}{{.Destination}}: type={{.Type}} name={{if .Name}}{{.Name}}{{else}}(none){{end}} rw={{.RW}}
{{end}}'
```

```text
/a: type=volume name=vs-empty-vol rw=true
/b: type=bind name=(none) rw=false
```

## Both in one project

A normal project uses both, each for its own job:

```yaml
# file: compose.yaml
name: vs-demo
services:
  web:
    image: nginx:1.29-alpine
    ports:
      - "8184:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro      # bind mount: my files, read-only
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_PASSWORD: demo-only
    volumes:
      - pgdata:/var/lib/postgresql/data      # volume: the database's files
      - ./init:/docker-entrypoint-initdb.d:ro  # bind mount: my SQL script
volumes:
  pgdata:
```

```bash
mkdir -p html init
echo "edited on my laptop" > html/index.html
echo "CREATE TABLE orders(item text); INSERT INTO orders VALUES ('from init script');" > init/01.sql

docker compose up -d > /dev/null 2>&1
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8184
for i in $(seq 60); do docker compose exec -T db pg_isready -q -h 127.0.0.1 -U postgres && break; sleep 1; done
docker compose exec -T db psql -U postgres -tAc 'SELECT item FROM orders'
```

```text
edited on my laptop
from init script
```

The SQL script runs **only when the volume is empty**. If you change `01.sql` later, nothing happens until you delete the volume.

For production, copy the web files into the image, and keep only the `pgdata` volume:

```text
 development                       production
 code:   bind mount                code:   inside the image (COPY)
 config: bind mount                config: env, Compose configs / secrets, or a ro bind mount
 data:   volume                    data:   volume, or a managed database
```

## Which one when

```text
Who writes the files?
 ├── me, in an editor            -> bind mount (add :ro if the app only reads)
 ├── the app, must be kept       -> volume
 ├── the app, I want the result  -> bind mount (reports, build output)
 └── the app, throw away         -> tmpfs, or no mount at all
```

| Situation | Choose | Why |
|-----------|--------|-----|
| PostgreSQL, MySQL, MongoDB | Volume | Speed, right owner, safe from your editor |
| React or Node code in development | Bind mount | You see changes at once |
| `node_modules` in development | Volume | Linux packages, and faster on a Mac |
| `nginx.conf` | Bind mount, `:ro` | You keep it in Git |
| User uploads on one server | Volume | The app owns them |
| User uploads on many servers | Neither: object storage | A local volume is only on one host |
| Test reports from CI | Bind mount | The CI job picks them up |
| A password file | Compose `secrets` | Not in the image, not in the environment |

## Move from a bind mount to a volume

Copy the files with a helper container, then change the mount:

```bash
mkdir -p old-data && echo "order 1" > old-data/orders.txt
docker run --rm -v "$(pwd)/old-data:/from:ro" -v vs-new-data:/to alpine:3.22 cp -a /from/. /to/
docker run --rm -v vs-new-data:/data:ro alpine:3.22 cat /data/orders.txt
```

```text
order 1
```

Swap the two sides to go the other way. Stop the app first.

## Common mistakes

- **"Bind mounts are faster because they are direct."** On Linux they are about equal. On a Mac or on Windows, volumes are usually faster.
- **"Volumes cannot be lost."** `docker compose down -v` and `docker volume prune -a` delete them.
- **Mixing them up by a missing `./`.** Check with `docker inspect`.
- **An interview trap:** "Which one lives after `docker rm`?" Both do. Only the writable layer and tmpfs are lost.

## Clean up

```bash
docker compose down -v > /dev/null 2>&1
docker rm vs-both
docker volume rm vs-empty-vol vs-new-data > /dev/null
```

---
← [Bind mounts](04-bind-mounts.md) | [Section overview](README.md) · [Quick view](notes.md)

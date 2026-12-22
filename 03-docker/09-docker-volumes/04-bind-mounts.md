# Bind mounts

> Part of **Docker Volumes** (GeeksforGeeks Docker tutorial, section 9). Notes are in my own words.

## What it is

A **bind mount** shows a file or folder **of your host** inside the container. You choose the path. Docker does not manage it, and it is not in `docker volume ls`.

```text
 host:       /home/you/shop/src/server.js
                        |  the same file, not a copy
 container:  /app/src/server.js
```

Save the file in your editor, and the container sees the change at once. The other direction works too: what the container writes lands in your folder.

**Use it for:** source code while you develop, config files, and getting results out (reports, builds). **Do not use it for** a production database; take a [volume](01-what-is-a-volume.md).

## How to write it

```bash
mkdir -p site
echo "<h1>version 1</h1>" > site/index.html

docker run -d --name bind-web -p 8181:80 \
  --mount type=bind,src="$(pwd)/site",dst=/usr/share/nginx/html,ro \
  nginx:1.29-alpine > /dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8181

echo "<h1>version 2</h1>" > site/index.html
curl -s http://localhost:8181
```

```text
<h1>version 1</h1>
<h1>version 2</h1>
```

No build and no restart. The short form is `-v "$(pwd)/site:/usr/share/nginx/html:ro"`.

- `$(pwd)` is the current folder. Put quotes around it, because a folder name may contain spaces.
- Current Docker versions also accept a relative path that starts with `./`: `-v ./site:/data`.
- In Windows PowerShell, use `${PWD}`.

## The development loop

This is the main use. The image has Node, your folder has the code, and Node's watch mode restarts on each change.

```js
// file: app/server.js
const http = require("node:http");
const message = require("./message.js");
http.createServer((req, res) => res.end(message + "\n")).listen(3000);
```

```js
// file: app/message.js
module.exports = "first";
```

```bash
docker run -d --name bind-dev -p 8182:3000 -w /app \
  -v "$(pwd)/app:/app" node:22-alpine node --watch server.js > /dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8182

echo 'module.exports = "second, no rebuild";' > app/message.js
for i in $(seq 40); do curl -s http://localhost:8182 | grep second && break; sleep 0.5; done
```

```text
first
```

If your tool does **not** notice changes (on some macOS and Windows setups, file events do not reach the container), turn on **polling** in the tool, for example `CHOKIDAR_USEPOLLING=true`.

For production you do the opposite: `COPY` the code into the image, and mount nothing over it.

### Keep `node_modules` out of it

If you mount the whole project over `/app`, your host's `node_modules` (or the missing folder) **hides** the one from the image. Packages with compiled parts for macOS then crash on Linux. The usual trick is a second mount, a volume, on top of that one folder:

```yaml
services:
  web:
    build: .
    command: npm run dev
    volumes:
      - ./:/app                  # your code
      - node_modules:/app/node_modules   # keep the container's own packages
volumes:
  node_modules:
```

The deeper path wins. After you add a package, this volume still has the old ones, because it is no longer empty. Run `docker compose up -d --build -V`, which renews **anonymous** volumes, or delete a named one like this by hand.

**Compose Watch** is a newer option without mounts: `docker compose watch` copies changed files into the container. See [Docker Compose](../05-docker-compose/README.md).

## A single file

Config files are often mounted one by one:

```nginx
# file: nginx.conf
server {
  listen 80;
  location / { return 200 "config from the host\n"; }
}
```

```bash
docker run -d --name bind-conf -p 8183:80 \
  -v "$(pwd)/nginx.conf:/etc/nginx/conf.d/default.conf:ro" nginx:1.29-alpine > /dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8183
```

```text
config from the host
```

nginx reads its config only at the start, so after an edit run `docker exec bind-conf nginx -s reload`.

**A trap with single files:** many editors save by writing a **new** file and renaming it. The mount can stay on the **old** file, and the container never sees the change. If that happens, mount the **folder**, or restart the container.

## When the host path does not exist

`-v` and `--mount` behave differently here:

```bash
docker run --rm -v "$(pwd)/typo-1:/data" alpine:3.22 sh -c 'ls /data | wc -l'
ls -d typo-1
docker run --rm --mount type=bind,src="$(pwd)/typo-2",dst=/data alpine:3.22 true 2>&1 \
  | grep -o 'bind source path does not exist' || true
```

```text
0
typo-1
bind source path does not exist
```

- **`-v` made an empty folder** and said nothing. On Linux it belongs to root.
- **`--mount` stopped with an error.** This is better, because you see your typing mistake.

If a **file** is missing, `-v` creates a **folder** with that name. This is the cause of the strange error `not a directory: ... Are you trying to mount a directory onto a file (or vice-versa)?`.

## It hides the files of the image

A bind mount is never filled from the image, unlike an empty volume:

```bash
mkdir -p empty
docker run --rm -v "$(pwd)/empty:/usr/share/nginx/html" nginx:1.29-alpine sh -c 'ls /usr/share/nginx/html | wc -l'
```

```text
0
```

The image's `index.html` is still in the image, but covered.

## Permissions

The container writes with **its own user ID**. On a **Linux host**, a container that runs as root leaves files owned by root in your project, and you cannot delete them without `sudo`. The answer is to run it with your own ID:

```bash
mkdir -p out
docker run --rm -u "$(id -u):$(id -g)" -v "$(pwd)/out:/out" alpine:3.22 sh -c 'echo report > /out/report.txt'
[ "$(ls -ln out/report.txt | awk '{print $3}')" = "$(id -u)" ] && echo "the file belongs to me"
```

```text
the file belongs to me
```

On **Docker Desktop** (macOS, Windows) the file sharing layer maps the owner for you, so you often do not notice the problem until the code runs on a Linux server or in CI.

On Fedora, RHEL and similar systems, **SELinux** can block access even when the owner is right. Add `:z` (shared) or `:Z` (only this container) to the mount: `-v ./data:/data:Z`. **Never** use `:Z` on system folders such as `/home` or `/usr`: it changes the labels of the host's own files.

## Security

A bind mount opens a door from the container to your host. By default, it can **write**.

- Use `:ro` whenever the container only reads.
- Mount the **smallest** folder that works. Never `/`, `/etc` or your whole home folder.
- **`/var/run/docker.sock` is special.** Whoever can use it controls Docker, and with that the host as root. `:ro` does **not** make it safe, because sending commands through a socket is not "writing a file". Give it only to tools that you trust fully.

## The path is on the Docker host

The path is looked up where the **Docker daemon** runs, not where you type the command. With a remote daemon (`docker context` or `DOCKER_HOST`), your laptop's folder does not exist there. On Docker Desktop, only folders in the **file sharing** settings can be mounted. Your home folder normally is.

On macOS and Windows, bind mounts are also **slower** than volumes, because each file access goes through the virtual machine border. Keep big folders such as `node_modules` in a volume. On Windows, keep the project inside the WSL 2 file system.

## Common mistakes

- **A missing `./`.** `-v site:/data` is a named volume, not your folder.
- **Bind mounts in production for code.** The server then runs whatever is in that folder, not the tested image.
- **Mounting your project over the folder with the build output.** The result of `npm run build` in the image disappears.
- **Leaving out `:ro`.** A bug in the container can delete your files.

## Clean up

```bash
docker rm -f bind-web bind-dev bind-conf
```

---
← [Sharing data between containers](03-sharing-data-between-containers.md) | [Section overview](README.md) · [Quick view](notes.md) | [Volumes vs bind mounts](05-volumes-vs-bind-mounts.md) →

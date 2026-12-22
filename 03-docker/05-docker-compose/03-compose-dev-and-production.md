# Compose for development and production (my addition)

> Part of **Docker Compose** (GeeksforGeeks Docker tutorial, section 5). Notes are in my own words.

## The problem

Development and production need different things from the same app:

| | Development | Production |
|---|---|---|
| Code | Changes appear at once | Fixed inside the image |
| Image | Dev stage with tools | Small stage, non-root |
| Restart after a crash | Not needed | Yes |
| Secrets | Fake values | Real, from files |
| Copies | 1 | 2 or more |
| Limits for memory, CPU, logs | Not needed | Yes |

Do not copy the whole file. Keep one **base** file, and put only the differences in small extra files:

```text
compose.yaml            base, shared by all
compose.override.yaml   development, loaded automatically
compose.prod.yaml       production, loaded only with -f
```

## The app

```js
// file: api/server.js
const http = require("node:http");
const os = require("node:os");
const fs = require("node:fs");

const message = "version 1";
const keyFile = "/run/secrets/api_key";
const hasKey = fs.existsSync(keyFile) && fs.readFileSync(keyFile, "utf8").trim().length > 0;

http.createServer((req, res) => {
  res.end(`${message} mode=${process.env.APP_MODE} secret=${hasKey} host=${os.hostname()}\n`);
}).listen(3000, "0.0.0.0", () => console.log("api started"));

process.on("SIGTERM", () => process.exit(0));
```

```dockerfile
# file: api/Dockerfile
FROM node:22-alpine AS base
WORKDIR /app
COPY server.js .

FROM base AS dev
CMD ["node", "--watch", "server.js"]

FROM base AS prod
ENV NODE_ENV=production
USER node
CMD ["node", "server.js"]
```

```nginx
# file: web.conf
server {
    listen 80;
    location / {
        proxy_pass http://api:3000;
    }
}
```

## The three files

```yaml
# file: compose.yaml
name: cmp-ship
services:
  web:
    image: nginx:1.29-alpine
    volumes:
      - ./web.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      api:
        condition: service_healthy

  api:
    build:
      context: ./api
    environment:
      APP_MODE: base
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/"]
      interval: 5s
      timeout: 3s
      start_period: 15s
      start_interval: 1s

  smoke:
    image: alpine:3.22
    profiles: [tools]
    command: ["wget", "-qO-", "http://web/"]
```

```yaml
# file: compose.override.yaml
services:
  web:
    ports:
      - "8110:80"
  api:
    build:
      target: dev
    environment:
      APP_MODE: development
    develop:
      watch:
        - action: sync
          path: ./api/server.js
          target: /app/server.js
        - action: rebuild
          path: ./api/Dockerfile
```

```yaml
# file: compose.prod.yaml
services:
  web:
    ports:
      - "8111:80"
    restart: unless-stopped
  api:
    image: yourname/cmp-api:${TAG:-1.0}
    build:
      target: prod
    environment:
      APP_MODE: production
    secrets:
      - api_key
    restart: unless-stopped
    read_only: true
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: "0.50"
          memory: 128M
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

secrets:
  api_key:
    file: ./secrets/api_key.txt
```

### How files are merged

| Kind of setting | What happens |
|---|---|
| One value (`image`, `command`, `restart`) | The later file wins |
| Key-value (`environment`, `labels`) | Merged by key, the later file wins |
| Mounts (`volumes`) | Merged by the path in the container |
| Lists (`ports`, `expose`, `dns`) | **Added together** |

`ports` is the trap: if the base publishes 8110 and production adds 8111, you get **both**. That is why the base file here has no `ports`. (The tags `!override` and `!reset` can replace or remove a value.)

All relative paths are read from the folder of the **first** file. Always look at the result with `config`:

```bash
mkdir -p secrets && printf 'not-a-real-key' > secrets/api_key.txt
echo "dev:";  docker compose config | grep -E 'APP_MODE|target: (dev|prod)|published|replicas'
echo "prod:"; docker compose -f compose.yaml -f compose.prod.yaml config | grep -E 'APP_MODE|target: (dev|prod)|published|replicas'
```

```text
dev:
      APP_MODE: development
      target: dev
        published: "8110"
prod:
      replicas: 3
      APP_MODE: production
      target: prod
        published: "8111"
```

As soon as you use `-f`, `compose.override.yaml` is **not** loaded by itself any more. That is what we want on a server.

## Development: watch

`docker compose watch` (or `up --watch`) looks at your files and updates the containers:

| Action | What it does | Use for |
|---|---|---|
| `sync` | Copies the changed file into the container | Code, when the app reloads by itself |
| `sync+restart` | Copies, then restarts the container | Config files such as `nginx.conf` |
| `sync+exec` | Copies, then runs a command inside | `nginx -s reload` |
| `rebuild` | Builds the image and replaces the container | `package.json`, `Dockerfile` |

Normally you run it in a second terminal. Here it runs in the background, so we can see it work:

```bash
docker compose up -d --build --wait > /dev/null 2>&1
curl -s --retry 10 --retry-delay 1 --retry-connrefused --retry-all-errors http://localhost:8110 | cut -d' ' -f1-3

docker compose watch --no-up > watch.log 2>&1 &
watcher=$!
until grep -qi 'watch enabled' watch.log; do sleep 0.5; done
sed 's/version 1/version 2/' api/server.js > tmp.js && cat tmp.js > api/server.js
for i in $(seq 1 30); do
  curl -s http://localhost:8110 | grep 'version 2' | cut -d' ' -f1-3 && break
  sleep 1
done
kill $watcher
```

```text
version 1 mode=development
version 2 mode=development
```

We did not rebuild or restart anything: Compose copied the file, and `node --watch` reloaded it.

**Watch or bind mount?** A bind mount (`./api:/app`) also shows changes at once, and it is simple. But it hides the `node_modules` of the image behind the folder from your laptop, and can be slow on Mac and Windows. Watch copies only what you list. It works for services with `build:`, and the user in the container must be allowed to write to the target folder (the dev stage here runs as root).

## Profiles: optional services

A service with `profiles` does not start with a normal `up`. Good for database admin pages, test runners and debug tools.

```bash
docker compose ps --services | sort
docker compose run --rm smoke 2>/dev/null | cut -d' ' -f1-3
docker compose --profile tools config --services | sort
```

```text
api
web
version 2 mode=development
api
smoke
web
```

- `docker compose --profile tools up -d` starts the normal services **and** the `tools` ones.
- Naming the service (`docker compose run smoke`) works without the flag.

## Production: copies, limits, secrets

```bash
docker compose down 2>/dev/null
prod="docker compose -f compose.yaml -f compose.prod.yaml"
$prod up -d --build --wait > /dev/null 2>&1
$prod ps --format '{{.Service}} {{.State}}' | sort
curl -s --retry 10 --retry-delay 1 --retry-connrefused --retry-all-errors http://localhost:8111 | cut -d' ' -f1-4
echo "different hosts in 12 requests:"
for i in $(seq 1 12); do curl -s http://localhost:8111; done | grep -o 'host=.*' | sort -u | wc -l | tr -d ' '
```

```text
api running
api running
api running
web running
version 2 mode=production secret=true
different hosts in 12 requests:
3
```

### Scaling

Three copies answer in turn. `docker compose up -d --scale api=5` changes the number by hand. Rules:

- A scaled service must not have a fixed host port or a `container_name`, because only one container can own them. Put a proxy in front, like `web` here.
- The service must be **stateless**: sessions and files go to a database, Redis or object storage.
- nginx looks up `api` **once, at start**. After scaling, run `docker compose exec web nginx -s reload`, or nginx will not know the new copies.
- All copies are on **one machine**. If it dies, everything is down.

### Restart policies

| Policy | After a crash | After the Docker daemon restarts |
|---|---|---|
| `"no"` (default) | Stays down | Stays down |
| `on-failure:5` | Restarts if the exit code is not 0, at most 5 times | Stays down |
| `always` | Restarts | Starts, **even if you stopped it by hand** |
| `unless-stopped` | Restarts | Starts, unless you stopped it by hand |

`unless-stopped` is a good choice for servers. End the main process from inside, and Docker brings the container back:

```bash
docker compose -f compose.yaml -f compose.prod.yaml exec -T --index 1 api kill 1
until [ "$(docker inspect -f '{{.RestartCount}} {{.State.Running}}' cmp-ship-api-1)" = "1 true" ]; do sleep 0.5; done
docker inspect -f 'restarts={{.RestartCount}} running={{.State.Running}}' cmp-ship-api-1
```

```text
restarts=1 running=true
```

Restart policies react to a **stopped** process. An `unhealthy` container that still runs is not restarted by plain Docker.

### Secrets

A secret is mounted as a file in `/run/secrets/<name>`, only in the services that list it:

```bash
prod="docker compose -f compose.yaml -f compose.prod.yaml"
$prod exec -T api sh -c 'ls /run/secrets; env | grep -c not-a-real-key || true'
$prod exec -T web sh -c 'ls /run/secrets 2>/dev/null || echo "web has no secrets"'
```

```text
api_key
0
web has no secrets
```

Why not just `environment:`? Variables show up in `docker inspect`, in crash reports and in child processes. Files do not. Many official images support this with a `_FILE` ending, such as `POSTGRES_PASSWORD_FILE: /run/secrets/db_password`.

Know the limit: with plain Compose the secret is still a **normal file on the server**, mounted into the container. Keep it out of Git, and protect it with file permissions. If the container runs as a non-root user, that user must be able to read the file.

## Deploying to one server

A simple and common way:

```bash
# no-run  (needs a server and a registry)
# in CI: build the image once and push it with a version tag
docker compose -f compose.yaml -f compose.prod.yaml build api
docker compose -f compose.yaml -f compose.prod.yaml push api

# on the server: get the new version and apply it
export TAG=1.1
docker compose -f compose.yaml -f compose.prod.yaml pull
docker compose -f compose.yaml -f compose.prod.yaml up -d --no-build --wait
# to roll back: set the old TAG and run the last command again
```

Set `COMPOSE_FILE=compose.yaml:compose.prod.yaml` on the server, and you do not have to type `-f` every time.

Compose replaces containers, it does not do real **rolling updates**, so expect a short break. If you need zero downtime, many machines or automatic scaling, move to a managed service such as AWS ECS, or to Kubernetes.

## Common mistakes

- Running plain `docker compose up` on the server: it loads the **development** override. Use `-f`, or do not copy that file to the server.
- Bind-mounting the source code in production. The image should be complete.
- Publishing the database port to the whole internet. Docker writes its own firewall rules, so `ufw` may not block it. Leave out `ports`, or use `"127.0.0.1:5432:5432"`.
- No log limits. The default `json-file` logs grow until the disk is full.
- Using `latest` in production, so you cannot roll back.
- No backup of the volumes. See [Docker volumes](../09-docker-volumes/README.md).

## Clean up

`--rmi local` removes the images that Compose built.

```bash
docker compose -f compose.yaml -f compose.prod.yaml down -v --rmi local
```

---
← [Running a multi-container application](02-multi-container-application.md) | [Section overview](README.md) · [Quick view](notes.md)

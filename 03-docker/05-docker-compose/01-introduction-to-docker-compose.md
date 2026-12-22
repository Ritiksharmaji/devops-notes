# Introduction to Docker Compose

> Part of **Docker Compose** (GeeksforGeeks Docker tutorial, section 5). Notes are in my own words.

## What it is

**Docker Compose** runs an app made of many containers from **one YAML file**. You describe the containers, networks and volumes you want. One command creates them all, and one command removes them.

```text
compose.yaml  --docker compose up-->  containers + network + volumes  (one "project")
```

## Why it exists

Without Compose, a website with a cache needs something like this, in the right order, on every machine:

```bash
# no-run  (only to show the long way)
docker network create shop
docker volume create cache-data
docker run -d --name cache --network shop -v cache-data:/data redis:8-alpine
docker run -d --name web --network shop -p 8100:80 nginx:1.29-alpine
```

With Compose, all of this is in a file in Git. A new teammate runs `docker compose up`.

| | `docker run` | Docker Compose | Kubernetes |
|---|---|---|---|
| Containers | One at a time | Many, together | Many, on many machines |
| Written as | Commands | One YAML file | Many YAML files |
| Good for | Quick tests | Development, CI, one small server | Large production systems |

### Old and new

| Old tutorials | Now |
|---|---|
| `docker-compose up` (a separate Python tool, v1) | `docker compose up` (a plugin of the Docker CLI) |
| `version: "3.8"` at the top | Remove it. It is ignored and gives a warning |
| `docker-compose.yml` | `compose.yaml` is preferred, the old name still works |
| `links:` | Not needed. Services find each other by name |

## A first Compose file

```html
<!-- file: site/index.html -->
<h1>Hello from Compose</h1>
```

```yaml
# file: compose.yaml
name: cmp-intro            # project name, used as a prefix

services:                  # the containers
  web:
    image: nginx:1.29-alpine
    ports:
      - "8100:80"          # host:container
    volumes:
      - ./site:/usr/share/nginx/html:ro
    depends_on:
      - cache
    networks: [front, back]

  cache:
    image: redis:8-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - cache-data:/data   # a named volume
    networks: [back]

networks:
  front:
  back:

volumes:
  cache-data:
```

The file has three main parts:

- **`services`**: each service is a kind of container. It can run as one or more copies.
- **`networks`**: who can talk to whom. If you leave this out, Compose makes one `default` network for all services.
- **`volumes`**: named volumes that keep data. A named volume must be listed here at the top level.

Start it. `-d` means in the background, and `--wait` returns when the services are running (or healthy, if they have a health check):

```bash
docker compose up -d --wait --quiet-pull 2>&1 | tail -2
docker compose ps --format 'table {{.Name}}\t{{.Service}}\t{{.State}}\t{{.Ports}}'
curl -s --retry 10 --retry-delay 1 --retry-connrefused --retry-all-errors http://localhost:8100
```

```text
 Container cmp-intro-cache-1 Healthy
 Container cmp-intro-web-1 Healthy
NAME                SERVICE   STATE     PORTS
cmp-intro-cache-1   cache     running   6379/tcp
cmp-intro-web-1     web       running   0.0.0.0:8100->80/tcp, [::]:8100->80/tcp
<h1>Hello from Compose</h1>
```

Container names follow the pattern **project-service-number**. If you do not set `name:`, the project name is the folder name.

## Services talk by name

Compose networks have a built-in DNS. The **service name is the host name**:

```bash
docker compose exec -T web sh -c 'printf "PING\r\n" | nc -w 1 cache 6379'
docker network ls --filter name=cmp-intro --format '{{.Name}}' | sort
docker volume ls --filter name=cmp-intro --format '{{.Name}}'
```

```text
+PONG
cmp-intro_back
cmp-intro_front
cmp-intro_cache-data
```

Two rules to remember:

- Between containers use `cache:6379`: the service name and the **container** port. `localhost` inside a container means that container itself.
- `ports:` is only for access **from outside**, such as your browser. The cache has no `ports:`, so it is not published to the host, but `web` can still reach it.

## Changing the file

Edit `compose.yaml` and run `docker compose up -d` again. Compose compares, and recreates only the services that changed. Note that `docker compose restart` does **not** read your changes.

```bash
printf 'services:\n  web:\n    environment:\n      COLOR: blue\n' > extra.yaml
docker compose -f compose.yaml -f extra.yaml up -d --wait 2>&1 | grep -E 'Recreated|Running' | sed 's/^ *//' | sort
```

```text
Container cmp-intro-cache-1 Running
Container cmp-intro-web-1 Recreated
```

Only `web` was recreated. (`-f a -f b` merges two files; more in [topic 3](03-compose-dev-and-production.md).)

## Main commands

| Command | What it does |
|---|---|
| `docker compose up -d` | Create and start everything, or apply changes |
| `docker compose up -d --build` | The same, and build the images first |
| `docker compose ps` | List the containers (`-a` shows stopped ones) |
| `docker compose logs -f api` | Follow the logs of one service |
| `docker compose exec api sh` | Run a command in a **running** container |
| `docker compose run --rm api npm test` | Start a **new** container for one task |
| `docker compose stop` / `start` | Stop and start, keep the containers |
| `docker compose restart api` | Restart one service |
| `docker compose build` / `pull` | Build or download the images |
| `docker compose config` | Print the final file after variables and merging |
| `docker compose ls` | List the projects on this machine |
| `docker compose down` | Remove containers and networks, **keep** the volumes |
| `docker compose down -v` | Also remove the volumes. **The data is gone** |

## Common service options

| Option | Example | Meaning |
|---|---|---|
| `image` | `postgres:17-alpine` | Use a ready image |
| `build` | `./api` | Build from a Dockerfile |
| `ports` | `"8080:80"` | Publish a port on the host |
| `environment` | `NODE_ENV: production` | Set variables |
| `env_file` | `./api.env` | Read variables from a file |
| `volumes` | `data:/var/lib/data` | Mount a volume or a folder |
| `depends_on` | `[db]` | Start order |
| `command` | `["npm", "run", "dev"]` | Replace the `CMD` of the image |
| `healthcheck` | `test: [...]` | How to test that it is ready |
| `restart` | `unless-stopped` | What to do when it stops |
| `networks` | `[back]` | Which networks to join |

Put port pairs in **quotes**, so YAML always reads them as text.

## Environment files: two different things

This confuses nearly everyone:

| | `.env` file | `env_file:` option |
|---|---|---|
| Used for | Filling `${...}` **in the Compose file** | Variables **inside the container** |
| Loaded | Automatically, from the project folder | Only when you list it |
| Reaches the container? | Not by itself | Yes |

```ini
# file: .env
REDIS_TAG=8-alpine
SHOP_NAME=from-dotenv
```

```ini
# file: app.env
LOG_LEVEL=debug
COLOR=green
```

```yaml
# file: env.yaml
name: cmp-env
services:
  app:
    image: redis:${REDIS_TAG:?set REDIS_TAG in .env}
    env_file: ./app.env
    environment:
      COLOR: blue
      SHOP: ${SHOP_NAME:-default-shop}
    command: ["sh", "-c", "echo COLOR=$$COLOR SHOP=$$SHOP LOG_LEVEL=$$LOG_LEVEL SHOP_NAME=[$$SHOP_NAME]"]
```

```bash
docker compose -f env.yaml run --rm app 2>/dev/null
SHOP_NAME=from-shell docker compose -f env.yaml run --rm app 2>/dev/null
docker compose -f env.yaml down -v 2>/dev/null
```

```text
COLOR=blue SHOP=from-dotenv LOG_LEVEL=debug SHOP_NAME=[]
COLOR=blue SHOP=from-shell LOG_LEVEL=debug SHOP_NAME=[]
```

- `COLOR` is `blue`: `environment` wins over `env_file`.
- `SHOP_NAME` from `.env` is empty inside the container. It was only used to fill in `SHOP`.
- A variable in your shell wins over `.env`.
- `${X:-value}` gives a default. `${X:?message}` stops with an error if `X` is missing.
- `$$` means a real `$`, so that the shell in the container reads the variable, not Compose.

Keep real `.env` files out of Git. Commit an `.env.example` without real values.

## down keeps your data, down -v does not

```bash
docker compose exec -T cache redis-cli set visits 7
docker compose down 2>/dev/null
docker compose up -d --wait 2>/dev/null
docker compose exec -T cache redis-cli get visits
```

```text
OK
7
```

New containers, same data, because the named volume stayed.

## Common mistakes

- Using `localhost` to reach another service. Use the service name.
- Using the **host** port between containers. With `"5433:5432"`, other services still connect to `db:5432`.
- Tabs in the YAML file. Only spaces are allowed.
- Changing the code of a `build:` service and running `up` without `--build`: the old image is used.
- Running `down -v` out of habit, and losing the local database.
- Setting `container_name:`. The name must be unique on the machine, and you cannot scale the service.

## Clean up

```bash
docker compose down -v
```

---
[Section overview](README.md) · [Quick view](notes.md) | [Running a multi-container application](02-multi-container-application.md) →

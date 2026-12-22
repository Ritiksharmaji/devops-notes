# Running a multi-container application

> Part of **Docker Compose** (GeeksforGeeks Docker tutorial, section 5). Notes are in my own words.

## What we build

A small to-do app with a real structure: a web server, an API and a database.

```text
browser --8101--> web (nginx) --/api/--> api (Node) --> db (Postgres) --> volume
                  [ front network ]     [ front + back ]    [ back network ]

start order:  db healthy --> migrate runs and ends --> api healthy --> web
```

| Service | Image | Published? | Job |
|---|---|---|---|
| `web` | nginx | Yes, 8101 | Serves the page, forwards `/api/` |
| `api` | Built by us | No | Reads and writes the to-dos |
| `migrate` | postgres (only for `psql`) | No | Creates the table, then exits |
| `db` | postgres | No | Stores the data |

Only one port is open to the outside. The browser calls `/api/...` on the same address, so there is no CORS problem.

## The API

```js
// file: api/server.js
const http = require("node:http");
const { Pool } = require("pg");

// pg reads PGHOST, PGUSER, PGPASSWORD and PGDATABASE by itself
const pool = new Pool({ max: 5 });
// without this, a lost idle connection would crash the process
pool.on("error", (err) => console.error("db connection lost:", err.message));

const server = http.createServer(async (req, res) => {
  const send = (code, body) => {
    res.writeHead(code, { "Content-Type": "application/json" });
    res.end(JSON.stringify(body));
  };
  try {
    if (req.url === "/health") {
      await pool.query("SELECT 1");
      return send(200, { status: "ok" });
    }
    if (req.url === "/api/todos" && req.method === "GET") {
      const { rows } = await pool.query("SELECT id, title FROM todos ORDER BY id");
      return send(200, rows);
    }
    if (req.url === "/api/todos" && req.method === "POST") {
      let body = "";
      for await (const chunk of req) body += chunk;
      const { rows } = await pool.query(
        "INSERT INTO todos (title) VALUES ($1) RETURNING id, title", [JSON.parse(body).title]);
      return send(201, rows[0]);
    }
    send(404, { error: "not found" });
  } catch (err) {
    console.error(err.message);
    send(500, { error: "server error" });
  }
});

server.listen(3000, "0.0.0.0", () => console.log("api on 3000"));
process.on("SIGTERM", () => server.close(() => pool.end().then(() => process.exit(0))));
```

```dockerfile
# file: api/Dockerfile
FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
COPY server.js .
USER node
CMD ["node", "server.js"]
```

```bash
echo '{ "name": "todo-api", "private": true, "dependencies": { "pg": "^8.16.0" } }' > api/package.json
printf 'node_modules\n' > api/.dockerignore
docker run --rm -v "$PWD/api":/app -w /app -e npm_config_cache=/tmp/npm node:22-alpine \
  npm install --package-lock-only --silent
ls -A api
```

## The web server and the migration

```nginx
# file: web/default.conf
server {
    listen 80;
    root /usr/share/nginx/html;

    location /api/ {
        proxy_pass http://api:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```html
<!-- file: web/index.html -->
<h1>To-do</h1>
<ul id="list"></ul>
<script>
  fetch("/api/todos").then(r => r.json()).then(todos => {
    for (const t of todos) {
      const li = document.createElement("li");
      li.textContent = t.title;
      document.getElementById("list").append(li);
    }
  });
</script>
```

```bash
mkdir -p db
cat > db/001_todos.sql <<'SQL'
CREATE TABLE IF NOT EXISTS todos (
  id    SERIAL PRIMARY KEY,
  title TEXT NOT NULL
);
SQL
```

## The Compose file

```ini
# file: .env
# local values only, never real ones
DB_USER=todo
DB_PASSWORD=local-only
DB_NAME=todo
```

```yaml
# file: compose.yaml
name: cmp-todo

# a YAML anchor: write the shared settings once
x-db-client: &db-client
  PGHOST: db
  PGUSER: ${DB_USER}
  PGPASSWORD: ${DB_PASSWORD}
  PGDATABASE: ${DB_NAME}

services:
  web:
    image: nginx:1.29-alpine
    ports:
      - "8101:80"
    volumes:
      - ./web/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./web/index.html:/usr/share/nginx/html/index.html:ro
    depends_on:
      api:
        condition: service_healthy
    networks: [front]

  api:
    build: ./api
    environment: *db-client
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/health"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 15s
      start_interval: 1s
    depends_on:
      db:
        condition: service_healthy
      migrate:
        condition: service_completed_successfully
    networks: [front, back]

  migrate:
    image: postgres:17-alpine
    environment: *db-client
    command: ["psql", "-v", "ON_ERROR_STOP=1", "-f", "/sql/001_todos.sql"]
    volumes:
      - ./db:/sql:ro
    tmpfs:
      - /var/lib/postgresql/data   # see the note below
    depends_on:
      db:
        condition: service_healthy
    networks: [back]

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 30s
      start_interval: 1s
    networks: [back]

networks:
  front:
  back:
    internal: true

volumes:
  db-data:
```

`internal: true` means that containers with only this network have no way out to the internet.

Why `tmpfs` in `migrate`? The Postgres image has a `VOLUME` line, so every container of it gets an **anonymous volume**, even one that only runs `psql`. A plain `docker compose down` leaves these behind. With a `tmpfs` (memory) mount on that path, none is made.

**Postgres 18 changed the data path.** From version 18, the official image expects the volume at `/var/lib/postgresql`, not `/var/lib/postgresql/data`.

## Run it

```bash
docker compose config --quiet && echo "file is valid"
docker compose up -d --build 2>&1 | grep -E 'Healthy|Exited|Started' | sed 's/^ *//' | awk '{print $2, $3}'
docker compose ps -a --format 'table {{.Service}}\t{{.Status}}'
```

```text
file is valid
cmp-todo-db-1 Started
cmp-todo-db-1 Healthy
cmp-todo-migrate-1 Started
cmp-todo-migrate-1 Exited
cmp-todo-api-1 Started
cmp-todo-api-1 Healthy
cmp-todo-web-1 Started
SERVICE   STATUS
api       Up 1 second (healthy)
db        Up 3 seconds (healthy)
migrate   Exited (0) 2 seconds ago
web       Up Less than a second
```

`migrate` is `Exited (0)`, and that is correct: it did its job and stopped. Use the app:

```bash
api=http://localhost:8101/api/todos
curl -s --retry 10 --retry-delay 1 --retry-connrefused --retry-all-errors $api; echo
curl -s -X POST -H 'Content-Type: application/json' -d '{"title":"learn compose"}' $api; echo
curl -s -X POST -H 'Content-Type: application/json' -d '{"title":"learn kubernetes"}' $api; echo
curl -s $api; echo
```

```text
[]
{"id":1,"title":"learn compose"}
{"id":2,"title":"learn kubernetes"}
[{"id":1,"title":"learn compose"},{"id":2,"title":"learn kubernetes"}]
```

## Why depends_on needs a condition

A database container is **running** after a moment, but it is **ready** only some seconds later. The short form waits only for "running":

| Form | Waits until | Use it for |
|---|---|---|
| `depends_on: [db]` or `service_started` | The container has started | Services that do not need to be ready |
| `service_healthy` | The `healthcheck` passes | Databases, caches, APIs |
| `service_completed_successfully` | The container ended with exit code 0 | Migrations, seed data |

This helps only at **startup** through Compose. If the database restarts an hour later, the API must reconnect by itself. So your code still needs retries (the `pg` pool opens new connections when needed).

### The health check options

| Option | Meaning |
|---|---|
| `test` | `["CMD", ...]` runs a program directly, `["CMD-SHELL", "..."]` uses a shell |
| `interval` | Time between checks |
| `timeout` | A check that takes longer has failed |
| `retries` | This many failures in a row means unhealthy |
| `start_period` | Time to boot. Failures in this time do not count |
| `start_interval` | Faster checks during the start period |

Why `-h 127.0.0.1` in `pg_isready`? On the very first start, the Postgres image runs a **temporary** server to create the database, and that server listens only on a local socket. A check over TCP does not get fooled by it.

The tool in `test` must exist **in the image**. Alpine images have `wget` from BusyBox, but often no `curl`.

## Check the network walls

```bash
docker compose exec -T web sh -c 'nc -z -w 2 db 5432 && echo "web can reach db" || echo "web cannot reach db"' 2>/dev/null
docker compose exec -T api sh -c 'nc -z -w 2 db 5432 && echo "api can reach db"'
```

```text
web cannot reach db
api can reach db
```

If someone breaks into `web`, the database is still one step away.

## The data survives

```bash
docker compose down 2>/dev/null
docker compose up -d --wait web 2>/dev/null
docker compose exec -T db sh -c 'psql -U $POSTGRES_USER -d $POSTGRES_DB -Atc "SELECT count(*) FROM todos"'
```

```text
2
```

## When something does not work

1. `docker compose ps -a`: which service is not `Up` or not `healthy`?
2. `docker compose logs --tail 50 api`: what does it say?
3. `docker compose config`: are the variables what you expect?
4. `docker compose exec api sh`: look around inside, test names with `nc -z db 5432`.
5. `docker inspect -f '{{json .State.Health}}' cmp-todo-db-1`: the output of the last health checks.

| Error | Likely reason |
|---|---|
| `ECONNREFUSED 127.0.0.1:5432` | The API uses `localhost` instead of `db` |
| `getaddrinfo ENOTFOUND db` | Not on the same network, or a wrong service name |
| `password authentication failed` | You changed the password, but the old volume keeps the old one |
| `dependency failed to start: container ... is unhealthy` | The health check command is wrong, or the service crashed |
| nginx: `host not found in upstream "api"` | nginx started before `api` existed |

The password trap is common: `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB` work **only when the volume is empty**. The same goes for scripts in `/docker-entrypoint-initdb.d`. That is why this example uses a `migrate` service: it runs on every `up`. So migrations must be safe to repeat (`IF NOT EXISTS`), or use a real tool such as Flyway or Prisma Migrate that remembers what it already did.

## Clean up

`--rmi local` also removes the API image that Compose built.

```bash
docker compose down -v --rmi local
```

---
← [Introduction to Docker Compose](01-introduction-to-docker-compose.md) | [Section overview](README.md) · [Quick view](notes.md) | [Compose for development and production](03-compose-dev-and-production.md) →

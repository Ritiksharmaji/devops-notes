# Connecting two containers over the same network

> Part of **Docker networking** (GeeksforGeeks Docker tutorial, section 7). Notes are in my own words.

## The rule

**Same user-defined network + container name = connection.** No published port, no IP address, no `--link`.

```text
             network: net4-app
         +--------------------------------------+
browser --> net4-api  --- net4-redis:6379 -->  net4-redis
         |  (-p 8145:3000)         (nothing published)
         +--------------------------------------+
```

Below, a small Node API counts visits in Redis. Only the API is open to the host.

## Step 1: network and Redis

```bash
docker network create net4-app >/dev/null
docker run -d --name net4-redis --network net4-app redis:8-alpine >/dev/null
docker exec net4-redis redis-cli --raw ping
```

```text
PONG
```

## Step 2: the API

It speaks to Redis with a plain socket, so there is nothing to install. The host name comes from an **environment variable**.

```js
// file: server.js
const http = require("node:http");
const net = require("node:net");
const host = process.env.REDIS_HOST;

function incr() {
  return new Promise((resolve, reject) => {
    const s = net.connect(6379, host, () => s.write("INCR visits\r\n"));
    s.once("data", (d) => { s.end(); resolve(d.toString().trim().slice(1)); });
    s.once("error", reject);
  });
}

http.createServer(async (req, res) => {
  try {
    res.end(`visit ${await incr()}\n`);
  } catch (e) {
    res.statusCode = 500;
    res.end(`${e.code} ${host}\n`);
  }
}).listen(3000, "0.0.0.0");
```

```bash
docker run -d --name net4-api --network net4-app -p 8145:3000 \
  -e REDIS_HOST=net4-redis \
  -v "$PWD/server.js:/app/server.js:ro" \
  node:22-alpine node /app/server.js >/dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8145
curl -s http://localhost:8145
```

```text
visit 1
visit 2
```

`net4-redis` was resolved by Docker's DNS server. Redis has no published port, so the host and the internet can't reach it through a port of this machine.

## Step 3: prove that the IP does not matter

Replace Redis with a new container. The name stays, so the API keeps working with no change.

```bash
docker rm -f net4-redis >/dev/null
curl -s http://localhost:8145
docker run -d --name net4-redis --network net4-app redis:8-alpine >/dev/null
until docker exec net4-redis redis-cli ping >/dev/null 2>&1; do sleep 0.3; done
curl -s http://localhost:8145
```

```text
ENOTFOUND net4-redis
visit 1
```

While Redis was gone, its name did not exist. After that the count starts at 1, because there was no volume for the data. Real apps should **retry** the connection, as the other side may restart at any time.

## Step 4: on different networks it fails

```bash
docker network create net4-other >/dev/null
docker run --rm --network net4-other alpine:3.22 nc -z -w 2 net4-redis 6379 2>&1 || echo "not reachable"
```

```text
nc: bad address 'net4-redis'
not reachable
```

Docker blocks traffic between bridge networks. That is the isolation you want between projects.

## The same thing with Compose

This is how you will do it in real work. Compose creates the network, and the **service name** is the host name. Here there are two networks, so the proxy can't touch the database directly.

```yaml
# file: compose.yaml
name: net4-demo
services:
  proxy:
    image: nginx:1.29-alpine
    networks: [front]
  api:
    image: node:22-alpine
    command: node /app/server.js
    environment:
      REDIS_HOST: cache
    volumes:
      - ./server.js:/app/server.js:ro
    networks: [front, back]
  cache:
    image: redis:8-alpine
    networks: [back]
networks:
  front:
  back:
    internal: true
```

```bash
docker compose up -d --quiet-pull 2>/dev/null
docker compose exec -T proxy curl -s --retry 10 --retry-connrefused --retry-delay 1 http://api:3000
docker compose exec -T proxy nc -z -w 2 cache 6379 2>&1 || echo "proxy cannot reach cache"
```

```text
visit 1
nc: bad address 'cache'
proxy cannot reach cache
```

```text
proxy --front--> api --back (internal)--> cache
proxy ---------------- X ---------------> cache
```

If someone breaks into the proxy, the database is still one step away.

## When it does not connect: a checklist

| Check | Command |
|---|---|
| Are both containers running? | `docker ps -a` |
| Are they on the same network? | `docker network inspect <network>` |
| Does the name resolve? | `docker exec api getent hosts db` |
| Is the port open? | `docker exec api nc -zv db 5432` |
| Does the app listen on `0.0.0.0`? | `docker exec db netstat -ltn` |
| What does the server say? | `docker logs db` |

How to read the error:

| Error | Usual meaning |
|---|---|
| `ENOTFOUND`, `EAI_AGAIN`, "bad address" | DNS problem: wrong name, or not the same network |
| `ECONNREFUSED` | Name is fine, but nothing listens on that port (not ready, wrong port, or bound to 127.0.0.1) |
| Timeout | Traffic is dropped: wrong network or a firewall |

## Common mistakes

- Using the **published** port between containers. With `-p 5433:5432`, other containers still use `db:5432`. The host port is only for the host side.
- `localhost` as the database host.
- Using `--link`. It is a legacy feature; a shared network does the job.
- Assuming "started" means "ready". Use a healthcheck with `depends_on: condition: service_healthy`, plus retries in the app.
- Calling `http://api:3000` from **browser** code. The browser runs on the user's machine, outside Docker's DNS. It needs the public address.

## Clean up

```bash
docker compose down
docker rm -f net4-api net4-redis
docker network rm net4-app net4-other
```

---

← [Creating a network and connecting a container](03-create-network-and-connect-container.md) | [Section overview](README.md) · [Quick view](notes.md) | [Default bridge networking](05-default-bridge-networking.md) →

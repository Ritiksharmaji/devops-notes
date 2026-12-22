# Docker ports

> Part of **Docker networking** (GeeksforGeeks Docker tutorial, section 7). Notes are in my own words.

## The problem

A web server in a container listens on port 80 **of the container**. Your browser knows only the ports of the **host**. **Publishing** a port joins the two.

```text
browser -> localhost:8140 (host port) -> Docker -> container:80 (container port)
```

## EXPOSE is not publish

This is the most common confusion, and a favourite interview question.

| | `EXPOSE 80` (Dockerfile) | `-p 8140:80` (docker run) |
|---|---|---|
| What it is | A note: "this app listens on 80" | A real mapping |
| Opens a host port? | **No** | **Yes** |
| Needed for container-to-container traffic? | No | No |
| Has an effect with | `-P` (publish all exposed ports) | always |

See it: nginx has `EXPOSE 80` in its image, but without `-p` nothing opens on the host.

```bash
docker image inspect -f '{{json .Config.ExposedPorts}}' nginx:1.29-alpine
docker run -d --name net2-exposed nginx:1.29-alpine >/dev/null
echo "published: [$(docker port net2-exposed)]"
```

```text
{"80/tcp":{}}
published: []
```

## Publishing with -p

The order is always **host first, container second**.

```bash
docker run -d --name net2-web -p 8141:80 nginx:1.29-alpine >/dev/null
docker port net2-web
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8141 | grep "<title>"
```

```text
80/tcp -> 0.0.0.0:8141
80/tcp -> [::]:8141
<title>Welcome to nginx!</title>
```

`0.0.0.0` means **every IPv4 address of the host**, and `[::]` means every IPv6 address. So other machines may reach it too.

All forms:

| Flag | Meaning |
|---|---|
| `-p 8141:80` | Host 8141 → container 80, on all host addresses |
| `-p 127.0.0.1:8141:80` | Only this machine can use it |
| `-p 192.168.1.10:8141:80` | Only on that host address |
| `-p 80` | Container 80 → a random free host port |
| `-p 5353:53/udp` | UDP. The default is TCP |
| `-p 53:53/tcp -p 53:53/udp` | Both protocols need two flags |
| `-p 9000-9005:9000-9005` | A range |
| `-P` | Every `EXPOSE`d port → random free host ports |

With `-P`, ask Docker which port it chose:

```bash
docker run -d --name net2-random -P nginx:1.29-alpine >/dev/null
docker port net2-random 80
```

```text
0.0.0.0:32768
[::]:32768
```

In a Compose file the same thing is:

```yaml
services:
  web:
    image: nginx:1.29-alpine
    ports:
      - "127.0.0.1:8141:80"   # always quote port mappings
```

## Bind to 127.0.0.1 unless others need it

For a database, an admin page, or an app behind a reverse proxy on the same host, publish on loopback only.

```bash
docker run -d --name net2-local -p 127.0.0.1:8142:80 nginx:1.29-alpine >/dev/null
docker port net2-local
curl -s -o /dev/null -w "%{http_code}\n" --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://127.0.0.1:8142
```

```text
80/tcp -> 127.0.0.1:8142
200
```

Even better for a database: **publish nothing**. The API reaches it over the shared Docker network.

## Warning: published ports bypass ufw

On a Linux server many people do this and feel safe:

```bash
# no-run  (Linux server example)
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw enable
docker run -d -p 5432:5432 postgres:17-alpine   # reachable from the internet!
```

`ufw status` does not list 5432, but **the port is open**. Why:

1. Docker writes its own NAT rules in the firewall.
2. A packet for 5432 is redirected to the container **before** it reaches the `INPUT` chain.
3. ufw's rules are in `INPUT`, so they never see the packet.

What to do:

| Fix | When |
|---|---|
| Don't publish the port | Only other containers need it |
| `-p 127.0.0.1:5432:5432` | Only the host needs it (use an SSH tunnel from your laptop) |
| Cloud firewall or security group | Always, on a cloud server. It works outside the machine |
| Rules in the **`DOCKER-USER`** chain | You must filter by source IP on the host itself |

```bash
# no-run  (Linux host; eth0 is the internet-facing card)
sudo iptables -I DOCKER-USER -i eth0 ! -s 203.0.113.10 -j DROP
```

Docker checks `DOCKER-USER` before its own rules. At that point the destination is already rewritten, so a plain `--dport` matches the **container** port, not the host port. Don't "solve" it with `"iptables": false` in the daemon config; that breaks container networking.

Older engines (before 28.0) had one more gap: a machine on the same local network could reach ports published on `127.0.0.1`. Keep Docker updated.

## The app must listen on 0.0.0.0

Port mapping sends traffic to the container's `eth0`. If the app listens only on the container's own `127.0.0.1`, nothing answers. Many dev servers do this by default.

```bash
docker run -d --name net2-wrong -p 8143:8000 python:3.13-alpine python -m http.server 8000 --bind 127.0.0.1 >/dev/null
docker run -d --name net2-right -p 8144:8000 python:3.13-alpine python -m http.server 8000 --bind 0.0.0.0 >/dev/null
curl -s -o /dev/null -w "right: %{http_code}\n" --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8144
curl -s -m 5 -o /dev/null -w "wrong: %{http_code}\n" http://localhost:8143 || echo "wrong: connection failed"
```

```text
right: 200
wrong: 000
wrong: connection failed
```

`000` means curl got no HTTP answer. Fixes: `app.listen(3000, "0.0.0.0")` in Node, `vite --host`, `flask run --host=0.0.0.0`, `server.address=0.0.0.0` in Spring Boot if you changed it.

So `0.0.0.0` **inside** the container is right, and `127.0.0.1` on the **host** side of `-p` is the safe choice. They are two different places.

## One host port, one container

```bash
docker run -d --name net2-clash -p 8141:80 nginx:1.29-alpine 2>&1 | grep -o "Bind for.*allocated" || true
```

```text
Bind for 0.0.0.0:8141 failed: port is already allocated
```

Pick another host port, or find the owner:

```bash
docker ps --filter publish=8141 --format '{{.Names}}  {{.Ports}}'
```

```text
net2-web  0.0.0.0:8141->80/tcp, [::]:8141->80/tcp
```

If no container owns it, some other program on the host does: `lsof -i :8141` (Mac, Linux) or `ss -ltnp` (Linux).

## Changing the port of an existing container

You can't add `-p` to a container that already exists. Remove it and run it again, or edit the Compose file and run `docker compose up -d`. This is normal: containers are meant to be replaced, and data lives in volumes.

## Common mistakes

- Swapping the numbers: `-p 80:3000` sends host **80** to container **3000**.
- Putting `-p` **after** the image name. Then it becomes an argument of the app, not of Docker.
- Expecting `EXPOSE` to open something.
- Publishing a database on all addresses "just for testing" on a server.
- Forgetting `/udp` for DNS, games or VoIP.
- Using `-p` with `--network host`. It is ignored.

## Clean up

```bash
docker rm -f net2-exposed net2-web net2-random net2-local net2-wrong net2-right
docker rm -f net2-clash 2>/dev/null || true
```

---

← [Docker networking overview](01-docker-networking-overview.md) | [Section overview](README.md) · [Quick view](notes.md) | [Creating a network and connecting a container](03-create-network-and-connect-container.md) →

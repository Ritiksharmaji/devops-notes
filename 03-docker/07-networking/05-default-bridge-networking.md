# Default bridge networking

> Part of **Docker networking** (GeeksforGeeks Docker tutorial, section 7). Notes are in my own words.

## What it is

When Docker starts, it creates one network named **`bridge`**. On a Linux host you see it as the interface **`docker0`**. Every container without a `--network` flag joins it.

It exists so that `docker run` works with no setup. Docker keeps it mainly for that and for old setups. For real projects, create your own bridge.

Two similar words, so be careful:

- **bridge driver**: the type of network.
- **`bridge` network**, or default bridge: one special network of that type.

```bash
docker network inspect -f '{{.Name}} driver={{.Driver}} subnet={{(index .IPAM.Config 0).Subnet}} if={{index .Options "com.docker.network.bridge.name"}}' bridge
```

```text
bridge driver=bridge subnet=172.17.0.0/16 if=docker0
```

## IP works, names don't

```bash
docker run -d --name net5-web nginx:1.29-alpine >/dev/null
IP=$(docker inspect -f '{{.NetworkSettings.Networks.bridge.IPAddress}}' net5-web)
echo "by IP:"
docker run --rm alpine:3.22 wget -T 3 -qO- "http://$IP" | grep "<title>"
echo "by name:"
docker run --rm alpine:3.22 wget -T 3 -qO- http://net5-web 2>&1 || true
```

```text
by IP:
<title>Welcome to nginx!</title>
by name:
wget: bad address 'net5-web'
```

The reason is the DNS setup. Compare the two `resolv.conf` files:

```bash
docker network create net5-mine >/dev/null
echo "default bridge: $(docker run --rm alpine:3.22 grep nameserver /etc/resolv.conf)"
echo "my network:     $(docker run --rm --network net5-mine alpine:3.22 grep nameserver /etc/resolv.conf)"
```

```text
default bridge: nameserver 192.168.5.1
my network:     nameserver 127.0.0.11
```

On the default bridge, the container gets a **copy of the host's DNS settings**. That server knows nothing about containers. On your own network, it gets Docker's **embedded DNS** at `127.0.0.11`.

## The old answer: --link

Before user-defined networks, people wrote `--link`. It adds a line to `/etc/hosts` of the new container.

```bash
docker run --rm --link net5-web:web alpine:3.22 wget -T 3 -qO- http://web | grep "<title>"
```

```text
<title>Welcome to nginx!</title>
```

It is **legacy**. It works in one direction, only for containers that already run. You may meet it in old tutorials; don't use it in new work.

## Why a user-defined bridge is better

| | Default `bridge` | Your own bridge |
|---|---|---|
| Find containers by name | No (only legacy `--link`) | **Yes**, built in |
| Isolation | Every container without `--network` shares it | Only containers you put there |
| Join or leave while running | You can add a network, but to leave the default bridge the docs say to recreate the container | `docker network connect` / `disconnect` |
| Settings (subnet, MTU…) | In `daemon.json`, needs a Docker restart, same for all | Per network, at creation |
| Fixed `--ip` | No | Yes, if you set the subnet |
| Used by Compose | No | Yes, one per project |

The isolation row matters for safety. On the default bridge, a test container from the internet can reach the ports of your database container, because both are there. In your own network it can't:

```bash
docker run -d --name net5-db --network net5-mine redis:8-alpine >/dev/null
DB=$(docker inspect -f '{{(index .NetworkSettings.Networks "net5-mine").IPAddress}}' net5-db)
docker run --rm alpine:3.22 nc -z -w 2 "$DB" 6379 && echo "reached" || echo "stranger on default bridge: blocked"
docker run --rm --network net5-mine alpine:3.22 nc -z -w 2 net5-db 6379 && echo "member of net5-mine: reached"
```

```text
stranger on default bridge: blocked
member of net5-mine: reached
```

Even with the exact IP, the stranger is blocked.

## Move a container off the default bridge

The clean way is to recreate it with `--network`. Without recreating, first add the new network:

```bash
docker network connect net5-mine net5-web
docker run --rm --network net5-mine alpine:3.22 wget -qO- http://net5-web | grep "<title>"
```

```text
<title>Welcome to nginx!</title>
```

It is now on both. Fix the `docker run` command or Compose file as well, or the next recreate brings the old state back.

## Changing the default bridge itself

You rarely need this. The usual reason: `172.17.0.0/16` clashes with a company VPN. On Linux, in `/etc/docker/daemon.json`:

```json
{
  "bip": "10.200.0.1/24",
  "default-address-pools": [
    { "base": "10.201.0.0/16", "size": 24 }
  ]
}
```

- `bip`: address and size of `docker0`.
- `default-address-pools`: ranges Docker uses for the networks you create.

Restart Docker after the change. Existing networks keep their old range until you recreate them.

## Common mistakes

- Trying names on the default bridge, then "fixing" it with a hard-coded IP. IPs are given out in start order, so they move.
- `docker network rm bridge`. The built-in networks can't be removed.
- Believing that containers on the default bridge are private from each other. They are not.

## Clean up

```bash
docker rm -f net5-web net5-db
docker network rm net5-mine
```

---

← [Connecting two containers over the same network](04-connect-two-containers.md) | [Section overview](README.md) · [Quick view](notes.md) | [Pi-hole home network with Docker](06-pi-hole-home-network.md) →

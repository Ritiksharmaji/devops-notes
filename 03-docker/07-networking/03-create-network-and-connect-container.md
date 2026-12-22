# Creating a network and connecting a container

> Part of **Docker networking** (GeeksforGeeks Docker tutorial, section 7). Notes are in my own words.

## Why make your own network

A network you create (a **user-defined bridge**) gives you three things the default one does not: **names** work, unrelated containers stay **out**, and you can **join and leave** while the container runs. Make one per project.

## Create and look

```bash
docker network create net3-shop
docker network ls --filter name=net3-shop
```

```text
4aba6b…
NETWORK ID     NAME        DRIVER    SCOPE
4aba…           net3-shop   bridge    local
```

No `-d` flag means `-d bridge`. Docker also picks a free subnet for you:

```bash
docker network inspect -f '{{(index .IPAM.Config 0).Subnet}} gateway {{(index .IPAM.Config 0).Gateway}}' net3-shop
```

```text
172.18.0.0/16 gateway 172.18.0.1
```

## Way 1: join when the container starts

```bash
docker run -d --name net3-web --network net3-shop nginx:1.29-alpine >/dev/null
docker network inspect -f '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}' net3-shop
```

```text
net3-web 172.18.0.2/16
```

`--network` **replaces** the default bridge. This container is only on `net3-shop`.

## Way 2: connect a running container

Start one on the default bridge, then plug it in. No restart is needed.

```bash
docker run -d --name net3-late nginx:1.29-alpine >/dev/null
docker network connect --alias assets net3-shop net3-late
docker inspect -f '{{range $name, $n := .NetworkSettings.Networks}}{{$name}} {{$n.IPAddress}}{{"\n"}}{{end}}' net3-late
```

```text
bridge 172.17.0.2
net3-shop 172.18.0.3
```

Now it has **two** network cards, one per network. `connect` adds a network; it does not remove the old one.

`--alias assets` gives it an extra DNS name on this network:

```bash
docker exec net3-web curl -s http://assets | grep "<title>"
docker exec net3-web curl -s http://net3-late | grep "<title>"
```

```text
<title>Welcome to nginx!</title>
<title>Welcome to nginx!</title>
```

An alias is useful when the container name is long, or when you want to swap the container behind a stable name.

## Disconnect

```bash
docker network disconnect net3-shop net3-late
docker exec net3-web curl -s -m 5 http://assets || echo "exit code $?: name is gone"
```

```text
exit code 6: name is gone
```

curl's code 6 means "could not resolve host". The DNS entry left together with the container.

## Choose the subnet and a fixed IP

Do this only when you have a reason: the automatic range clashes with your office VPN, or a firewall needs a known address.

```bash
docker network create --subnet 10.88.7.0/24 --gateway 10.88.7.1 net3-fixed >/dev/null
docker run --rm --network net3-fixed --ip 10.88.7.50 alpine:3.22 ip -4 -o addr show eth0
```

```text
2: eth0    inet 10.88.7.50/24 brd 10.88.7.255 scope global eth0\       valid_lft forever preferred_lft forever
```

`--ip` works only on a network where **you** set the subnet.

Useful `docker network create` options:

| Option | Meaning |
|---|---|
| `-d, --driver` | `bridge` (default), `overlay`, `macvlan`, `ipvlan` |
| `--subnet`, `--gateway` | Choose the address range |
| `--ip-range` | Give out addresses only from this part of the subnet |
| `--internal` | No way out to the internet |
| `--ipv6` | Give IPv6 addresses too |
| `--attachable` | Overlay only: allow normal containers |
| `--label key=value` | Tag it, to filter later |

## An internal network

`--internal` is a cheap and strong protection for databases: containers on it reach each other, but **not the internet**.

```bash
docker network create --internal net3-private >/dev/null
docker run --rm --network net3-private alpine:3.22 \
  sh -c 'ping -c1 -W2 1.1.1.1 >/dev/null 2>&1 && echo "internet: yes" || echo "internet: no"'
```

```text
internet: no
```

## Remove a network

A network with containers on it can't be removed:

```bash
docker network rm net3-shop 2>&1 || true
```

```text
Error response from daemon: error while removing network: network net3-shop has active endpoints (name:"net3-web" id:"cc9b…")
exit status 1
```

Remove or disconnect the containers first. To delete **all** unused networks on the machine:

```bash
# no-run  (affects every project on this machine)
docker network prune
```

## Common mistakes

- Using `docker network connect` and thinking the container has **left** the old network. Check with `docker inspect`.
- Creating networks by hand for a Compose project. Compose already creates one, named `<project>_default`.
- Choosing a `--subnet` equal to your home or office LAN. Then the host can't reach real machines in that range.
- Setting fixed IPs because "names are unreliable". On your own network, names are the reliable way.

## Clean up

```bash
docker rm -f net3-web net3-late
docker network rm net3-shop net3-fixed net3-private
```

---

← [Docker ports](02-docker-ports.md) | [Section overview](README.md) · [Quick view](notes.md) | [Connecting two containers over the same network](04-connect-two-containers.md) →

# Docker networking overview

> Part of **Docker networking** (GeeksforGeeks Docker tutorial, section 7). Notes are in my own words.

## What it is and why it exists

Each container normally gets its **own private network**: its own interfaces, IP address, routing table and ports. That is why ten containers can all listen on port 80 without a clash.

But containers must also talk: the API to the database, the browser to the API, the API to the internet. **Docker networking** decides who can reach whom, and how.

Three questions cover most of it:

| Traffic | How it works by default |
|---|---|
| Container → internet | Works. Docker hides the container behind the host's IP (**masquerade**, a kind of NAT) |
| Container → container | Works if both are on the **same network**. Use names on a network you created |
| Outside → container | Blocked, until you **publish a port** with `-p` |

## How it works on Linux

| Piece | Job |
|---|---|
| **Network namespace** | Linux feature that gives the container its own network stack |
| **veth pair** | A virtual cable. One end is `eth0` in the container, the other end is on the host |
| **Bridge** (`docker0`, `br-…`) | A virtual switch on the host. The host ends of the cables plug in here |
| **Firewall rules** (iptables by default) | NAT, published ports, isolation between networks |

```text
 container A (172.18.0.2)      container B (172.18.0.3)
        eth0                          eth0
          |  veth pair                  |  veth pair
      +---+-----------------------------+---+
      |      bridge network (a switch)      |
      +------------------+------------------+
                         |  NAT + firewall rules
                  host network card  ---->  LAN / internet
```

On Mac and Windows, Docker runs in a small Linux VM. So `docker0` and the container IPs are **inside that VM**; you can't open `172.17.0.2` in a Mac browser. Publish a port instead.

## The network drivers

A **driver** is the type of network. A network is one instance of a driver.

| Driver | What the container gets | Use it for |
|---|---|---|
| **bridge** (default) | Private IP on a virtual switch, one host only | Almost everything on one machine |
| **host** | No separate network: it uses the host's directly | Very high traffic, or a huge range of ports |
| **none** | Only loopback (`lo`) | Jobs that must not touch any network |
| **overlay** | One network across many Docker hosts | Docker Swarm |
| **macvlan** | Its own MAC address on your real LAN | Old apps or appliances that must look like a physical machine |
| **ipvlan** | Its own LAN IP, but shares the host's MAC | Like macvlan, when the switch does not allow many MACs |

Every Docker host starts with three networks.

```bash
docker network ls --filter type=builtin
```

```text
NETWORK ID     NAME      DRIVER    SCOPE
4364…           bridge    bridge    local
2f75…           host      host      local
57a3…           none      null      local
```

### bridge

With no `--network` flag, a container joins the network named `bridge`.

```bash
docker run --rm alpine:3.22 ip -4 addr show eth0
```

```text
2: eth0@if219: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1500 qdisc noqueue state UP
    inet 172.17.0.2/16 brd 172.17.255.255 scope global eth0
       valid_lft forever preferred_lft forever
```

The container has an ordinary-looking card, `eth0`, with a private address. It has no idea that Docker exists.

### none

```bash
docker run --rm --network none alpine:3.22 sh -c 'ip -4 addr | grep inet; wget -T 2 -qO- http://example.com || echo "no network, as asked"'
```

```text
    inet 127.0.0.1/8 scope host lo
wget: bad address 'example.com'
no network, as asked
```

Good for processing an untrusted file: even if the code is bad, it can't send data anywhere.

### host

With `--network host` the container sees the host's own cards, including `docker0`.

```bash
docker run --rm --network host alpine:3.22 sh -c 'ip -o link | grep -o "docker0" | head -1'
```

```text
docker0
```

- `-p` has **no effect** here. An app that listens on 80 takes port 80 of the host.
- Two containers can't use the same port.
- The network isolation is gone, so use it only with a reason.
- It is native on Linux. Docker Desktop 4.34+ also has it, but you must sign in and switch it on in Settings → Resources → Network.

### overlay

A bridge lives on one machine. An **overlay** network joins containers on **several** machines, as if they were on one switch. The hosts must be in a Swarm, even if you only want plain containers on it.

```bash
# no-run  (needs Swarm mode)
docker network create -d overlay --attachable app-overlay
docker network create -d overlay --opt encrypted secure-overlay
```

`--attachable` lets normal `docker run` containers join. `--opt encrypted` encrypts the application data between hosts, and it costs some speed. Hosts must reach each other on `2377/tcp`, `7946/tcp+udp` and `4789/udp`. More in [Swarm](../10-swarm-and-security/README.md).

### macvlan

The container gets a LAN address and looks like one more device on your router.

```bash
# no-run  (needs a Linux host; change the subnet, gateway and card to match your LAN)
docker network create -d macvlan \
  --subnet=192.168.1.0/24 --gateway=192.168.1.1 \
  --ip-range=192.168.1.192/27 \
  -o parent=eth0 lan-net
docker run -d --name printer-app --network lan-net --ip 192.168.1.200 nginx:1.29-alpine
```

Things to know before choosing it:

- The host and its macvlan containers **can't talk to each other** directly. This is a Linux kernel rule.
- Most cloud providers block it, and it does not work on Docker Desktop or in rootless mode.
- Keep `--ip-range` outside the router's DHCP range, or two devices may get the same IP.

## Embedded DNS: names instead of IPs

Container IPs change when containers are recreated. So never write them in config: use **names**.

On every network that **you** create, Docker runs a small DNS server at **`127.0.0.11`**. It answers container names and aliases. Any other name goes on to the host's normal DNS servers.

```bash
docker network create net1-app
docker run -d --name net1-web --network net1-app nginx:1.29-alpine
docker run --rm --network net1-app alpine:3.22 sh -c '
  grep nameserver /etc/resolv.conf
  getent hosts net1-web
  wget -qO- http://net1-web | grep "<title>"'
```

```text
nameserver 127.0.0.11
172.18.0.2        net1-web  net1-web
<title>Welcome to nginx!</title>
```

The default `bridge` network does **not** have this name lookup. See [Default bridge networking](05-default-bridge-networking.md).

## Sharing another container's network

`--network container:<name>` puts a new container in the **same** network namespace. Both then share `localhost`. It is handy for debugging a small image that has no tools.

```bash
docker run --rm --network container:net1-web alpine:3.22 wget -qO- http://localhost:80 | grep "<title>"
```

```text
<title>Welcome to nginx!</title>
```

Kubernetes uses the same idea: containers in one **pod** share a network.

## Reaching a service on the host

Inside a container, `localhost` means **the container itself**, not your laptop. Use the name `host.docker.internal`. Docker Desktop has it built in; on plain Linux add it yourself with the special value `host-gateway`.

```bash
docker run --rm --add-host host.docker.internal:host-gateway alpine:3.22 \
  sh -c 'grep -c host.docker.internal /etc/hosts'
```

```text
1
```

The host service must listen on an address the container can reach. On Linux, a service bound only to the host's `127.0.0.1` stays unreachable.

## Which one should I use?

```text
Containers on one machine?            -> your own bridge network   (the normal answer)
Containers on several machines?       -> overlay (Swarm), or Kubernetes networking
Must look like a real device on LAN?  -> macvlan / ipvlan
Needs raw host speed or huge ranges?  -> host
Must have no network?                 -> none
```

## Common mistakes

- **`localhost` in a connection string.** `DB_HOST=localhost` looks for the database inside the API container. Use the database container's name.
- **Hard-coding `172.17.0.x`.** It breaks after the next recreate.
- **Using the default bridge** and wondering why names don't resolve.
- **Publishing ports only so that containers can talk.** Containers on one network already reach each other's ports.
- **Using `host` to "fix" a network problem.** It hides the real mistake and removes isolation.

## Clean up

```bash
docker rm -f net1-web
docker network rm net1-app
```

---

[Section overview](README.md) · [Quick view](notes.md) | [Docker ports](02-docker-ports.md) →

# Docker networking — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Networking overview](01-docker-networking-overview.md) | Each container has its own network stack; a driver decides how it connects |
| 2 | [Ports](02-docker-ports.md) | `-p host:container` opens a port; `EXPOSE` is only a note |
| 3 | [Create a network](03-create-network-and-connect-container.md) | One user-defined bridge per project; join at start or with `connect` |
| 4 | [Connect two containers](04-connect-two-containers.md) | Same network + container name = connection |
| 5 | [Default bridge](05-default-bridge-networking.md) | Used when you give no network; no names, no isolation |
| 6 | [Pi-hole](06-pi-hole-home-network.md) | A DNS ad blocker for the home, as a Compose service |

## Cheat sheet

```bash
# no-run  (templates)
docker network ls
docker network create my-net
docker network create --internal db-net                  # no internet
docker network create --subnet 10.88.7.0/24 my-net
docker network inspect my-net
docker network connect --alias db my-net my-container
docker network disconnect my-net my-container
docker network rm my-net

docker run -d --name api --network my-net my-image
docker run -d -p 8080:80 nginx                           # open to everyone
docker run -d -p 127.0.0.1:8080:80 nginx                 # only this machine
docker run -d -P nginx                                   # random host port
docker port api                                          # what is published?

docker exec api getent hosts db                          # does the name resolve?
docker exec api nc -zv db 5432                           # is the port open?
docker run --rm --network container:api alpine:3.22 wget -qO- http://localhost:3000
```

## Which driver when

| Driver | Scope | Own IP? | `-p` works? | Use it when |
|---|---|---|---|---|
| **bridge** (your own) | One host | Yes | Yes | Normal case |
| **bridge** (default) | One host | Yes | Yes | Quick tests only |
| **host** | One host | No, the host's | Ignored | Raw speed, many ports |
| **none** | – | Only `lo` | No | No network wanted |
| **overlay** | Many hosts | Yes | Yes | Swarm |
| **macvlan / ipvlan** | Your LAN | Yes, a LAN IP | Not needed | Must look like a real device |

## Default bridge or your own?

| | Default | Your own |
|---|---|---|
| Names work | No | Yes (`127.0.0.11`) |
| Isolation | Shared by all | Per project |
| Fixed IP | No | Yes, with `--subnet` |

## Which address do I use?

| From | To | Address |
|---|---|---|
| Browser on the host | container | `localhost:<host port>` |
| Container | container, same network | `<name>:<container port>` |
| Container | program on the host | `host.docker.internal:<port>` |
| Another machine | container | `<host IP>:<host port>` |

## Traps to remember

- `localhost` inside a container is **the container itself**.
- `-p` takes **host first**, then container, and must come **before** the image name.
- `-p 5432:5432` listens on **all** addresses, and it **bypasses ufw**. Use `127.0.0.1:` or publish nothing.
- Between containers, use the **container** port, not the published one.
- The app must listen on `0.0.0.0` **inside** the container.
- `docker network connect` adds a network; the old one stays.
- DNS needs `53/udp` **and** `53/tcp`.
- On Mac and Windows, container IPs are inside a VM, so you can't open them directly.

### One line to remember

**Put containers on your own network, call them by name, and publish only what the outside must reach.**

## Practice questions

**1. What is the difference between `EXPOSE` and `-p`?**

<details><summary>Answer</summary>

`EXPOSE` in a Dockerfile only documents the port (and tells `-P` what to publish). `-p` creates a real mapping from a host port to a container port.

</details>

**2. Two containers run without `--network`. `ping api` fails but `ping 172.17.0.3` works. Why?**

<details><summary>Answer</summary>

They are on the default bridge, which has no name lookup for containers. Create a network and attach both to it; then Docker's embedded DNS at `127.0.0.11` answers names.

</details>

**3. Compose has `ports: "5433:5432"` for service `db`. What connection string does the `api` service use?**

<details><summary>Answer</summary>

`db:5432`. The 5433 port is only for the host side. If only the API needs the database, remove `ports` completely.

</details>

**4. ufw allows only port 22, yet the world can reach your Postgres container. Explain and fix.**

<details><summary>Answer</summary>

Docker's NAT rules redirect the packet before it reaches the `INPUT` chain, where ufw works. Don't publish the port, or publish on `127.0.0.1`, and use the cloud firewall. To filter on the host, add rules to `DOCKER-USER`.

</details>

**5. `docker run -p 3000:3000 my-app` starts fine, but the browser shows an empty response. The app logs "listening on 127.0.0.1:3000". What is wrong?**

<details><summary>Answer</summary>

The app listens only on the container's loopback. Traffic from `-p` arrives on `eth0`. Make it listen on `0.0.0.0`.

</details>

**6. The API container gets `ENOTFOUND db` one day and `ECONNREFUSED` another day. What does each tell you?**

<details><summary>Answer</summary>

`ENOTFOUND`: the name does not resolve (wrong name, different network, or `db` is not running). `ECONNREFUSED`: the name is fine but nothing listens on that port yet, so the database is still starting or the port is wrong.

</details>

**7. How do you give a database no internet access, but still let the API use it?**

<details><summary>Answer</summary>

Create a network with `--internal` and put the database only there. Attach the API to that network and to a normal one.

</details>

**8. When do you need overlay instead of bridge?**

<details><summary>Answer</summary>

When containers on **different Docker hosts** must share a network. It needs Swarm mode. A bridge works on one host only.

</details>

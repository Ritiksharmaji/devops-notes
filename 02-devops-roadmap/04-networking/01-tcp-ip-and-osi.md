# TCP/IP, the OSI model and IP addresses

> Part of **Networking** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Why layers

Sending data between two computers is many small problems: signals on a cable, addresses, lost packets, encryption, the meaning of the data. Each **layer** solves one of them and uses the layer below. So your HTTP code is the same on Wi-Fi and on fibre.

| OSI layer | Job | Example | Tool to check it |
|---|---|---|---|
| 7 Application | Meaning of the data | HTTP, DNS, SSH | `curl`, `dig` |
| 6 Presentation | Format, encryption | TLS, JSON | `openssl s_client` |
| 5 Session | Keep a conversation | (inside other protocols) | |
| 4 Transport | Ports, reliable or fast | **TCP, UDP** | `ss`, `nc` |
| 3 Network | Addresses, way through networks | **IP**, ICMP | `ping`, `ip route`, `traceroute` |
| 2 Data link | Neighbours in one network | Ethernet, MAC address | `ip neigh` |
| 1 Physical | Signals | Cable, radio | |

The internet really uses the simpler **TCP/IP model** with four layers:

| TCP/IP | OSI | Unit |
|---|---|---|
| Application | 5, 6, 7 | Message |
| Transport | 4 | Segment (TCP), datagram (UDP) |
| Internet | 3 | Packet |
| Link | 1, 2 | Frame |

At work people use OSI **numbers**: a "layer 4 load balancer" knows only IP and port; a "layer 7 load balancer" reads the HTTP path and headers. "It is a layer 8 problem" is a joke about the person.

## A packet's way down

```text
browser:  GET /                                     HTTP
          [TCP 51544 -> 443 | GET / ]               + ports
          [IP 10.0.1.5 -> 203.0.113.7 | TCP | ... ] + addresses
          [Ethernet to the router | IP | TCP | ...] + next neighbour
```

Each layer puts its **header** in front (**encapsulation**). The other side takes them off in reverse order. A router changes the Ethernet part at every step but keeps the IP addresses (except with NAT).

## IP addresses

An **IPv4** address is 32 bits, written as four numbers from 0 to 255. An **IPv6** address is 128 bits, such as `2001:db8::1`.

| Range | Use |
|---|---|
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | **Private**. Not reachable from the internet |
| `127.0.0.0/8` (`::1` in IPv6) | **Loopback**: this machine |
| `169.254.0.0/16` | Link-local. In clouds `169.254.169.254` is the metadata service |
| `100.64.0.0/10` | Shared by providers (carrier NAT) |
| `0.0.0.0` | As a listen address: "all my addresses" |

See the addresses and the routes of a machine:

```bash
ip -br addr
ip route
ip route get 1.1.1.1 | head -1       # which way would a packet take?
```

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0@if93        UP             172.17.0.3/16 
default via 172.17.0.1 dev eth0 
172.17.0.0/16 dev eth0 proto kernel scope link src 172.17.0.3 
1.1.1.1 via 172.17.0.1 dev eth0 src 172.17.0.3 uid 1001
```

`default via` is the **gateway**: the router for everything that is not in the own network.

## Subnets and CIDR

`10.0.1.0/24` means: the first **24 bits** are the network, the rest (8 bits) are for hosts.

| CIDR | Mask | Addresses |
|---|---|---|
| `/16` | 255.255.0.0 | 65,536 |
| `/20` | 255.255.240.0 | 4,096 |
| `/24` | 255.255.255.0 | 256 |
| `/28` | 255.255.255.240 | 16 |
| `/32` | 255.255.255.255 | 1 (exactly one host) |

Formula: **2^(32 − prefix)**. Each step up halves the network. The first address (network) and the last one (broadcast) can't be used by hosts, so a `/24` has 254. AWS keeps **5** per subnet, so there it is 251.

You don't have to calculate by hand:

```bash
python3 - <<'PY'
import ipaddress as ip
net = ip.ip_network("10.0.1.0/26")
print("addresses:", net.num_addresses, " mask:", net.netmask)
print("first:", net[0], " last:", net[-1])
print("10.0.1.70 inside?", ip.ip_address("10.0.1.70") in net)
print("a /16 cut into /18:", *ip.ip_network("10.0.0.0/16").subnets(new_prefix=18))
print("overlap?", ip.ip_network("10.0.0.0/16").overlaps(ip.ip_network("10.0.128.0/20")))
PY
```

```text
addresses: 64  mask: 255.255.255.192
first: 10.0.1.0  last: 10.0.1.63
10.0.1.70 inside? False
a /16 cut into /18: 10.0.0.0/18 10.0.64.0/18 10.0.128.0/18 10.0.192.0/18
overlap? True
```

By hand for `10.0.1.70/26`: a `/26` has 64 addresses, so networks start at .0, .64, .128, .192. The address 70 is in the network `10.0.1.64/26`.

**Plan networks so that they never overlap.** Two VPCs that both use `10.0.0.0/16` can't be connected by peering. Also avoid `172.17.0.0/16`, Docker's default.

## Public, private and NAT

**NAT** (network address translation) lets many private machines share one public address. The router remembers which inside machine opened which connection.

```text
10.0.1.5:51544  ->  NAT 203.0.113.9:40001  ->  internet
```

Result: machines behind NAT can **start** connections, but nobody can start one to them. This is why a private subnet with a NAT gateway is a good place for app servers; see [AWS](../../05-aws/README.md).

IPv6 has enough addresses, so it needs no NAT. Protection then comes only from the **firewall**.

## ICMP: ping and traceroute

`ping` uses **ICMP**, not TCP, so it has no port.

- Ping works = the host is up and the way is fine. It says **nothing** about your app.
- Ping fails = maybe down, maybe only ICMP is blocked. Many cloud firewalls do that.

`traceroute` shows the routers on the way. Stars (`* * *`) mean that a router did not answer, not that it is broken.

**MTU** is the biggest packet a link takes, usually 1500 bytes. With VPNs and overlays it is smaller. The typical sign of a wrong MTU: small requests work, big ones hang.

## Troubleshoot from the bottom up

| Step | Question | Command |
|---|---|---|
| 1 | Do I have an address? | `ip -br addr` |
| 2 | Is there a route? | `ip route` |
| 3 | Does the name resolve? | `dig +short api.example.com` |
| 4 | Is the port open? | `nc -zv host 443` |
| 5 | Is TLS fine? | `openssl s_client -connect host:443` |
| 6 | What does the app say? | `curl -v https://host/health` |

## Common mistakes

- "Ping does not work, so the server is down."
- An app that listens on `127.0.0.1` and is not reachable from outside. It must listen on `0.0.0.0` or the right address.
- `0.0.0.0/0` in a firewall rule for SSH or a database: that is the whole internet.
- VPCs with the same address range.

---
[Section overview](README.md) · [Quick view](notes.md) | [TCP, UDP and ports](02-tcp-udp-and-ports.md) →

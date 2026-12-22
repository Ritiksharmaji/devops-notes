# Networking tools

> Part of **Linux** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

The ideas are in [Networking](../04-networking/README.md). This page is the toolbox: which command answers which question.

| Question | Tool | Old tool (don't use) |
|---|---|---|
| My addresses? | `ip addr` | `ifconfig` |
| Routes? | `ip route` | `route` |
| Neighbours (ARP)? | `ip neigh` | `arp` |
| What listens, what is connected? | `ss` | `netstat` |
| DNS? | `dig`, `resolvectl`, `getent` | `nslookup` (still works) |
| Is the port open? | `nc -zv` | `telnet` |
| What does the server answer? | `curl` | |
| Where does it get lost? | `traceroute`, `mtr` | |
| What is really on the wire? | `tcpdump` | |

The old ones are in the package `net-tools`, which is often not installed.

## Set up something to look at

```bash
mkdir -p www && echo ok > www/health
python3 -m http.server 8000 --bind 127.0.0.1 --directory www >/dev/null 2>&1 &
python3 -m http.server 8001 --directory www >/dev/null 2>&1 &
sleep 1
```

## ip

```bash
ip -br addr                        # -br = short
ip -br link | awk '{print $1, $2}' # is the card UP?
ip route get 8.8.8.8 | head -1     # which way, with which source address?
```

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0@if207       UP             172.17.0.2/16 
lo UNKNOWN
eth0@if207 UP
8.8.8.8 via 172.17.0.1 dev eth0 src 172.17.0.2 uid 1001
```

Changes with `ip addr add` or `ip route add` are gone after a restart. Permanent settings: **netplan** (`/etc/netplan/*.yaml`) on Ubuntu, NetworkManager on RHEL. In a cloud you change the network in the cloud, not here.

`sudo netplan try` goes back by itself after 120 seconds if you don't confirm. So you can't lock yourself out.

## ss

```bash
ss -tlnp | awk 'NR==1 || /python3/' | sed -E 's/ +/ /g'
```

```text
State Recv-Q Send-Q Local Address:Port Peer Address:PortProcess 
LISTEN 0 5 127.0.0.1:8000 0.0.0.0:* users:(("python3",pid=22,fd=3))
LISTEN 0 5 0.0.0.0:8001 0.0.0.0:* users:(("python3",pid=23,fd=3))
```

| Letter | Meaning |
|---|---|
| `-t`, `-u` | TCP, UDP |
| `-l` | Only listening |
| `-n` | Numbers, no names |
| `-p` | Program (needs `sudo` for others' programs) |
| `-a` | All |

The output shows the most common reason for "works on the server, but not from outside": port 8000 listens on `127.0.0.1` only, 8001 on all addresses.

Filters are strong:

```bash
# no-run  (templates)
ss -tn state established '( dport = :5432 )'       # connections to the database
ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c   # how many in each state
ss -s                                              # summary
sudo lsof -i :8080                                 # who has the port?
```

## curl

```bash
curl -sS -o /dev/null -w '%{http_code} in %{time_total}s\n' http://localhost:8001/health | sed 's/in .*/in …s/'
curl -fsS http://localhost:8001/nothing 2>&1 || echo "exit code $?"
curl -sS --max-time 2 http://192.0.2.1/ 2>&1 | sed 's/after .*/after …/' || true
curl -sS http://no-such-host.invalid/ 2>&1 || echo "exit code $?"
```

```text
200 in …s
curl: (22) The requested URL returned error: 404
exit code 22
curl: (28) Connection timed out after …
curl: (6) Could not resolve host: no-such-host.invalid
exit code 6
```

| Option | Use |
|---|---|
| `-v` | Show everything: address, TLS, headers |
| `-I` | Only headers (sends HEAD) |
| `-L` | Follow redirects |
| `-f` | Error code for 4xx and 5xx. **Needed in scripts** |
| `-sS` | Quiet, but show errors |
| `-H 'Authorization: Bearer …'` | Header |
| `--json '{"a":1}'` | POST with JSON (curl 7.82 or newer) |
| `--max-time 5`, `--retry 3` | Limits. Always in scripts |
| `--resolve host:443:IP` | Test a server before DNS points to it |

| Exit code | Meaning |
|---|---|
| 6 | Name not found (DNS) |
| 7 | Could not connect (refused) |
| 22 | HTTP error with `-f` |
| 28 | Timeout |
| 35 / 60 | TLS handshake / certificate not trusted |

## dig, nc, traceroute

```bash
dig +short example.com | wc -l | awk '{print ($1>0) ? "resolves" : "no answer"}'
nc -zv localhost 8001 2>&1 | tail -1
ping -c 2 -q example.com | grep -oE '[0-9]+ packets.*loss'
```

```text
resolves
Connection to localhost (127.0.0.1) 8001 port [tcp/*] succeeded!
2 packets transmitted, 2 received, 0% packet loss
```

`mtr -rwc 50 host` combines ping and traceroute. Loss at **one** step in the middle is normal (that router does not like to answer). Loss that starts at a step and stays **until the end** is real.

If `ping` is not there (small containers), Bash alone can test a port:

```bash
timeout 2 bash -c '</dev/tcp/127.0.0.1/8001' && echo open || echo closed
```

```text
open
```

## tcpdump

When two teams say "it is not on our side", tcpdump shows the truth.

```bash
sudo tcpdump -i lo -nn -A -c 6 'tcp port 8001 and host 127.0.0.1' > dump.txt 2>/dev/null &
D=$!
sleep 1
curl -s http://127.0.0.1:8001/health >/dev/null
wait $D
grep -aoE 'GET .*|Host: .*|Flags \[[A-Z.]+\]' dump.txt | tr -d '\r' | head -8
```

```text
Flags [S]
Flags [S.]
Flags [.]
Flags [P.]
GET /health HTTP/1.1
Host: 127.0.0.1:8001
Flags [.]
Flags [P.]
```

| Option | Use |
|---|---|
| `-i any` | All network cards |
| `-nn` | No names for addresses and ports |
| `-c 100` | Stop after 100 packets |
| `-A` | Show the text |
| `-w file.pcap` | Save it, open it in **Wireshark** |

Filters: `host 10.0.1.5`, `port 443`, `tcp and not port 22` (leave out your own SSH).

How to read it:

- `[S]` again and again, no answer: a **firewall** drops the packets, or the answer takes another way.
- `[S]` then `[R.]`: nothing listens there.
- **No packet at all** on the server: it never arrived. Look at the security group, route or DNS.

With HTTPS you see only that data flows, not the content. Captures can hold passwords and personal data: delete the file afterwards.

## From a container or pod

The image often has no tools. Use the network of the container with another image:

```bash
# no-run  (Docker and Kubernetes)
docker run --rm -it --network container:my-api nicolaka/netshoot
kubectl debug -it my-pod --image=nicolaka/netshoot
```

## "I can't reach the service": the way

1. On the server: does it listen? `sudo ss -tlnp`
2. On the server: does it answer? `curl -v http://localhost:8080/health`
3. On the server with its own IP: `curl http://10.0.1.5:8080/health`. Fails = it listens on `127.0.0.1` only.
4. Firewall on the server: `sudo ufw status`.
5. From another machine: `nc -zv 10.0.1.5 8080`. Refused or timeout?
6. Security group, network ACL, route table.
7. DNS: `dig +short name`. Is it the right address?
8. Proxy or load balancer: health check, its error log.

Go from inside to outside, and change one thing at a time.

## Common mistakes

- Testing from your laptop only. Test at each step.
- `curl` in scripts without `-f` and `--max-time`.
- Forgetting IPv6: `localhost` may be `::1` first, while the app listens on `127.0.0.1` only.

---
← [Services and logs: systemd and journalctl](07-services-and-logs.md) | [Section overview](README.md) · [Quick view](notes.md) | [Security basics for a Linux server](09-security-basics.md) →

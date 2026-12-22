# TCP, UDP and ports

> Part of **Networking** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Ports

The IP address finds the **machine**, the **port** (0–65535) finds the **program**. A connection is known by five values: protocol, source IP, source port, destination IP, destination port. So thousands of clients can use port 443 at the same time.

| Range | Name |
|---|---|
| 0–1023 | **Well-known**. On Linux normally only root may listen here |
| 1024–49151 | Registered |
| 32768–60999 | Linux takes the client side port from here (**ephemeral**), by default |

Ports to know by heart:

| Port | Service | Port | Service |
|---|---|---|---|
| 22 | SSH, SFTP | 3306 | MySQL |
| 25, 465, 587 | Mail (SMTP) | 5432 | PostgreSQL |
| 53 | DNS (UDP and TCP) | 6379 | Redis |
| 80 / 443 | HTTP / HTTPS | 27017 | MongoDB |
| 3389 | Windows remote desktop | 9092 | Kafka |

## TCP and UDP

| | TCP | UDP |
|---|---|---|
| Connection first | Yes (handshake) | No |
| Lost data | Sent again | Lost, the app must care |
| Order | Kept | Not kept |
| Speed control | Yes | No |
| Header | 20 bytes or more | 8 bytes |
| Used for | HTTP/1.1 and HTTP/2, SSH, databases, mail | DNS, video calls, games, **HTTP/3 (QUIC)** |

TCP is a phone call; UDP is a postcard.

## The three-way handshake

```text
client                server
  | ---- SYN --------> |     "I want to talk, my number is x"
  | <--- SYN, ACK ---- |     "Fine, mine is y, I got x"
  | ---- ACK --------> |     "I got y"
  |     data ...       |
  | ---- FIN --------> |     "I am done"  (each side closes its half)
```

Watch it with `tcpdump`. One terminal would run the server; here it goes in the background:

```bash
python3 -m http.server 9000 --bind 127.0.0.1 >/dev/null 2>&1 &
sleep 1
sudo tcpdump -i lo -nn -t -c 4 tcp port 9000 > dump.txt 2>/dev/null &
D=$!
sleep 1
curl -s -o /dev/null http://127.0.0.1:9000/
wait $D
cut -d, -f1 dump.txt
```

```text
IP 127.0.0.1.46086 > 127.0.0.1.9000: Flags [S]
IP 127.0.0.1.9000 > 127.0.0.1.46086: Flags [S.]
IP 127.0.0.1.46086 > 127.0.0.1.9000: Flags [.]
IP 127.0.0.1.46086 > 127.0.0.1.9000: Flags [P.]
```

`[S]` = SYN, `[S.]` = SYN + ACK (the dot means ACK), `[.]` = ACK, `[P.]` = data. In real traces also `[F.]` = close and `[R]` = **reset**.

The handshake costs one round trip before any data. With 100 ms between client and server, that is 100 ms per new connection. So keep connections open (**keep-alive**, connection pools).

## Refused or timeout: the most useful difference

```bash
nc -zv 127.0.0.1 9000 2>&1                       # open
nc -zv 127.0.0.1 9999 2>&1 || true               # nobody listens
nc -zv -w 2 192.0.2.1 443 2>&1 || true           # nobody answers
```

```text
Connection to 127.0.0.1 9000 port [tcp/*] succeeded!
nc: connect to 127.0.0.1 port 9999 (tcp) failed: Connection refused
nc: connect to 192.0.2.1 port 443 (tcp) timed out: Operation now in progress
```

| Result | What happened | Where to look |
|---|---|---|
| **Connected** | Somebody listens | At the app itself |
| **Connection refused** | The machine answered "nothing here" (RST) | Service is down, wrong port, or listens on another address |
| **Timed out** | No answer at all | **Firewall**, security group, wrong IP, no route |
| **Connection reset** | It was open and was cut | App crashed, proxy or idle timeout |
| **No route to host** | Network says no | Route, or a firewall that rejects |

## What listens here?

```bash
ss -tln | grep -E 'State|9000'
```

```text
State  Recv-Q Send-Q Local Address:Port Peer Address:PortProcess
LISTEN 0      5          127.0.0.1:9000      0.0.0.0:*
```

| Local address | Reachable from |
|---|---|
| `127.0.0.1:9000` | Only this machine |
| `0.0.0.0:9000` | All IPv4 networks |
| `[::]:9000` or `*:9000` | IPv6, and usually IPv4 too |

With `sudo ss -tlnp` you also see the program.

## Connection states

| State | Meaning | Many of them? |
|---|---|---|
| `LISTEN` | Waits for connections | |
| `ESTAB` | Open | Normal |
| `SYN-SENT` | I asked, no answer yet | Firewall on the way |
| `TIME-WAIT` | Closed by me, waits about 60 s | Normal; very many = you open a new connection for each request |
| `CLOSE-WAIT` | The **other** side closed, my app did not | A **bug** in the app: it forgets to close |

```bash
# no-run  (count the states on a server)
ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c
```

## UDP in practice

With UDP nobody says "connected". `nc -u` can't really know whether a UDP port is open. Test with the real protocol, for example `dig @server name` for DNS.

```bash
timeout 3 nc -u -l 127.0.0.1 5514 > udp.txt &
sleep 0.5
echo "log line over UDP" | nc -u -w 1 127.0.0.1 5514
wait || true
cat udp.txt
```

```text
log line over UDP
```

## Common mistakes

- Reading a timeout as "the app is slow". When even the connection times out, it is the firewall or the address.
- Opening only `53/tcp` for DNS, or only `443/tcp` when you want HTTP/3 (it needs `443/udp`).
- `Address already in use`: another program has the port. Find it with `sudo ss -tlnp 'sport = :8080'`.
- Load balancer idle timeout longer than the app's keep-alive timeout: random 502 errors. The **app** should keep the connection open longer than the load balancer.

---
← [TCP/IP, the OSI model and IP addresses](01-tcp-ip-and-osi.md) | [Section overview](README.md) · [Quick view](notes.md) | [DNS](03-dns.md) →

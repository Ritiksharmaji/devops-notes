# Networking — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [TCP/IP and OSI](01-tcp-ip-and-osi.md) | Layers, private addresses, CIDR: 2^(32 − prefix) addresses |
| 2 | [TCP, UDP, ports](02-tcp-udp-and-ports.md) | Refused = nobody listens; timeout = firewall or wrong address |
| 3 | [DNS](03-dns.md) | Names to addresses, with caches; lower the TTL before you move |
| 4 | [HTTP](04-http.md) | 4xx = client, 5xx = server; 502 and 504 come from the proxy |
| 5 | [HTTPS and TLS](05-https-and-tls.md) | Certificate + key exchange; send the full chain, renew automatically |
| 6 | [FTP and SFTP](06-ftp-vs-sftp.md) | FTP is plain text and old; SFTP is part of SSH, port 22 |
| 7 | [SMTP and mail](07-smtp-and-email.md) | SPF = who may send, DKIM = signature, DMARC = policy |
| 8 | [SSH and tunnels](08-ssh-and-port-forwarding.md) | `-L` brings a remote port to you, `-R` your port to them, `-D` is a proxy |

## Cheat sheet

```bash
# no-run  (templates)
ip -br addr; ip route                                   # addresses, gateway
sudo ss -tlnp                                           # what listens?
nc -zv host 443                                         # open, refused or timeout?
sudo tcpdump -i any -nn port 443 -c 20                  # what is on the wire?

dig +short name; dig @1.1.1.1 name; dig +trace name     # DNS
getent hosts name                                       # what programs see

curl -v https://host/                                   # everything
curl -s -o /dev/null -w '%{http_code} %{time_total}\n' URL
curl --resolve host:443:203.0.113.7 https://host/       # test before the DNS change

openssl s_client -connect host:443 -servername host </dev/null
openssl x509 -in cert.pem -noout -subject -issuer -enddate -ext subjectAltName

ssh-keygen -t ed25519; ssh-copy-id user@host
ssh -N -L 5433:db.internal:5432 host                    # remote database on my port 5433
ssh -N -R 8082:localhost:3000 host                      # my app on the server's port 8082
ssh -N -D 1080 host                                     # SOCKS proxy
ssh -J bastion user@10.0.2.15                           # jump host
rsync -az --dry-run site/ host:/srv/site/
dig +short TXT example.com; dig +short TXT _dmarc.example.com
```

## Ports

| Port | Service | Port | Service |
|---|---|---|---|
| 22 | SSH, SFTP | 443 | HTTPS (TCP), HTTP/3 (UDP) |
| 25 / 587 / 465 | Mail | 3306 / 5432 | MySQL / PostgreSQL |
| 53 | DNS, UDP + TCP | 6379 / 27017 | Redis / MongoDB |
| 80 | HTTP | 993 / 995 | IMAP / POP3 with TLS |

## What does the error mean?

| Error | Look at |
|---|---|
| Could not resolve host / `NXDOMAIN` | DNS record, spelling |
| Connection timed out | Firewall, security group, route |
| Connection refused | Service down, wrong port, listens on `127.0.0.1` |
| Connection reset | App crash, proxy, idle timeout |
| Certificate expired / unknown issuer / wrong name | Renewal / missing intermediate / SAN |
| 401 / 403 | Not logged in / not allowed |
| 429 | Too many requests |
| 502 / 503 / 504 | App down / no healthy target / app too slow |

## Which one when

| | TCP | UDP |
|---|---|---|
| Reliable, in order | Yes | No |
| For | Web, SSH, databases | DNS, video, QUIC |

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | QUIC (UDP) |
| Many requests at once | No | Yes | Yes, and lost packets block less |

| DNS record | For |
|---|---|
| A / AAAA | IPv4 / IPv6 |
| CNAME | Another name (not on the main domain) |
| MX, TXT | Mail, SPF, DKIM, DMARC, proof |
| NS, CAA | Name servers, who may issue certificates |

| CIDR | Addresses |
|---|---|
| /16, /20, /24 | 65,536, 4,096, 256 |
| /28, /32 | 16, 1 |

## Traps to remember

- `ping` says nothing about your app. Test the port.
- `dig` ignores `/etc/hosts`. Programs do not.
- "Does not exist" is cached too.
- VPCs with the same address range can't be peered.
- Works in the browser, fails in curl or Java = missing **intermediate certificate**.
- In `-L`, the target name is resolved on the **server**.
- Only one SPF record per domain. DMARC begins with `p=none`.
- EC2 blocks outgoing port 25. Use 587 or an API.
- A 301 is remembered by browsers.

### One line to remember

**Go through the layers from the bottom up: address, route, name, port, TLS, HTTP. The first one that fails is your problem.**

## Practice questions

**1. `curl` says "connection refused", a colleague's `curl` to another server says "timed out". What is the difference?**

<details><summary>Answer</summary>

Refused: the machine answered, but nothing listens on that port and address. Timed out: no answer at all, usually a firewall, security group or a wrong address.

</details>

**2. How many usable addresses has a `/26`? And in an AWS subnet?**

<details><summary>Answer</summary>

2^(32−26) = 64 addresses, 62 for hosts. AWS keeps 5, so 59.

</details>

**3. You move a website to a new server tomorrow. What do you do with DNS today?**

<details><summary>Answer</summary>

Lower the TTL (for example to 60) and wait at least the old TTL. Test the new server with `curl --resolve`. After the change keep the old server running for a while.

</details>

**4. Users see 502 after a deploy. Where do you look first?**

<details><summary>Answer</summary>

In the error log of the proxy or load balancer: it says whether the connection was refused. Then check if the app runs and listens on the port the proxy uses.

</details>

**5. What happens in the TLS 1.3 handshake?**

<details><summary>Answer</summary>

The client sends its versions, ciphers, key share and the host name (SNI). The server answers with its key share, then encrypted: certificate and proof that it has the private key. The client checks chain, name and date. Both have calculated the same secret. After one round trip data flows.

</details>

**6. A PostgreSQL database is in a private subnet. How do you use it from your laptop without opening it?**

<details><summary>Answer</summary>

A local tunnel: `ssh -N -L 5433:db-host:5432 bastion`, then connect to `localhost:5433`. Or the same with AWS Session Manager, without an open SSH port.

</details>

**7. Your mails land in spam. Which records do you check, and what does each do?**

<details><summary>Answer</summary>

SPF: which servers may send. DKIM: signature that proves the mail was not changed. DMARC: demands that one of them passes and fits the `From:` domain, and says what to do otherwise.

</details>

**8. Why is HTTP/3 faster on bad mobile networks?**

<details><summary>Answer</summary>

It uses QUIC over UDP. A lost packet stops only its own stream, not all of them as with HTTP/2 over TCP. Also, connection and TLS setup happen together.

</details>

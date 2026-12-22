# DNS

> Part of **Networking** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What it does

**DNS** (Domain Name System) turns a name such as `www.example.com` into an address. It is a huge, shared database with caches everywhere. It uses port **53**, UDP and TCP.

```text
.                      root
com.                   top-level domain (TLD)
example.com.           your domain (a zone)
www.example.com.       a record in the zone
```

Read a name from **right to left**.

## How a lookup goes

```text
app -> cache of the OS -> resolver (router, 1.1.1.1, VPC resolver)
                            |-- root server:   "ask the servers for .com"
                            |-- .com server:   "ask ns1 of example.com"
                            |-- ns1:           "www.example.com is 203.0.113.7"
                            '-- answer is kept in the cache for TTL seconds
```

| Server | Job |
|---|---|
| **Resolver** (recursive) | Does the whole search for you and caches |
| **Root server** | Knows the TLD servers |
| **TLD server** | Knows which name servers belong to a domain |
| **Authoritative server** | Has the real records (Route 53, Cloudflare, GoDaddy) |

Your app asks one **recursive** question ("give me the answer"). The resolver asks several **iterative** questions ("give me the answer or the next address").

## dig

```bash
dig example.com A +noall +answer
dig +short example.com NS
```

```text
example.com.    0    IN    A    104.20.23.154
example.com.    0    IN    A    172.66.147.243
hera.ns.cloudflare.com.
elliott.ns.cloudflare.com.
```

The columns are: name, **TTL** in seconds, class (`IN`), type, value. Your values will be different. (The TTL is 0 here because my test network has its own small DNS cache. The authoritative server gives the real one.)

| Command | Use |
|---|---|
| `dig +short name` | Only the answer |
| `dig @1.1.1.1 name` | Ask a certain resolver. Good to compare |
| `dig @ns1.provider.com name` | Ask the authoritative server: the truth, no cache |
| `dig +trace name` | The way from the root |
| `dig -x 1.1.1.1` | Reverse: from address to name |

The **status** tells you what kind of problem it is:

```bash
dig www.example.com | grep -o 'status: [A-Z]*'
dig no-such-name-here.example.com | grep -o 'status: [A-Z]*'
```

```text
status: NOERROR
status: NXDOMAIN
```

| Status | Meaning |
|---|---|
| `NOERROR` with answer | Fine |
| `NOERROR` without answer | The name exists, but not with this **type** |
| `NXDOMAIN` | The name does not exist |
| `SERVFAIL` | The resolver could not get a good answer: broken name servers or DNSSEC |
| `REFUSED` | This server does not want to answer you |

## Record types

| Type | Points to | Example |
|---|---|---|
| **A** | IPv4 | `203.0.113.7` |
| **AAAA** | IPv6 | `2001:db8::7` |
| **CNAME** | Another **name** | `www` → `app.vercel-dns.com` |
| **MX** | Mail server, with priority | `10 mail.example.com` |
| **TXT** | Any text | SPF, DKIM, proof that the domain is yours |
| **NS** | Name servers of the zone | `ns1.provider.com` |
| **SOA** | Basic data of the zone | Also how long "does not exist" is cached |
| **CAA** | Who may issue certificates | `0 issue "letsencrypt.org"` |
| **SRV** | Host and port of a service | Used by Kubernetes, MongoDB `+srv` |
| **PTR** | Address → name | Important for mail servers |

**CNAME rule:** a name with a CNAME can't have other records. So the main domain `example.com` (which has NS and SOA) can't be a CNAME. Providers have a solution with other names: **ALIAS** in Route 53, "CNAME flattening" in Cloudflare.

## TTL: moving without downtime

The **TTL** says how long others may keep the answer. "DNS propagation" is nothing but old answers in caches that have not ended yet.

Plan for moving a site:

1. One or two days before: lower the TTL from 3600 to 60.
2. Wait at least the **old** TTL.
3. Change the record. Keep the old server running.
4. Check: `dig @1.1.1.1 +short name` and `dig @8.8.8.8 +short name`.
5. When it is stable, raise the TTL again and stop the old server.

"Does not exist" is cached too. If you look for a name **before** you create it, you may see NXDOMAIN for some minutes.

## DNS on a Linux machine

```bash
grep -E '^(nameserver|search|options)' /etc/resolv.conf | sed 's/[0-9.]*$/<resolver ip>/'
echo "127.0.0.1 db.internal.test" | sudo tee -a /etc/hosts >/dev/null
getent hosts db.internal.test         # what programs see
dig +short db.internal.test           # asks DNS only
```

```text
nameserver <resolver ip>
127.0.0.1       db.internal.test
```

`dig` found nothing, although programs can use the name. **`dig` ignores `/etc/hosts`; `getent` follows the same way as most programs.** So when `dig` and the app do not agree, check `/etc/hosts`.

On Ubuntu servers `/etc/resolv.conf` points to `127.0.0.53`. That is **systemd-resolved**, a local cache. See the real servers with `resolvectl status`, clear the cache with `sudo resolvectl flush-caches`.

In Kubernetes, CoreDNS answers names like `api.default.svc.cluster.local`; in Docker, `127.0.0.11` answers container names.

## Test before you change DNS

`curl --resolve` sends a request for a name to any address you want. So you can test the new server with the right host name before the switch:

```bash
mkdir -p new && echo "new server" > new/index.html
python3 -m http.server 9000 --directory new >/dev/null 2>&1 &
sleep 1
curl -s --resolve www.example.com:9000:127.0.0.1 http://www.example.com:9000/
```

```text
new server
```

## Security words

- **DNSSEC** signs records so that they can't be faked. It does not encrypt.
- **DoH / DoT** (DNS over HTTPS / TLS) encrypt the question, so others can't read it.
- **Subdomain takeover**: a CNAME still points to a cloud service you deleted. Somebody else creates it and owns your subdomain. Delete the DNS record **first**, then the service.

## Common mistakes

- Changing records at the old provider after the NS records moved to a new one. Check `dig +short NS yourdomain`.
- Forgetting the final dot in some zone files: `mail.example.com` becomes `mail.example.com.example.com`.
- Two A records as "failover". Clients get both, also when one server is dead. You need health checks.
- An app that resolves the name once at start and keeps the address forever. It breaks when a database fails over.

---
← [TCP, UDP and ports](02-tcp-udp-and-ports.md) | [Section overview](README.md) · [Quick view](notes.md) | [HTTP](04-http.md) →

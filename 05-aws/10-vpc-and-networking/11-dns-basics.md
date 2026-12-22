# DNS basics

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

## What DNS does

People remember `shop.example.com`; computers need an IP address. **DNS** (Domain Name System) is the worldwide phone book that turns one into the other. No single server knows everything: the work is split like a tree.

```text
.                      root
└── com.               top-level domain (TLD)
    └── example.com.   your domain (a "zone")
        ├── www
        └── shop
```

You read a name from right to left. The dot at the very end is the root; you normally don't type it.

## What happens when you open a site

1. The browser and the operating system look in their **cache**.
2. If the name isn't there, they ask a **recursive resolver**: your internet provider's, or a public one such as `1.1.1.1` or `8.8.8.8`.
3. The resolver asks a **root** server: "Who knows `.com`?"
4. It asks the **TLD** server: "Who knows `example.com`?" The answer is a list of **name servers**.
5. It asks one of those **authoritative** name servers: "What is the address of `shop.example.com`?"
6. It gives you the answer and remembers it for the time set in the **TTL**.

| Role | Who, for example |
|---|---|
| **Registrar** | Where you buy the name: GoDaddy, Namecheap, Route 53 Domains |
| **Authoritative DNS** | Holds the records of your zone: **Route 53**, Cloudflare |
| **Recursive resolver** | Does the search for you: your provider, `8.8.8.8`, the VPC's own resolver |

Registrar and DNS host can be two different companies. The link between them is the **NS** setting at the registrar.

## Record types

| Type | Points to | Example |
|---|---|---|
| **A** | An IPv4 address | `shop → 203.0.113.10` |
| **AAAA** | An IPv6 address | `shop → 2001:db8::10` |
| **CNAME** | Another **name** | `www → shop.example.com` |
| **MX** | Mail servers, with priority | `10 mail.example.com` |
| **TXT** | Any text: SPF, DKIM, proof that you own the domain | `"v=spf1 include:amazonses.com ~all"` |
| **NS** | The name servers of the zone | `ns-1.awsdns-01.org` |
| **SOA** | Basic data about the zone | Made automatically |
| **CAA** | Which companies may issue TLS certificates | `0 issue "amazon.com"` |
| **PTR** | Reverse: from IP to name | Used for mail servers |
| **SRV** | A service with host **and** port | Used by some chat and voice systems |

**Two rules for CNAME:**

- It can't stand at the top of the zone (`example.com` itself, the **apex**), because SOA and NS already live there.
- No other record may have the same name.

Route 53's **alias** record solves the first one, see [Route 53](12-route-53.md).

## Look for yourself with dig

`dig` is on macOS; on Amazon Linux install `bind-utils`, on Ubuntu `bind9-dnsutils`. On Windows use `nslookup` or `Resolve-DnsName`.

```bash
dig +noall +answer example.com A
dig +noall +answer example.com NS
```

Output on the day I wrote this:

```text
example.com.   300    IN  A   104.20.23.154
example.com.   300    IN  A   172.66.147.243
example.com.   21600  IN  NS  hera.ns.cloudflare.com.
example.com.   21600  IN  NS  elliott.ns.cloudflare.com.
```

The columns: name, **TTL in seconds**, class (always `IN`), type, value.

```bash
dig +short example.com                 # only the value
dig @8.8.8.8 +short example.com        # ask one resolver
dig +trace example.com                 # walk from the root yourself
dig +noall +answer www.amazon.com      # follow a chain of CNAMEs
dig -x 8.8.8.8 +short                  # reverse
```

## TTL and "DNS propagation"

A new value isn't pushed to the world. Resolvers simply keep the **old** answer until its TTL ends. So before you move a site:

1. One day earlier, lower the TTL (for example from 86400 to 60).
2. Change the record.
3. Check, and later raise the TTL again.

A changed **NS** setting at the registrar can take longer, because the TLD's records often have a TTL of up to two days.

"Not found" is cached too. If you test a name **before** you create it, you may have to wait.

## When it doesn't work

| What you see | Meaning | Check |
|---|---|---|
| `NXDOMAIN` | The name doesn't exist | Typo? Record in the right zone? Domain expired? |
| `NOERROR` but no answer | The name exists, but not this **type** | You asked for AAAA and there is only A |
| `SERVFAIL` | The resolver couldn't get a valid answer | NS at the registrar wrong, or broken **DNSSEC** |
| Old address | Cache | TTL; ask the authoritative server directly |
| Right address, no page | **Not DNS** | Security group, server, TLS |

**The most common Route 53 problem:** you create a hosted zone and records, but nothing resolves. Each hosted zone gets its own four name servers, and the registrar must point to **exactly those four**. Compare:

```bash
DOMAIN=example.com                        # your domain
dig +short NS "$DOMAIN"                   # what the world uses
aws route53 list-hosted-zones-by-name --dns-name "$DOMAIN" \
  --query 'HostedZones[0].Id' --output text
```

```bash
# no-run  (put in the zone id from above)
aws route53 get-hosted-zone --id <ZONE_ID> --query DelegationSet.NameServers
```

Different lists? Copy the four from Route 53 to the registrar. This also happens when you delete a hosted zone and make it again: the new one gets **new** name servers.

**DNSSEC trap:** if the old DNS company used DNSSEC, its DS record stays at the registrar after you move. Resolvers then reject the new answers with `SERVFAIL`. Remove the DS record **before** you move.

## Common mistakes

- **Putting `https://` or a path in a record.** DNS knows only names and addresses. For a path you need a redirect on a web server.
- **Forgetting the final dot** in tools that need it, and getting `shop.example.com.example.com`.
- **Deleting MX and TXT records** while moving a site: the mail stops.
- **Testing only in the browser.** It has its own cache. Use `dig`.

---

← [AWS CloudFormation](10-cloudformation.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon Route 53](12-route-53.md) →

# Load balancers: ALB, NLB, GWLB

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

## Why you need one

With one server, a crash or an update takes the site down. With several servers, somebody must decide who gets each request. A **load balancer** does that:

- it is the **one address** for your users,
- it sends requests only to **healthy** targets,
- it spreads them over several AZs,
- it handles **HTTPS**, so your servers don't have to,
- it lets you add, remove and replace servers without users noticing.

AWS runs it as a managed service, **Elastic Load Balancing** (ELB). It scales by itself, and you never patch it.

## The parts

```text
Client ──► Load balancer ──► Listener :443 ──► Rule ──► Target group ──► Targets
                                               /api/*    "api"            10.20.10.15:8080
                                               default   "web"            10.20.11.31:8080
```

| Part | Meaning |
|---|---|
| **Listener** | A port and protocol it listens on |
| **Rule** | "If the path is `/api/*`, send it there" (ALB) |
| **Target group** | A set of targets with one health check |
| **Target** | An EC2 instance, an IP address (Fargate tasks, on-premises), a Lambda function (ALB only), or an ALB (NLB only) |

## The types

| | **ALB** (Application) | **NLB** (Network) | **GWLB** (Gateway) |
|---|---|---|---|
| OSI layer | 7 | 4 | 3 |
| Understands | HTTP, HTTPS, HTTP/2, gRPC, WebSocket | TCP, UDP, TLS, QUIC | All IP packets |
| Decides by | Host, path, header, method, query, source IP | Port and connection | Flow |
| Fixed IP address | No, use the DNS name | **Yes**, an Elastic IP per AZ if you like | – |
| Sign-in (OIDC, Cognito), WAF, redirects | Yes | No | No |
| Client's IP at your app | In the `X-Forwarded-For` header | Can be kept as the real source IP | Kept |
| Cross-zone balancing | On | Off by default | Off by default |
| Typical for | **Web apps, APIs, microservices** | Extreme speed, non-HTTP (MQTT, game, database proxy), fixed IPs, PrivateLink | Sending traffic through firewall appliances |

**Classic Load Balancer (CLB)** is the previous generation. AWS recommends moving away from it. Don't start with it.

**ELB for Envoy** is a new type (since 25 November 2026). AWS runs the open-source **Envoy** proxy for you with your own Envoy configuration. AWS itself says ALB and NLB are right for most needs; look at it only if you already need Envoy.

### Which one?

```text
HTTP or HTTPS?                                  -> ALB
TCP/UDP, or customers need fixed IPs to allow?  -> NLB
Fixed IPs AND path rules?                       -> NLB in front of an ALB
Traffic must pass a third-party firewall?       -> GWLB
Only one Lambda function behind HTTP?           -> maybe API Gateway or a function URL
```

## What ALB rules can do

Rules are checked by priority; the default rule comes last. A rule can:

- **forward** to one target group, or to several with **weights** (90/10 for a canary release),
- **redirect**, for example HTTP → HTTPS,
- answer with a **fixed response**, for example a 503 page while you work,
- **authenticate** the user first, with Cognito or any OIDC provider.

So one ALB can serve many apps: `api.example.com`, `shop.example.com` and `/admin/*`. That is cheaper than one load balancer per app.

## Health checks

The ALB calls each target regularly. The defaults for instances and IPs:

| Setting | Default |
|---|---|
| Path | `/` |
| Interval | 30 s |
| Timeout | 5 s |
| Healthy after | 5 good answers (a **new** target needs only 1) |
| Unhealthy after | 2 bad answers |
| Good status code | 200 |

- Make a small `/health` page that needs no login and answers quickly.
- Don't check the database in it. If the database has a short problem, **all** servers would become unhealthy at once.
- If **all** targets are unhealthy, the ALB sends traffic to all of them anyway ("fail open").

## Settings worth knowing

| Setting | Default | Note |
|---|---|---|
| **Idle timeout** (ALB) | 60 s | Your app's keep-alive must be **longer**, or you get random 502 errors. Node.js needs `server.keepAliveTimeout = 65000` |
| **Deregistration delay** | 300 s | Time for running requests to finish when a target leaves. 30 s is enough for a normal API and makes deployments faster |
| **Sticky sessions** | Off | Ties a user to one target with a cookie. Better make the app stateless |
| **Deletion protection** | Off | Turn it on in production |
| **Access logs** | Off | Written to S3 |
| Scheme | `internet-facing` | `internal` for services only used inside the VPC |

## Network rules

- An ALB needs subnets in **at least two AZs**, each `/27` or bigger with 8 free addresses.
- Internet-facing: the **load balancer** goes in public subnets, the **targets** in private ones.
- The targets' security group allows the app port only from the load balancer's group ([topic 4](04-security-in-a-vpc.md)).
- An **NLB** can have security groups too, but only if you give it one **when you create it**.

## HTTPS

The certificate comes from **AWS Certificate Manager** (ACM). Public certificates used with ELB have no extra charge and renew by themselves while the DNS validation record exists. The load balancer decrypts the traffic (**TLS termination**) and talks to the servers over HTTP inside the VPC, or over HTTPS if your rules demand it. With **SNI** one listener can hold certificates for many domains.

## What the error codes tell you

| Code from the ALB | Usual cause |
|---|---|
| **502** Bad Gateway | The target closed the connection or sent rubbish; keep-alive too short; app crashed |
| **503** Service Unavailable | The target group is **empty** |
| **504** Gateway Timeout | The target was too slow, or a security group blocks the port |
| **403** | Often a WAF rule |
| **460** | The client gave up before the answer |

In CloudWatch, `HTTPCode_ELB_5XX_Count` counts errors made by the load balancer, `HTTPCode_Target_5XX_Count` those of your app.

## Cost

You pay per hour for each load balancer, plus **capacity units** (LCU for ALB, NLCU for NLB). A unit measures new connections, active connections, data and, for the ALB, rule checks; only the highest of them counts. The public IPv4 addresses are charged as well. An idle load balancer still costs money. See the [pricing page](https://aws.amazon.com/elasticloadbalancing/pricing/).

## Common mistakes

- **Putting the ALB's IP in DNS.** The IPs change. Use its DNS name or a Route 53 alias.
- **Public targets.** People can go around the load balancer, the WAF and HTTPS.
- **Health check on `/` that answers 302** to the login page. Only 200 counts by default, so every target is "unhealthy".
- **One ALB per small app.** Use rules.

---

← [Amazon Route 53](12-route-53.md) | [Section overview](README.md) · [Quick view](notes.md) | [Creating an Application Load Balancer with HTTPS](14-create-an-alb.md) →

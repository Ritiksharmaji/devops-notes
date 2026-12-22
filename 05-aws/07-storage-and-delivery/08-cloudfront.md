# Amazon CloudFront (CDN)

> Part of **AWS storage and content delivery** (GeeksforGeeks AWS tutorial, section 7). Notes are in my own words.

## What it is and why it exists

Your server is in Mumbai. A user in London waits for every image to cross half the world. A **CDN** (content delivery network) keeps copies near the users.

**CloudFront** is the CDN of AWS. It has hundreds of **edge locations** around the world. It gives you:

- **Speed**: cached files come from nearby. Even uncached requests are faster, because they travel on the AWS network.
- **Less load** on your server or bucket.
- **Protection**: HTTPS, basic DDoS protection (AWS Shield Standard) and, if you want, AWS WAF.
- **A private origin**: users never talk to your bucket or load balancer directly.

## How a request travels

```text
User --> nearest edge location --(miss)--> regional edge cache --(miss)--> origin
             |                                                            (S3, ALB,
             +--(hit)--> answer at once                                    any web server)
```

The first user in an area pays the full trip (**Miss**). The next ones get the copy (**Hit**). The response header tells you which: `x-cache: Hit from cloudfront`.

## The words

| Word | Meaning |
|---|---|
| **Distribution** | Your CDN configuration. It gets a name like `d111111abcdef8.cloudfront.net` |
| **Origin** | Where the real content is: S3 bucket, load balancer, API Gateway, Lambda function URL, any HTTP server |
| **Cache behavior** | Rules for one path pattern: `/api/*` goes to the ALB without cache, everything else to S3 |
| **Cache policy** | What makes two requests "the same" (the **cache key**), and how long to keep the copy |
| **Origin request policy** | Which headers, cookies and query strings the origin gets, without being in the cache key |
| **TTL** | How long a copy may live at the edge |
| **Invalidation** | "Forget these files now" |
| **OAC** | Origin Access Control: only CloudFront may read the private bucket |

## Caching well

The **cache key** decides your hit rate. Each extra cookie or header in it creates more copies and more misses. Start with the policies AWS made:

| Managed policy | ID | Use for |
|---|---|---|
| **CachingOptimized** | `658327ea-f89d-4fab-a63d-7e88639e58f6` | Static files. TTL one day by default, up to a year |
| **CachingDisabled** | `4135ea2d-6df8-44a3-9df3-4b5a84be39ad` | APIs and personal pages |

The origin can say how long to cache, with `Cache-Control`. The usual pattern for a React or Vite build:

| File | Header | Why |
|---|---|---|
| `assets/app.3f9c1a.js` | `public, max-age=31536000, immutable` | The name changes with the content, so cache for a year |
| `index.html` | `no-cache` | Must point to the newest files |

With **versioned file names** you hardly need invalidations. When you do:

```bash
DIST_ID=E1ABCDEF234567      # your distribution
aws cloudfront create-invalidation --distribution-id "$DIST_ID" --paths "/index.html" "/images/*"
```

The first 1,000 paths per month are free, and a path with `*` counts as one. An invalidation does not reach the user's **browser** cache.

**Danger:** never cache answers that belong to one user. If `/api/me` is cached without the user in the key, user B sees the data of user A.

## HTTPS and your own domain

- The `*.cloudfront.net` name has HTTPS at once.
- For `www.example.com` you need a certificate in AWS Certificate Manager **in `us-east-1`**, whatever Region you use. Then add the domain to the distribution and point DNS to it (a Route 53 **alias** record).
- Use viewer policy **redirect-to-https**.

## Private content

| Way | Use it for |
|---|---|
| **Signed URL** | One file, or clients without cookies |
| **Signed cookies** | Many files, e.g. all parts of a video or a members' area |

Don't confuse these with S3 **presigned** URLs: those go directly to the bucket and skip the CDN.

## Code at the edge

| | **CloudFront Functions** | **Lambda@Edge** |
|---|---|---|
| Runs | At every edge location | In regional edge caches |
| Language | JavaScript (small runtime) | Node.js, Python |
| Time | Under a millisecond | Up to 30 seconds |
| Events | Viewer request and response | Viewer **and** origin request and response |
| Read the request body | No | Yes |
| Good for | Redirects, URL rewrites, headers, checking a token | Work that needs libraries, the network, or the origin events |

Start with CloudFront Functions. They are simpler and cheaper.

## Extra features worth knowing

- **Origin failover**: a second origin, if the first answers with an error.
- **Origin Shield**: one more cache layer in front of the origin.
- **VPC origins**: the load balancer can stay in a **private** subnet.
- **Geo restriction**: allow or block countries.
- **AWS WAF**: blocks SQL injection, bots, too many requests per IP. The web ACL for CloudFront must be created in `us-east-1`.

## CloudFront vs Global Accelerator

| | CloudFront | Global Accelerator |
|---|---|---|
| Works with | HTTP and WebSocket | Any TCP or UDP |
| Caches | Yes | No |
| Address | A domain name | Two fixed IP addresses |
| For | Websites, APIs, video | Games, VoIP, clients that need fixed IPs, fast Region failover |

## What you pay for

Two models:

1. **Pay as you go**: data transfer to users (price depends on their location), requests, and extras. The "always free" part is 1 TB and 10 million requests per month (checked December 2026).
2. **Flat-rate plans** per distribution (Free, Pro, Business, Premium): a fixed monthly price including WAF, DNS and logs, with no overage charge.

Transfer from an AWS origin (S3, ALB, EC2) to CloudFront is free. So CloudFront in front of S3 is often **cheaper** than S3 alone. Prices: <https://aws.amazon.com/cloudfront/pricing/>

## Common mistakes

- **Certificate in the wrong Region.** It does not show up in the list until it is in `us-east-1`.
- **Invalidate `/*` after each deploy** instead of using versioned names.
- **Forwarding all headers and cookies** for static files. The hit rate falls to zero.
- **Forgetting that a change needs minutes** to reach all edges (`Deploying`).
- **Leaving the origin public.** Attackers then go around CloudFront and WAF.

The full lab with a private bucket is on the next page.

---

← [Disaster recovery](07-disaster-recovery.md) | [Section overview](README.md) · [Quick view](notes.md) | [CloudFront for a private S3 bucket](09-cloudfront-for-private-s3.md) →

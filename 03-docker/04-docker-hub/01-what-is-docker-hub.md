# What is Docker Hub?

> Part of **Docker Hub** (GeeksforGeeks Docker tutorial, section 4). Notes are in my own words.

## What it is and why it exists

You build an image on your laptop. A server, a teammate and a CI job all need the same image. Something has to **store** it and **hand it out**. That something is a **registry**.

**Docker Hub** (`hub.docker.com`) is the registry run by Docker, Inc. Two things make it special:

- It is the **default registry**. When you type `docker pull nginx`, Docker asks Docker Hub, because you did not name another place.
- It holds the **official images** (nginx, postgres, node, alpine ...) that most Dockerfiles start from.

```text
 your laptop                 Docker Hub                  server / CI / teammate
+-----------+   docker push  +-----------------+  docker pull  +-----------+
|  image    | -------------> | yourname/app    | ------------> |  image    |
+-----------+                |   :1.0.0  :1.1.0|               +-----------+
                             +-----------------+
```

GitHub is a good comparison: Git is the tool, GitHub is a place that hosts repositories. Docker is the tool, Docker Hub is a place that hosts image repositories. You can use Docker without Docker Hub, with [another registry](../08-docker-registry/README.md).

## The words you need

| Word | Meaning | Example |
|------|---------|---------|
| **Registry** | The server that stores images | `docker.io` (Docker Hub), `ghcr.io` |
| **Namespace** | Your user name or organization name | `yourname` |
| **Repository** | One named collection of images, usually one app | `yourname/shop-api` |
| **Tag** | A readable label for one version in the repository | `1.4.2`, `latest` |
| **Digest** | A hash of the exact content. It never changes meaning | `sha256:4d88…` |

## How a short name becomes a full name

A full image name has four parts. Docker fills in the missing ones:

```text
docker.io / library / nginx : 1.29-alpine
   |           |        |          |
registry   namespace  repository   tag

nginx                 -> docker.io/library/nginx:latest
yourname/shop-api:2   -> docker.io/yourname/shop-api:2
ghcr.io/org/tool:1    -> ghcr.io/org/tool:1   (not Docker Hub)
localhost:8080/tool:1 -> your own registry on this machine
```

The rule: if the part before the first `/` has a `.` or a `:` in it, or is exactly `localhost`, it is a **registry host**. If not, Docker uses `docker.io`. The namespace `library` is reserved for official images, so nobody types it.

The short and the long name really are the same image:

```bash
docker pull -q alpine:3.22
docker pull -q docker.io/library/alpine:3.22
```

```text
docker.io/library/alpine:3.22
docker.io/library/alpine:3.22
```

## Kinds of images on Docker Hub

Anyone can push a public image, so "it is on Docker Hub" does not mean "it is safe". Docker marks **trusted content** with badges:

| Kind | Who makes it | Name looks like | Trust it? |
|------|--------------|-----------------|-----------|
| **Docker Official Image** | A curated set, reviewed and kept updated | `nginx`, `postgres` (no slash) | Yes, best default |
| **Verified Publisher** | A company that Docker has checked | `grafana/grafana` | Yes, if you trust the company |
| **Docker-Sponsored Open Source** | An open source project sponsored by Docker | `project/image` | Usually |
| **Docker Hardened Images** | Docker: minimal images with few packages and few known bugs | separate catalog | Yes, made for production |
| **Community** | Any person | `someone/thing` | Check first: source link, last update, Dockerfile |

You can search from the terminal and filter on official images:

```bash
docker search --filter is-official=true --limit 3 nginx
```

```text
NAME      DESCRIPTION                STARS     OFFICIAL
nginx     Official build of Nginx.   21450     [OK]
```

`docker search` shows names only, not tags. To see the tags, open the **Tags** page of the repository on the website.

## Reading the tags of an official image

The same app often comes in several **variants**. The tag tells you which one:

| Tag style | What you get | Good for |
|-----------|--------------|----------|
| `node:22` | Full Debian image with many tools | Building, quick tests |
| `node:22-slim` | Debian with fewer packages | Production, when you need glibc |
| `node:22-alpine` | Alpine Linux, very small, uses **musl** instead of glibc | Production, small size. Some native modules need extra work |
| `node:latest` | Whatever the maintainers call the default today | Trying things. Not for a Dockerfile |

**`latest` is only a name.** It does not mean "newest". It is the tag Docker uses when you give none, and it points to whatever was last pushed as `latest`.

## Tag or digest?

A tag can be moved to a new image. A **digest** cannot. This shows the digest of an image you pulled:

```bash
docker image inspect alpine:3.22 --format '{{index .RepoDigests 0}}'
```

```text
alpine@sha256:49340b346798…
```

You can pull by digest. You then get exactly those bytes, today and next year:

```bash
REF=$(docker image inspect alpine:3.22 --format '{{index .RepoDigests 0}}')
docker run --rm "$REF" cat /etc/alpine-release
```

```text
3.22.8
```

- **Tag:** easy to read, and gets security patches when it is rebuilt.
- **Digest:** repeatable, but you must update it yourself (tools such as Renovate or Dependabot can do that for you).

## Public and private repositories

| | Public | Private |
|---|--------|---------|
| Who can pull | Everyone, even without an account | You and the people you invite |
| Shown in search | Yes | No |
| Who can push | Only you and people with write access | Only you and people with write access |
| Free (Personal) plan | Unlimited | 1 repository |

A common mistake is to think that everybody can push to a public repository. **Public means public to read.**

To create one on the website: sign in, **My Hub > Repositories > Create repository**, then pick the namespace, name, a short description and the visibility. The name uses lowercase letters, numbers, `-` and `_`, and **cannot be renamed later**.

## Pull limits

Docker Hub limits how many images you can pull. The current table from Docker's docs (checked December 2026):

| Who is pulling | Limit per 6 hours |
|----------------|-------------------|
| Not logged in | **100** per IPv4 address (or IPv6 /64 network) |
| Personal (free), logged in | **200** |
| Pro, Team, Business, logged in | Unlimited, under fair use |

How it is counted:

- Checking whether a tag has changed is free. Downloading the image counts.
- A multi-platform image counts once **for each architecture** you pull.
- "Per IP address" hurts in an office or CI, where many machines share one address.

When you hit the limit, the registry answers `429` with the text `You have reached your pull rate limit`. The fixes, cheapest first: log in, cache images in CI, use a mirror ([pull-through cache](../08-docker-registry/02-public-repositories.md)), or pay.

### See your own limit

The registry reports the limit in response headers. A `HEAD` request (`curl -I`) reads them without using up a pull:

```bash
TOKEN=$(curl -s "https://auth.docker.io/token?service=registry.docker.io&scope=repository:ratelimitpreview/test:pull" \
  | sed -E 's/.*"token":"([^"]+)".*/\1/')
curl -sI -H "Authorization: Bearer $TOKEN" \
  https://registry-1.docker.io/v2/ratelimitpreview/test/manifests/latest \
  | grep -i '^ratelimit' || echo "no limit headers for this address"
```

```text
ratelimit-limit: 100;w=3600
ratelimit-remaining: 100;w=3600
```

`w=` is the window in seconds. Docker's docs show `w=21600`, which is 6 hours, but my run returned a 1 hour window. Limits change, so **trust the header you get over any table**, including the one above.

## What else Docker Hub does

- **Organizations and teams:** give a group read, write or admin access.
- **Webhooks:** call a URL after each push, for example to start a deployment.
- **Immutable tags:** block overwriting a tag (see [publishing](03-publishing-an-image.md)).
- **Image scanning:** shows known security problems in your image.
- **Automated builds:** Docker Hub built images from your Git repository. This is **deprecated and ends on 1 April 2027**. Use GitHub Actions or another CI tool instead.

## Common mistakes

- **Using `latest` in a Dockerfile.** The build changes without warning. Write `node:22-alpine`.
- **Trusting any image with a good name.** Look for the badge and the source repository.
- **Pushing a private app to a public repository.** Check the visibility before the first push.
- **Keeping secrets in an image.** Anyone who can pull it can read every layer.
- **Blaming the network for `429`.** It is the pull limit. Log in.

---
[Section overview](README.md) · [Quick view](notes.md) | [Log in, pull and push](02-login-pull-and-push.md) →

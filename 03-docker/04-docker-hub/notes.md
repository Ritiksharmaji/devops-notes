# Docker Hub — quick view

## Topics at a glance

| # | Topic | In one line |
|---|-------|-------------|
| 1 | [What is Docker Hub?](01-what-is-docker-hub.md) | The default registry, home of the official images, with pull limits |
| 2 | [Log in, pull and push](02-login-pull-and-push.md) | Log in with a token, and the image name decides where a push goes |
| 3 | [Publishing an image](03-publishing-an-image.md) | Build, tag and push with frozen version tags, for amd64 and arm64 |

## How a name is read

```text
docker.io / library / nginx : 1.29-alpine
registry    namespace  repo    tag

nginx            = docker.io/library/nginx:latest
you/app:2        = docker.io/you/app:2
ghcr.io/you/app  = another registry (there is a dot in the first part)
```

## Cheat sheet

```bash
# no-run  (templates)
docker search --filter is-official=true nginx     # find official images
docker login                                      # Docker Hub, in the browser
printf '%s' "$TOKEN" | docker login -u yourname --password-stdin    # in CI
docker logout

docker pull node:22-alpine
docker pull node@sha256:DIGEST                    # exactly this content
docker pull --platform linux/amd64 node:22-alpine

docker build -t yourname/app:1.4.2 .
docker tag yourname/app:1.4.2 yourname/app:latest
docker push yourname/app:1.4.2
docker push -a yourname/app                       # all local tags of this repository

docker buildx build --platform linux/amd64,linux/arm64 -t yourname/app:1.4.2 --push .
docker buildx imagetools inspect yourname/app:1.4.2     # platforms and digest, no download
```

## Pull limits (docs, December 2026)

| Who | Per 6 hours |
|-----|-------------|
| Not logged in | 100 per IPv4 address or IPv6 /64 network |
| Personal, logged in | 200 |
| Pro, Team, Business | Unlimited, fair use |

Your real limit is in the `ratelimit-limit` header. Over the limit you get `429`.

## Which one when

| Question | Answer |
|----------|--------|
| Which image to start from? | Official first, then Verified Publisher, then the project's own |
| `alpine`, `slim` or full? | `alpine` = smallest, uses musl. `slim` = small, uses glibc. Full = many tools |
| Tag or digest? | Tag = readable, gets patches. Digest = never changes |
| Password or token? | Always a token, with the fewest rights |
| PAT or OAT? | PAT = you. OAT = company servers and CI |
| Which tag in production? | The full version (`1.4.2`) or the digest. Never `latest` |

| Tag | Moves? |
|-----|--------|
| `1.4.2`, `git-3f9c2ab` | Never |
| `1.4`, `1`, `latest` | With each matching release |

## Traps to remember

- **`latest` is only a name.** It is not always the newest, and Docker does not add it when you give another tag.
- **A public repository is public to read.** Only you can push.
- **`docker login -p`** puts the secret in your shell history. Use `--password-stdin`.
- **base64 in `config.json` is not encryption.** Use a credential store.
- **`push access denied`** usually means that your namespace is missing in the name.
- **An image built on a Mac (arm64)** does not start on an amd64 server. Use `--platform`.
- **A secret in any layer is public**, even if a later layer deletes the file.
- **Automated Builds end on 1 April 2027**, and Docker Content Trust is retired. Use CI and Cosign.

### One line to remember

> The **name** says where the image goes, the **tag** says which version, and the **digest** says exactly which bytes.

## Practice questions

1. What does `docker pull redis` really ask for?

<details><summary>Answer</summary>

`docker.io/library/redis:latest`. Docker adds its default registry, the namespace of the official images, and the default tag.

</details>

2. Your CI fails with `429 Too Many Requests` on `docker pull`, but only at busy times. Why, and what can you do?

<details><summary>Answer</summary>

Without a login, pulls are counted per IP address, and the CI machines share one. Log in with a token, cache the base images, use a pull-through cache or your own registry, or take a paid plan.

</details>

3. What is the difference between a tag and a digest?

<details><summary>Answer</summary>

A tag is a label that can be moved to another image. A digest is the hash of the content, so it always means the same image.

</details>

4. You run `docker push myapp:1.0` and get "access denied". What is wrong?

<details><summary>Answer</summary>

The name has no namespace, so Docker tries `docker.io/library/myapp`, which belongs to the official images. Run `docker tag myapp:1.0 yourname/myapp:1.0` and push that name.

</details>

5. You release 1.5.0 after 1.4.2. Which tags move?

<details><summary>Answer</summary>

`1` and `latest` move to the new image. `1.5` and `1.5.0` are new. `1.4` and `1.4.2` stay where they are.

</details>

6. How can one tag work on both an Intel server and an M-series Mac?

<details><summary>Answer</summary>

The tag points to an image index, which lists one image for each platform. The client picks the one for its CPU. You make it with `docker buildx build --platform linux/amd64,linux/arm64 --push`.

</details>

7. Why is an access token better than your password in CI?

<details><summary>Answer</summary>

It can have fewer rights, you can delete it alone without changing your password, and you see where it is used. With two-factor login, the password does not work in the CLI anyway.

</details>

---
[Section overview](README.md)

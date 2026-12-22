# Docker Registry — quick view

## Topics at a glance

| # | Topic | In one line |
|---|-------|-------------|
| 1 | [What is a Docker registry?](01-what-is-a-registry.md) | A server that stores layers, configs and manifests, and serves them over HTTP |
| 2 | [Using public repositories](02-public-repositories.md) | Choose with care, pin the version, and keep your own copy |
| 3 | [Private registries](03-private-registries.md) | Login, TLS, and hosted or self-hosted |
| 4 | [Create a private registry](04-create-a-private-registry.md) | `registry:3` with users, a volume, and garbage collection |

## The picture

```text
registry (server) > repository (one app) > tag (one version) > digest (exact content)

push: layers -> config -> manifest (last)
pull: manifest -> config -> missing layers only
```

## Cheat sheet

```bash
# no-run  (templates)
# run a registry with storage that survives
docker run -d --name registry --restart unless-stopped \
  -p 127.0.0.1:5000:5000 -v registry-data:/var/lib/registry registry:3

# users (bcrypt only)
docker run --rm alpine:3.22 sh -c 'apk add -q apache2-utils && htpasswd -Bbn USER PASS' > auth/htpasswd

# use it
docker login HOST
docker tag app:1.0 HOST/team/app:1.0
docker push HOST/team/app:1.0
docker pull HOST/team/app:1.0

# ask the API
curl -u USER:PASS https://HOST/v2/_catalog
curl -u USER:PASS https://HOST/v2/team/app/tags/list

# free the space after a delete (stop writes first)
docker compose run --rm registry garbage-collect --delete-untagged /etc/distribution/config.yml

# copy all platforms from one registry to another
docker buildx imagetools create -t HOST/mirror/node:22-alpine node:22-alpine

# AWS ECR (login is good for 12 hours)
aws ecr get-login-password | docker login --username AWS --password-stdin ACCOUNT.dkr.ecr.REGION.amazonaws.com
```

## Settings of `registry:3`

| Variable | For |
|----------|-----|
| `REGISTRY_AUTH=htpasswd` with `_HTPASSWD_REALM` and `_HTPASSWD_PATH` | Login |
| `REGISTRY_HTTP_TLS_CERTIFICATE`, `REGISTRY_HTTP_TLS_KEY` | HTTPS |
| `REGISTRY_STORAGE_DELETE_ENABLED=true` | Allow deletes |
| `REGISTRY_PROXY_REMOTEURL` | Work as a pull-through cache |
| `REGISTRY_STORAGE=s3` | Keep images in S3 |

## Which one when

| Situation | Use |
|-----------|-----|
| Open source project | Docker Hub or GHCR, public |
| App runs on AWS, Google Cloud or Azure | ECR, Artifact Registry or ACR |
| Code and CI on GitHub or GitLab | GHCR or the GitLab registry |
| Must stay in-house, needs roles and scanning | Harbor |
| Lab, or a cache for CI | `registry:3` |
| Too many pulls from Docker Hub | A pull-through cache |

## Errors and what they mean

| Message | Cause |
|---------|-------|
| `server gave HTTP response to HTTPS client` | The registry has no TLS, and it is not on localhost |
| `x509: certificate signed by unknown authority` | Self-signed: put the CA in `/etc/docker/certs.d/HOST:PORT/ca.crt` |
| `no basic auth credentials` | `docker login HOST` is missing |
| `manifest unknown` | Wrong tag or name |
| `413 Request Entity Too Large` | The nginx in front limits the body size |
| `ImagePullBackOff` (Kubernetes) | Often a missing pull secret |

## Traps to remember

- **A registry is not Docker Hub.** Docker Hub is one registry of many.
- **No host in the name means Docker Hub**, even when you are logged in somewhere else.
- **`registry:3` has no login by default.** Never open it to the internet like that.
- **Basic auth needs TLS**, or the password can be read on the network.
- **Deleting a tag does not free disk space.** Garbage collection does.
- **Use a named volume.** With the anonymous one, a new container starts empty.
- **`htpasswd` users have no roles.** Everyone can push everything.
- **`registry-mirrors` works only for Docker Hub.**
- **`insecure-registries` turns the protection off.** Test networks only.

### One line to remember

> A registry is a file server for image pieces, each stored under its own hash; **the name decides which one you talk to**.

## Practice questions

1. What is the difference between a registry and a repository?

<details><summary>Answer</summary>

The registry is the server, for example `ghcr.io`. A repository is one named collection of image versions on it, for example `shop/api`.

</details>

2. Ten images use the same base image. How often does the registry store the base layers?

<details><summary>Answer</summary>

Once. Layers are stored under the hash of their content, and each manifest only points to them.

</details>

3. Your registry works with `localhost:5000` on the server, but another machine gets "server gave HTTP response to HTTPS client". Why?

<details><summary>Answer</summary>

Docker allows plain HTTP only for localhost. For every other host it wants HTTPS. Give the registry a certificate, or put a TLS proxy in front.

</details>

4. You deleted 50 old tags through the API, but the disk is still full. What is missing?

<details><summary>Answer</summary>

Garbage collection. The delete only removes the references. Stop writes, then run `registry garbage-collect` with the config file.

</details>

5. What is a pull-through cache, and what does it solve?

<details><summary>Answer</summary>

A registry that fetches a missing image from another registry, keeps a copy, and serves it from then on. It saves pulls against the limit, is faster, and helps when the source is down for a while.

</details>

6. Your app runs on ECS. Would you run your own `registry:3`?

<details><summary>Answer</summary>

Normally no. ECR gives you IAM rights without stored passwords, scanning, lifecycle rules and high availability, and you have no server to look after.

</details>

7. How does the client know that a layer was not changed on the way?

<details><summary>Answer</summary>

It computes the SHA-256 of the bytes that it received and compares it with the digest in the manifest.

</details>

---
[Section overview](README.md)

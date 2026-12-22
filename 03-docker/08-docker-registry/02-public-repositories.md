# Using public repositories

> Part of **Docker Registry** (GeeksforGeeks Docker tutorial, section 8). Notes are in my own words.

## What a public repository is

A **public repository** lets anybody **pull** the image, without an account. Only the owner can **push**. You use public repositories in two ways:

1. As a **user**: base images (`node`, `postgres`) and ready tools.
2. As an **owner**: you share your own open source project.

This page is about both, and about being less dependent on them. For accounts, tokens and the push steps on Docker Hub, see [section 4](../04-docker-hub/README.md).

## The well-known public registries

| Registry | Address | What you find there |
|----------|---------|---------------------|
| **Docker Hub** | `docker.io` (the default) | Official images, most open source |
| **GitHub Container Registry** | `ghcr.io` | Projects from GitHub |
| **Quay.io** (Red Hat) | `quay.io` | Prometheus and many other cloud tools |
| **Amazon ECR Public** | `public.ecr.aws` | AWS images, and a copy of the Docker official images |
| **Microsoft** | `mcr.microsoft.com` | .NET, Playwright, SQL Server |
| **Kubernetes** | `registry.k8s.io` | Kubernetes parts |
| **Distroless** (Google) | `gcr.io/distroless` | Tiny base images with no shell |

Only Docker Hub has short names. For the others you write the full address:

```bash
# no-run  (downloads images)
docker pull postgres:17-alpine
docker pull quay.io/prometheus/prometheus:v3.0.0
docker pull public.ecr.aws/docker/library/node:22-alpine
```

You can look at an image without downloading it. This asks two registries which platforms an image supports:

```bash
for i in registry.k8s.io/pause:3.10 mcr.microsoft.com/dotnet/aspnet:8.0; do
  echo "$i"
  docker buildx imagetools inspect $i | grep -E 'Platform: +linux'
done
```

```text
registry.k8s.io/pause:3.10
  Platform:  linux/amd64
  Platform:  linux/arm/v7
  Platform:  linux/arm64
  Platform:  linux/ppc64le
  Platform:  linux/s390x
mcr.microsoft.com/dotnet/aspnet:8.0
  Platform:  linux/amd64
  Platform:  linux/arm/v7
  Platform:  linux/arm64
```

## Choosing a public image safely

A public image is a program from a stranger that you run on your server. Check these points:

| Question | Good sign | Bad sign |
|----------|-----------|----------|
| Who made it? | Official image, Verified Publisher, or the project itself | A user name you do not know |
| Can I see the source? | Link to a repository with the Dockerfile | No link |
| Is it alive? | Updated in the last weeks | Last push two years ago |
| Is there a clear version tag? | `17.2-alpine` | Only `latest` |
| Is it small? | `alpine`, `slim`, distroless | 2 GB for a simple tool |
| Does a scan look fine? | `docker scout cves IMAGE` shows little | Many critical problems |

You can read a lot from the image itself, before you run it:

```bash
docker image inspect nginx:1.29-alpine --format 'user:    {{.Config.User}}
ports:   {{.Config.ExposedPorts}}
command: {{.Config.Entrypoint}} {{.Config.Cmd}}'
docker history nginx:1.29-alpine --format '{{.Size}}  {{.CreatedBy}}' | cut -c1-80 | head -4
```

```text
user:
ports:   map[80/tcp:{}]
command: [/docker-entrypoint.sh] [nginx -g daemon off;]
50.7MB  RUN /bin/sh -c set -x     && apkArch="$(cat …
0B  ENV ACME_VERSION=0.3.1
0B  ENV NJS_RELEASE=1
0B  ENV NJS_VERSION=0.9.6
```

An **empty user means root**. `docker history` shows the build steps, so you see what was added.

### Pin what you depend on

```dockerfile
FROM node:22-alpine                      # gets patches; can change under you
FROM node:22.11.0-alpine3.20             # exact version; may still be rebuilt
FROM node:22-alpine@sha256:<digest>      # exactly these bytes, always
```

A digest is the strictest choice. Combine it with a bot (Renovate, Dependabot) that opens a pull request when a newer digest exists. If not, you never get security fixes.

## The risk of depending on somebody else

Public registries can fail you in these ways:

- **Pull limits.** Docker Hub counts pulls ([numbers here](../04-docker-hub/01-what-is-docker-hub.md#pull-limits)). Others have limits too: while I wrote this, ECR Public answered a few quick requests without a login with `429 Too Many Requests`.
- **They can be down.** Then your deployment and your autoscaling stop, even though your own code is fine.
- **Images disappear.** An owner can delete a tag or a whole repository.
- **Look-alike names.** `ngnix` in place of `nginx` may be a hostile image.

The answer to all four is to keep **your own copy** of what production needs.

### Option A: copy the image to your registry

```bash
docker run -d --name reg-mirror -p 8162:5000 registry:3 > /dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors -o /dev/null http://localhost:8162/v2/
docker tag alpine:3.22 localhost:8162/mirror/alpine:3.22
docker push -q localhost:8162/mirror/alpine:3.22 | head -1
curl -s http://localhost:8162/v2/mirror/alpine/tags/list
```

```text
localhost:8162/mirror/alpine:3.22
{"name":"mirror/alpine","tags":["3.22"]}
```

`docker tag` and `docker push` copy only the platform you have locally. To copy **all** platforms, straight from registry to registry:

```bash
docker buildx imagetools create -t localhost:8162/mirror/static:1 gcr.io/distroless/static-debian12:latest > /dev/null 2>&1
docker buildx imagetools inspect localhost:8162/mirror/static:1 | grep -E 'Platform: +linux'
```

```text
  Platform:  linux/amd64
  Platform:  linux/arm64/v8
  Platform:  linux/arm/v7
  Platform:  linux/s390x
  Platform:  linux/ppc64le
```

All of them arrived, and nothing was stored in the local image list. Other good tools for this job are `crane` and `skopeo`.

### Option B: a pull-through cache

A **pull-through cache** is a registry that knows another registry. If it has the image, it answers. If not, it fetches it, **keeps a copy**, and then answers:

```text
 docker pull  --->  cache (yours)  --- not there? --->  Docker Hub
                       |  <------------ saves it ----------+
                       +--> next time: answers by itself
```

`registry:3` can do it with one setting:

```bash
docker run -d --name reg-cache -p 8163:5000 \
  -e REGISTRY_PROXY_REMOTEURL=https://registry-1.docker.io \
  registry:3 > /dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors -o /dev/null http://localhost:8163/v2/
echo "before: $(curl -s http://localhost:8163/v2/_catalog)"
docker pull -q localhost:8163/library/busybox:1.37
echo "after:  $(curl -s http://localhost:8163/v2/_catalog)"
```

```text
before: {"repositories":[]}
localhost:8163/library/busybox:1.37
after:  {"repositories":["library/busybox"]}
```

Note `library/busybox`: official images live in the `library` namespace, and here we must write it.

To let every `docker pull` use the cache **without changing any image name**, set it as a mirror on each Docker host:

```bash
# no-run  (Linux host: changes /etc/docker/daemon.json and restarts Docker)
sudo tee /etc/docker/daemon.json <<'JSON'
{ "registry-mirrors": ["https://cache.example.com"] }
JSON
sudo systemctl restart docker
```

If you already have a `daemon.json`, add the line to it and do not replace the file.

Things to know about the cache:

- `registry-mirrors` works **only for Docker Hub** images. A pull from `quay.io` ignores it.
- One `registry:3` cache serves one source, and you **cannot push** to it.
- With a tag, the cache still asks the source whether the tag moved. The first download counts toward your limit.
- If you give the cache a Docker Hub login (for private images or a higher limit), **everybody who reaches the cache can pull with it**. Protect it.

Cloud registries have the same idea built in, for example **ECR pull-through cache rules**.

## Sharing your own project publicly

1. Pick the registry where your users already are: `ghcr.io` for a GitHub project, Docker Hub for the most visibility.
2. Create the repository, set it to **public**, and write how to run it.
3. Publish from CI with version tags for `amd64` and `arm64` ([how](../04-docker-hub/03-publishing-an-image.md)).
4. Never put a secret in it. Public means that everybody can read every layer, also older ones.

On GHCR a new package starts as **private**. You make it public in the package settings.

## Common mistakes

- **Production that pulls from Docker Hub without a login.** It works in tests and fails with `429` on the busy day.
- **`docker run` of a random image with `-v /var/run/docker.sock` or `--privileged`.** This gives it control of your host.
- **Pinning a digest and forgetting it.** You keep old security holes for years.
- **`FROM` without a tag.** That is `latest`, so tomorrow's build may differ.

## Clean up

```bash
docker rm -fv reg-mirror reg-cache
docker image rm localhost:8162/mirror/alpine:3.22 localhost:8163/library/busybox:1.37 > /dev/null
```

---
← [What is a Docker registry?](01-what-is-a-registry.md) | [Section overview](README.md) · [Quick view](notes.md) | [Private registries](03-private-registries.md) →

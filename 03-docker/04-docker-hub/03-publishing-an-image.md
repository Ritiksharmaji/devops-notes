# Publishing an image to Docker Hub

> Part of **Docker Hub** (GeeksforGeeks Docker tutorial, section 4). Notes are in my own words.

## The short version

Publishing is three commands: build, tag, push.

```bash
# no-run  (needs a Docker account)
docker login
docker build -t yourname/hello-api:1.0.0 .
docker push yourname/hello-api:1.0.0
```

If the repository does not exist, the push creates it. The rest of this page is about doing it **well**: clear tags, images that run on every CPU, and versions that you can trust later.

We use a local registry on port 8082 as a stand-in for Docker Hub, so every step runs for real. To do it on Docker Hub, change `localhost:8082/yourname/...` to `yourname/...`.

```bash
docker run -d --name hub-publish-registry -p 8082:5000 registry:3 > /dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors \
  -o /dev/null -w 'registry: HTTP %{http_code}\n' http://localhost:8082/v2/
```

```text
registry: HTTP 200
```

## A small app to publish

```js
// file: server.js
const http = require("node:http");
const version = process.env.APP_VERSION || "dev";
http
  .createServer((req, res) => res.end(`hello from ${version} on ${process.arch}\n`))
  .listen(3000);
```

```dockerfile
# file: Dockerfile
FROM node:22-alpine
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
LABEL org.opencontainers.image.title="hello-api" \
      org.opencontainers.image.version="$APP_VERSION" \
      org.opencontainers.image.source="https://github.com/yourname/hello-api"
WORKDIR /app
COPY server.js .
USER node
CMD ["node", "server.js"]
```

```bash
cat > .dockerignore <<'EOT'
.git
.env
node_modules
EOT
```

The **labels** use the standard `org.opencontainers.image.*` names. Tools and people can then find the source code of an image. The **`.dockerignore`** file keeps `.env` files and Git history out of a public image.

## Naming and tagging

You can give one build several names with several `-t` options:

```bash
IMAGE=localhost:8082/yourname/hello-api
docker build -q --build-arg APP_VERSION=1.4.2 \
  -t $IMAGE:1.4.2 -t $IMAGE:1.4 -t $IMAGE:1 -t $IMAGE:latest . > /dev/null
docker image ls $IMAGE --format '{{.Tag}}  {{.ID}}' | sort
```

```text
1  e76fa919dc7c
1.4  e76fa919dc7c
1.4.2  e76fa919dc7c
latest  e76fa919dc7c
```

One image, four labels. `docker push -a` sends them all:

```bash
IMAGE=localhost:8082/yourname/hello-api
docker push -q -a $IMAGE
curl -s http://localhost:8082/v2/yourname/hello-api/tags/list
```

```text
{"name":"yourname/hello-api","tags":["1","1.4","1.4.2","latest"]}
```

Rules for a tag: letters, digits, `_`, `.` and `-`, at most 128 characters, and it cannot start with `.` or `-`. The repository part must be lowercase.

## Versioning strategy

Most public images use **semantic versioning** (`MAJOR.MINOR.PATCH`) and publish the same build under several tags:

| Tag | Moves when | Who uses it |
|-----|-----------|-------------|
| `1.4.2` | Never. **Treat it as frozen** | Production |
| `1.4` | Each patch (`1.4.3`) | People who want bug fixes only |
| `1` | Each minor version (`1.5.0`) | People who accept new features |
| `latest` | Each stable release | People trying it out |
| `git-3f9c2ab` | Never. One for each commit | CI and debugging: "which code is this?" |

```text
release 1.4.2:   1.4.2   1.4   1   latest   -> image A
release 1.4.3:   1.4.3   1.4   1   latest   -> image B
                 1.4.2                      -> image A   (did not move)
```

Watch the moving tags in practice. We publish 1.4.3:

```bash
IMAGE=localhost:8082/yourname/hello-api
docker build -q --build-arg APP_VERSION=1.4.3 \
  -t $IMAGE:1.4.3 -t $IMAGE:1.4 -t $IMAGE:1 -t $IMAGE:latest . > /dev/null
docker push -q -a $IMAGE > /dev/null
for t in 1.4.2 1.4.3 1.4 latest; do
  printf '%-7s' $t
  docker buildx imagetools inspect $IMAGE:$t --format '{{.Manifest.Digest}}' | cut -c1-19
done
```

```text
1.4.2  sha256:e76fa919dc7c
1.4.3  sha256:16ea3a31241b
1.4    sha256:16ea3a31241b
latest sha256:16ea3a31241b
```

`1.4` and `latest` moved to the new image. `1.4.2` stayed.

**Protect the frozen tags.** By default a push can overwrite any tag. In the repository on Docker Hub, **Settings > General > Tag mutability settings** lets you make all tags, or tags that match a pattern, **immutable**. A second push of `1.4.2` is then refused. With "all tags immutable", `latest` cannot move either, so for the scheme above use a pattern that matches only full versions.

In production, deploy the full version, or even the digest. Never deploy `latest`: you cannot tell what is running, and a rollback has nothing to go back to.

## Multi-platform images

A Mac with an M-series chip and an AWS Graviton server are **arm64**. Most other servers are **amd64**. An image built only for one fails on the other with `no matching manifest` or `exec format error`.

A **multi-platform image** is one tag that points to a list (an **image index**) with one image for each CPU type. The client picks its own:

```text
yourname/hello-api:2.0.0   (index)
   ├── linux/amd64  -> image for Intel/AMD servers
   └── linux/arm64  -> image for Apple silicon, Graviton
```

Build and push both in one command:

```bash
IMAGE=localhost:8082/yourname/hello-api
docker buildx build -q --platform linux/amd64,linux/arm64 \
  --build-arg APP_VERSION=2.0.0 -t $IMAGE:2.0.0 --push . > /dev/null
docker buildx imagetools inspect $IMAGE:2.0.0 | grep Platform
```

```text
  Platform:    linux/amd64
  Platform:    linux/arm64
  Platform:    unknown/unknown
  Platform:    unknown/unknown
```

The two `unknown/unknown` entries are normal. They are **provenance attestations**: small records of how each image was built. BuildKit adds them by default.

Things to know:

- Docker Engine 29 on a fresh install, and Docker Desktop, use the **containerd image store**, which can hold multi-platform images. An older or upgraded engine may answer that multiple platforms are not supported. Then turn that store on, or create a builder with `docker buildx create --driver docker-container --use`.
- **`COPY` works for any platform, `RUN` must execute.** A `RUN` line for a foreign CPU needs emulation (**QEMU**). Docker Desktop includes it. On a Linux host you install it once. Our Dockerfile has no `RUN`, so it needs none.
- Emulation is slow. For compiled languages, build on the native platform and **cross-compile**: start the build stage with `FROM --platform=$BUILDPLATFORM ...` and use the `TARGETARCH` argument.

## Check what you published

Do what a user would do: pull by name, run it, and look at the labels.

```bash
IMAGE=localhost:8082/yourname/hello-api
docker pull -q $IMAGE:2.0.0
docker run -d --name hub-publish-app -p 8083:3000 $IMAGE:2.0.0 > /dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8083
docker image inspect $IMAGE:2.0.0 \
  --format '{{index .Config.Labels "org.opencontainers.image.source"}}'
```

```text
localhost:8082/yourname/hello-api:2.0.0
hello from 2.0.0 on arm64
https://github.com/yourname/hello-api
```

The word after `on` is the CPU type of your machine. On an Intel server the same tag prints `x64`.

## Publishing from CI

In real projects a person does not push from a laptop. A CI job does it when you create a Git tag. This is the usual GitHub Actions shape:

```yaml
name: publish
on:
  push:
    tags: ["v*.*.*"]
jobs:
  image:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: docker/setup-qemu-action@v4
      - uses: docker/setup-buildx-action@v4
      - uses: docker/login-action@v4
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - id: meta
        uses: docker/metadata-action@v6
        with:
          images: yourname/hello-api
          tags: |
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha
      - uses: docker/build-push-action@v7
        with:
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

`metadata-action` turns the Git tag `v1.4.2` into `1.4.2`, `1.4` and a commit tag. Check each action's page for its newest major version. I did not run this workflow here.

## Before you make an image public

1. No secrets in any layer. Look with `docker history --no-trunc IMAGE`. Deleting a file in a later layer does **not** remove it.
2. Small base image and a non-root `USER`.
3. The full version tag exists, not only `latest`.
4. Both `amd64` and `arm64` work.
5. The repository page has a short description and a README: how to run it, ports, environment variables, volumes.
6. A scan shows no serious known problems (`docker scout cves IMAGE`, or Trivy).

Older guides add **Docker Content Trust** (`DOCKER_CONTENT_TRUST=1`) to sign images. It has been retired: Docker's docs gave 8 December 2026 as the shutdown date of its signing service. New projects sign with **Cosign** or **Notation**.

## Common mistakes

- **Pushing over an old version tag.** Two servers with `1.4.2` can then run different code. Release `1.4.3`.
- **Building on an M-series Mac, deploying to amd64.** Build with `--platform`.
- **Forgetting `latest`.** Docker does not add it for you when you give another tag. A user who types no tag gets "not found".
- **Thinking a deleted tag undoes a leak.** Somebody may have pulled it. Change the leaked secret.

## Clean up

```bash
docker rm -fv hub-publish-app hub-publish-registry
docker image rm $(docker image ls localhost:8082/yourname/hello-api --format '{{.Repository}}:{{.Tag}}') > /dev/null
```

---
← [Log in, pull and push](02-login-pull-and-push.md) | [Section overview](README.md) · [Quick view](notes.md)

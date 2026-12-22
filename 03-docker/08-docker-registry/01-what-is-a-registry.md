# What is a Docker registry?

> Part of **Docker Registry** (GeeksforGeeks Docker tutorial, section 8). Notes are in my own words.

## What it is and why it exists

A **registry** is a server that stores container images and hands them out over HTTP. It is the link between the machine that **builds** an image and the machines that **run** it:

```text
 developer / CI                 registry                    servers
 docker build                                               docker run
      |          push        +------------+      pull           |
      +--------------------> |  images    | ------------------> +
                             +------------+
```

Without a registry you would copy tar files by hand (`docker save` and `docker load`). With one, each side needs only a **name**.

## Registry, repository, tag

These three words are often mixed up:

```text
registry: ghcr.io
 ├── repository: shop/api
 │     ├── tag: 1.0.0 ──┐
 │     ├── tag: 1.0.1   │  a tag points to
 │     └── tag: latest  │  one image (digest)
 └── repository: shop/web
       └── tag: 2.3.0
```

- A **registry** is the server. It holds many repositories.
- A **repository** holds the versions of one image.
- A **tag** is a name for one version.

**"Registry" and "Docker Hub" are not the same.** Docker Hub is one registry, run by Docker. Others are GitHub's `ghcr.io`, AWS ECR, and one that you run yourself.

They all work with the same `docker` commands because they follow a shared standard: the **OCI Distribution Specification** (OCI is the Open Container Initiative). So you can move from one to another by changing only the name of the image.

## What is stored

An image is not one big file. The registry keeps small pieces, each saved under the **SHA-256 hash of its content** (the **digest**):

| Piece | What it is |
|-------|-----------|
| **Layer** (a *blob*) | A compressed tar with files |
| **Config** (also a *blob*) | JSON: `CMD`, `ENV`, CPU type, history |
| **Manifest** | JSON: the list of the config and the layers of one image |
| **Index** | JSON: a list of manifests, one for each platform |
| **Tag** | A name that points to a manifest or an index |

This is called **content-addressable storage**. It gives you two things for free:

- **No duplicates.** Ten images built on `node:22-alpine` store its layers once.
- **Safety.** The client hashes what it received. If one byte is wrong, the digest does not match and the pull fails.

## Look at it from the inside

The official server is the image `registry:3`. It is the open source **CNCF Distribution** project. Start one on port 8160:

```bash
docker run -d --name reg-intro -p 8160:5000 registry:3 > /dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors \
  -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8160/v2/
```

```text
HTTP 200
```

`/v2/` is the "are you a registry?" address. Every registry has it. Now push an image that we build ourselves:

```dockerfile
# file: Dockerfile
FROM busybox:1.37
COPY hello.txt /hello.txt
CMD ["cat", "/hello.txt"]
```

```bash
echo "hello from a registry" > hello.txt
docker build -q --provenance=false -t localhost:8160/demo/hello:1.0 . > /dev/null
docker push localhost:8160/demo/hello:1.0
```

```text
The push refers to repository [localhost:8160/demo/hello]
50e86b378332: Pushed
0ad42869f388: Pushed
1.0: digest: sha256:8b7ef8ae6914… size: 696
```

One line for each piece. (`--provenance=false` keeps the example small: it leaves out the build record that BuildKit normally adds.)

### Walk through a pull by hand

A `docker pull` is only a few HTTP requests. First, what is here?

```bash
curl -s http://localhost:8160/v2/_catalog
curl -s http://localhost:8160/v2/demo/hello/tags/list
```

```text
{"repositories":["demo/hello"]}
{"name":"demo/hello","tags":["1.0"]}
```

**Request 1: the manifest.** Ask for the tag, get the list of pieces.

```bash
curl -s -H 'Accept: application/vnd.oci.image.manifest.v1+json' \
  http://localhost:8160/v2/demo/hello/manifests/1.0 | tee manifest.json
```

```text
{
  "schemaVersion": 2,
  "mediaType": "application/vnd.docker.distribution.manifest.v2+json",
  "config": {
    "mediaType": "application/vnd.docker.container.image.v1+json",
    "digest": "sha256:0ff1e2701849…",
    "size": 787
  },
  "layers": [
    {
      "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
      "digest": "sha256:0ad42869f388…",
      "size": 1900545
    },
    {
      "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
      "digest": "sha256:50e86b378332…",
      "size": 126
    }
  ]
}
```

The types with `vnd.docker` are Docker's older names. An image may use the `vnd.oci` names instead. They mean the same thing, and clients accept both.

**Request 2: the config**, by its digest.

```bash
CONFIG=$(grep -A3 '"config"' manifest.json | grep -o 'sha256:[0-9a-f]*')
curl -s http://localhost:8160/v2/demo/hello/blobs/$CONFIG | grep -o '"Cmd":\[[^]]*\]' | head -1
```

```text
"Cmd":["cat","/hello.txt"]
```

**Request 3: the layers.** The last one is our `COPY`:

```bash
LAYER=$(grep -o 'sha256:[0-9a-f]*' manifest.json | tail -1)
curl -s http://localhost:8160/v2/demo/hello/blobs/$LAYER -o layer.tar.gz
tar -tzf layer.tar.gz
echo "asked for: $LAYER" | cut -c1-30
echo "received:  sha256:$(openssl dgst -sha256 -r layer.tar.gz)" | cut -c1-30
```

```text
hello.txt
asked for: sha256:50e86b378332
received:  sha256:50e86b378332
```

The hash of what we received is the name we asked for. That is the safety check from above.

A push goes the other way round: layers first, then the config, and the **manifest last**. So a tag never points to an image that is only half uploaded.

### Shared layers are sent only once

```bash
echo "a second image" > hello.txt
docker build -q --provenance=false -t localhost:8160/demo/hello:1.1 . > /dev/null
docker push localhost:8160/demo/hello:1.1 | grep -E 'exists|Pushed'
```

```text
16b96217feb2: Pushed
0ad42869f388: Layer already exists
```

The busybox layer was already there. Only the new small layer moved. This is why a good **layer order** in the Dockerfile makes deployments fast.

## Types of registry

| Type | Examples | Good for |
|------|----------|----------|
| **Public, hosted** | Docker Hub, GHCR, Quay.io | Open source, base images |
| **Private, hosted in a cloud** | AWS ECR, Google Artifact Registry, Azure ACR | Apps that run in that cloud |
| **Part of a Git platform** | GitHub (GHCR), GitLab | Code, CI and images in one place |
| **Self-hosted, simple** | `registry:3` | Labs, small teams, a cache |
| **Self-hosted, full product** | Harbor, Nexus, Artifactory | Companies that need users, scanning, audit |

The next pages cover [public](02-public-repositories.md) and [private](03-private-registries.md) ones, and then [run our own](04-create-a-private-registry.md).

## Common mistakes

- **Forgetting the host in the name.** `docker push shop/api` goes to Docker Hub, even if you are logged in to ECR. The name decides.
- **Using a tag as proof.** A tag can move. If you must be sure what runs, use the digest.
- **Thinking the registry runs or builds anything.** It only stores and serves files.
- **Old images that nobody deletes.** They cost money. Set a cleanup rule early.

## Clean up

```bash
docker rm -fv reg-intro
docker image rm localhost:8160/demo/hello:1.0 localhost:8160/demo/hello:1.1 > /dev/null
```

---
[Section overview](README.md) · [Quick view](notes.md) | [Public repositories](02-public-repositories.md) →

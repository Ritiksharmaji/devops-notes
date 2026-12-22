# What is a Docker image?

> Part of **Dockerfile and Images** (GeeksforGeeks Docker tutorial, section 3). Notes are in my own words.

## What it is

A **Docker image** is a read-only package with everything an app needs to run: the code, the runtime (such as Node), system libraries, and settings such as the start command.

It does **not** contain a kernel. The container uses the kernel of the host. That is why images are megabytes, while virtual machine disks are gigabytes.

| | Image | Container |
|---|---|---|
| What it is | A package on disk | A process started from that package |
| Can it change? | No, read-only | Yes, it has its own writable layer |
| Made by | `docker build` or `docker pull` | `docker run` |
| Compare to code | A class | An object |
| How many | One | Many from the same image |

## What is inside

An image is a small set of files defined by the **OCI** standard, so Docker, Podman and Kubernetes can all run it:

```text
index        list of platforms (amd64, arm64 ...)
  manifest   for one platform: "this config + these layers"
    config   ENV, CMD, USER, ports, history
    layers   compressed archives with the files
```

This is why the same name `nginx:1.29-alpine` works on an Intel server and on an Apple Silicon Mac: Docker picks the manifest for your CPU.

## Layers

Each instruction that changes files (`FROM`, `COPY`, `ADD`, `RUN`, and `WORKDIR` when it creates a folder) adds a **layer**. The others, such as `ENV` and `CMD`, only change the config and take 0 bytes.

```text
container  [ writable layer ]   <- deleted together with the container
image      [ COPY app       ]   read-only
           [ RUN apk add    ]   read-only
           [ FROM alpine    ]   read-only, shared by many images
```

The layers are stacked by a **union file system** (OverlayFS), so the container sees one normal folder tree. When a container changes a file from the image, the file is first copied up to the writable layer: this is **copy-on-write**.

Two good results: ten images on the same base store that base only **once**, and a push or pull sends only the layers the other side does not have.

```js
// file: app.js
console.log("version 1");
```

```dockerfile
# file: Dockerfile
FROM node:22-alpine
WORKDIR /app
RUN head -c 5000000 /dev/urandom > /app/big.bin
ENV MODE=demo
COPY app.js .
CMD ["node", "app.js"]
```

```bash
docker build -q -t df-layers:1 . > /dev/null
docker image history df-layers:1 --format 'table {{.Size}}\t{{.CreatedBy}}' | head -6 | cut -c1-80
```

```text
SIZE      CREATED BY
0B        CMD ["node" "app.js"]
12.3kB    COPY app.js . # buildkit
0B        ENV MODE=demo
5.01MB    RUN /bin/sh -c head -c 5000000 /dev/urandom …
8.19kB    WORKDIR /app
```

The newest layer is on top. The random 5 MB file stands in for "installed packages".

## Build cache

Before each step, Docker asks: *did I already run this step on the same parent?* If yes, it reuses the result and prints `CACHED`.

| Step | The cache is used when |
|---|---|
| `COPY` / `ADD` | The content of the files is the same (changed times do not matter) |
| `RUN` | The command **text** is the same, and the used `ARG` values are the same |
| Any step | All steps before it were also cached |

**Once one step misses the cache, every step after it runs again.** Change the code and rebuild:

```bash
echo 'console.log("version 2");' > app.js
docker build --progress=plain -t df-layers:2 . 2>&1 | grep -E '^#[0-9]+ (\[[0-9]/|CACHED|DONE)' | grep -A1 -E '\[[2-9]/'
docker run --rm df-layers:2
```

```text
#6 [2/4] WORKDIR /app
#6 CACHED
#7 [3/4] RUN head -c 5000000 /dev/urandom > /app/big.bin
#7 CACHED
#8 [4/4] COPY app.js .
#8 DONE 0.0s
version 2
```

The slow `RUN` step was reused, and only the `COPY` ran. If the `COPY` came first, the slow step would run on every code change. That is the idea behind **cache order**; more in [How to optimize an image](04-optimize-an-image.md).

`RUN apk upgrade` looks the same every day, so it stays cached even when newer packages exist. Use `docker build --pull --no-cache` now and then (often a weekly CI job) for a truly fresh build.

## Names, tags and digests

```text
ghcr.io / yourname / shop-api : 1.4.2
registry  namespace  repository  tag
```

If you leave parts out, Docker fills in defaults: `nginx` means `docker.io/library/nginx:latest`.

| | Tag | Digest |
|---|---|---|
| Example | `node:22-alpine` | `node@sha256:83d9…` |
| Is | A label that a person chose | A hash of the content |
| Can it move? | **Yes**, it can point to a new image tomorrow | **No**, never |
| Use for | Reading and daily work | Exact, repeatable deployments |

**`latest` is only a default name.** It does not mean "newest"; it is whatever was last pushed without another tag. Do not deploy it: you cannot tell which version is running, or roll back by name.

Tagging does not copy anything. It is a second name for the same image:

```bash
docker image tag df-layers:2 df-layers:stable
docker image ls df-layers --format '{{.Tag}} {{.ID}}' | sort
```

```text
1 ec70c09075b9
2 97ba15185dcc
stable 97ba15185dcc
```

`2` and `stable` have the same ID. A good habit is to tag with the version **and** the Git commit, such as `shop-api:1.4.2` and `shop-api:git-3f9c2ab`.

## Useful image commands

| Command | Purpose |
|---|---|
| `docker image ls` (or `docker images`) | List local images |
| `docker image pull nginx:1.29-alpine` | Download an image |
| `docker image inspect IMG` | Show the config: env, command, user, layers |
| `docker image history IMG` | Show the layers and their sizes |
| `docker image tag SRC NEW` | Add another name |
| `docker image push NAME` | Upload to a registry |
| `docker image rm IMG` (or `docker rmi`) | Remove a name, and the data when no name is left |
| `docker image save -o x.tar IMG` / `load -i x.tar` | Move an image as a file, without a registry |
| `docker image prune` | Remove **dangling** images |

Read one value from the config with `--format`:

```bash
docker image inspect df-layers:2 --format 'cmd={{json .Config.Cmd}} dir={{.Config.WorkingDir}} os={{.Os}} layers={{len .RootFS.Layers}}'
```

```text
cmd=["node","app.js"] dir=/app os=linux layers=7
```

With recent Docker versions `docker image ls` shows two sizes. **CONTENT SIZE** is the compressed data, close to what is downloaded. **DISK USAGE** also counts the unpacked files. Compare the same column when you compare images.

### Dangling vs unused

- **Dangling**: an image with no tag, shown as `<none>`. With the classic image store, every rebuild with the same tag leaves one, because the tag moves to the new image. With the newer containerd image store (used for these notes, on Docker 29) a rebuild left no `<none>` entry in the list.
- **Unused**: has a tag, but no container uses it.

```bash
# no-run  (removes things on the whole machine)
docker image prune        # dangling images only
docker image prune -a     # every image without a container, tagged ones too
docker system df          # look at the disk use first
docker builder prune      # the build cache
```

## Common mistakes

- Thinking a change inside a container changes the image. It only touches the writable layer of that container.
- Deleting a big file in a **later** `RUN`. The older layer still has it, so the image does not shrink.
- Building on an Apple Silicon Mac and running on an Intel server: `exec format error`. Build with `--platform linux/amd64`.
- Trusting that a tag never changes. Pin a digest when it matters.
- Leaving secrets in a layer and deleting them later. They are still in the older layer.

## Clean up

```bash
docker image rm df-layers:1 df-layers:2 df-layers:stable
```

---
← [Dockerfile syntax](02-dockerfile-syntax.md) | [Section overview](README.md) · [Quick view](notes.md) | [How to optimize an image](04-optimize-an-image.md) →

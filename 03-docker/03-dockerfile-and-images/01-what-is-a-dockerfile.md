# What is a Dockerfile?

> Part of **Dockerfile and Images** (GeeksforGeeks Docker tutorial, section 3). Notes are in my own words.

## What it is

A **Dockerfile** is a plain text file with the steps to build a **Docker image**. You write the steps once, and `docker build` repeats them for you.

```text
Dockerfile  --docker build-->  image  --docker run-->  container
 (recipe)                    (packed meal)            (meal being eaten)
```

- The **Dockerfile** lives in your Git repo, next to the code.
- The **image** is the read-only result. You can push it to a registry.
- The **container** is a running copy of the image. One image can start many containers.

## Why it exists

Without a Dockerfile you could start a container, install things by hand, and save it with `docker commit`. That works, but nobody can see later what you did. A Dockerfile fixes this:

| Problem | How a Dockerfile helps |
|---|---|
| "It works on my machine" | Everyone builds from the same steps |
| Nobody remembers the server setup | The setup is written in the file |
| Setup changes break things | Changes go through Git and code review |
| Slow manual setup | One command, and unchanged steps come from the cache |

One honest limit: the same Dockerfile does not always give a byte-for-byte equal image. `FROM node:22-alpine` or `apk add curl` can bring newer versions next month. Pin versions (and use lock files) where this matters.

## A first Dockerfile

A tiny Node program with no dependencies:

```js
// file: hello.js
const name = process.argv[2] || "world";
console.log(`Hello, ${name}! Node ${process.versions.node.split(".")[0]} on ${process.platform}`);
```

```dockerfile
# file: Dockerfile
# 1. Start from an image that already has Node
FROM node:22-alpine

# 2. Work inside this folder (created if missing)
WORKDIR /app

# 3. Copy our file from the computer into the image
COPY hello.js .

# 4. The command to run when a container starts
CMD ["node", "hello.js"]
```

The name is `Dockerfile`, with a capital D and no extension. Build it, then run it:

```bash
docker build -t df-hello:1.0 .
docker run --rm df-hello:1.0
docker run --rm df-hello:1.0 node hello.js Ritu
```

```text
Hello, world! Node 22 on linux
Hello, Ritu! Node 22 on linux
```

The platform is `linux` even on a Mac or Windows laptop, because the container runs on a Linux kernel (inside a small VM there).

## Reading the build command

```text
docker build  -t df-hello:1.0  .
              |                |
              name:tag         build context (a folder)
```

The dot at the end is easy to forget. It is the **build context**: the folder whose files the build may use.

- `COPY` can only take files from the context. `COPY ../secret.txt .` does not reach outside it.
- With **BuildKit** (the default builder now), only the files the build needs are sent. The old builder sent the whole folder first.
- A `.dockerignore` file hides files from the context. See [How to optimize an image](04-optimize-an-image.md).

| Option | Meaning |
|---|---|
| `-t name:tag` | Name the image. Repeat it to add more names |
| `-f path` | Use another Dockerfile, such as `-f docker/api.Dockerfile` |
| `--build-arg KEY=value` | Give a value to an `ARG` |
| `--target stage` | Stop at one stage of a multi-stage file |
| `--no-cache` | Run every step again |
| `--pull` | Check the registry for a newer base image |
| `--progress=plain` | Print full step output, good for debugging |
| `--platform linux/amd64` | Build for another CPU type |
| `--check` | Lint the Dockerfile without building it |

`docker build` is the short form of `docker buildx build`. Older tutorials show lines like `Step 1/4` and `Removing intermediate container`: that is the old builder. BuildKit prints `[1/3] FROM ...` and can run independent stages at the same time.

## Check before you build

`--check` finds common problems without running the steps. Here is a file with two mistakes:

```dockerfile
# file: bad.Dockerfile
FROM node:22-alpine as base
WORKDIR /app
COPY hello.js .
CMD node hello.js
```

```bash
docker build --check -f bad.Dockerfile . || true
```

```text
Check complete, 2 warnings have been found!

WARNING: FromAsCasing
'as' and 'FROM' keywords' casing do not match
   1 | >>> FROM node:22-alpine as base

WARNING: JSONArgsRecommended
JSON arguments recommended for CMD to prevent unintended behavior related to OS signals
   4 | >>> CMD node hello.js
```

It exits with an error code when it finds warnings, so it can also stop a CI job.

## When a build fails

The failed step is printed with its line number. Steps before it stay cached, so a fix and a rebuild are quick.

```dockerfile
# file: broken.Dockerfile
FROM alpine:3.22
COPY missing.txt /data/
RUN echo "never reached"
```

```bash
docker build -f broken.Dockerfile -t df-broken . 2>&1 | grep "ERROR" || true
```

```text
ERROR: failed to build: failed to solve: failed to compute cache key: failed to calculate checksum of ref …: "/missing.txt": not found
```

"Not found" on a `COPY` nearly always means one of three things: wrong context folder, a typo, or the file is listed in `.dockerignore`.

## Common mistakes

- **Forgetting the dot**: `docker build -t app` fails because the context is missing.
- **Editing code and running the old image**: files were copied at build time. Build again after a change.
- **Thinking `RUN` happens at start time**: `RUN` happens while building, `CMD` happens when the container starts.
- **Putting secrets in the Dockerfile**: anyone who has the image can find them.
- **Using `docker commit` for real images**: there is no recipe, so nobody can review or rebuild it.

## Clean up

```bash
docker image rm df-hello:1.0
```

---
[Section overview](README.md) · [Quick view](notes.md) | [Dockerfile syntax](02-dockerfile-syntax.md) →

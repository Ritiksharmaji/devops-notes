# How to optimize a Docker image

> Part of **Dockerfile and Images** (GeeksforGeeks Docker tutorial, section 3). Notes are in my own words.

## What "optimized" means

| Goal | Why it matters |
|---|---|
| **Small** | Faster pull, faster deploy and scaling, less storage cost |
| **Fast to build** | You and the CI wait less |
| **Safe** | Fewer packages means fewer security holes; no root, no secrets |

The seven techniques:

1. Use a small base image
2. Keep junk out with `.dockerignore`
3. Order the steps for the cache
4. Use a multi-stage build
5. Clean up in the same layer
6. Use cache mounts for package managers
7. Run as a non-root user

## The example app

A small Express app with one **dev dependency** (`esbuild`), which builds `src/` into `dist/`. It stands for TypeScript, Vite or webpack in a real project.

```js
// file: src/server.js
import express from "express";

const app = express();
app.get("/health", (req, res) => res.json({ status: "ok" }));

const port = process.env.PORT || 3000;
app.listen(port, () => console.log(`listening on ${port}`));
```

```bash
cat > package.json <<'JSON'
{
  "name": "df-opt",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "esbuild src/server.js --minify --outfile=dist/server.js",
    "start": "node dist/server.js"
  },
  "dependencies": { "express": "^5.1.0" },
  "devDependencies": { "esbuild": "^0.25.0" }
}
JSON
# make package-lock.json, without needing Node on this computer
docker run --rm -v "$PWD":/app -w /app -e npm_config_cache=/tmp/npm node:22-alpine \
  npm install --package-lock-only --silent
ls
```

## Before: the easy but bad way

```dockerfile
# file: bad.Dockerfile
FROM node:22-alpine
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build
CMD npm start
```

What is wrong here:

- Any code change breaks the cache at `COPY . .`, so `npm install` runs again every time.
- Dev dependencies, source code and the npm cache all stay in the final image.
- It runs as root, and the shell form plus `npm` stand between Docker and Node.

## After

First, the ignore file:

```text
# file: .dockerignore
node_modules
dist
.git
.env*
*.log
*Dockerfile*
.dockerignore
```

```dockerfile
# file: Dockerfile
# ---- stage 1: build, with all dependencies ----
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY src ./src
RUN npm run build

# ---- stage 2: only what production needs ----
FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

```bash
docker build -q -f bad.Dockerfile -t df-opt:bad . > /dev/null
docker build -q -t df-opt:good . > /dev/null
for tag in bad good; do
  echo "$tag: node_modules $(docker run --rm df-opt:$tag du -sh node_modules | cut -f1), user $(docker run --rm df-opt:$tag id -un)"
done
docker image ls --format '{{.Repository}}:{{.Tag}}  {{.Size}}' | grep -E '^(df-opt|node:22-alpine)'
```

```text
bad: node_modules 13.8M, user root
good: node_modules 4.4M, user node
df-opt:good  243MB
df-opt:bad  268MB
node:22-alpine  240MB
```

The good image adds only 3 MB to the base, the bad one 28 MB. (Your numbers will differ a little.) In a real app with TypeScript, linters and test tools, the difference is much larger.

Check that the small image works:

```bash
docker run -d --name df-opt-c -p 8060:3000 df-opt:good > /dev/null
curl -s --retry 10 --retry-delay 1 --retry-connrefused --retry-all-errors http://localhost:8060/health; echo
docker rm -f df-opt-c > /dev/null
```

```text
{"status":"ok"}
```

## The techniques one by one

### 1. Small base image

| Base | What it is | Good for |
|---|---|---|
| `node:22` | Debian with many build tools, over 1 GB on disk | Build stage when native modules need compilers |
| `node:22-slim` | Debian with the minimum | Safe default for production |
| `node:22-alpine` | Alpine Linux, very small | Small images, if your packages support it |
| `gcr.io/distroless/...` | Runtime only, no shell or package manager | Strict security |
| `scratch` | Empty | One static binary (Go, Rust) |

Alpine uses the **musl** C library, not **glibc**. Some native modules and prebuilt binaries fail or run slower on it. If you see strange errors, try `-slim`.

### 2. `.dockerignore`

It works like `.gitignore`, for the build context. It keeps out:

- `node_modules` from your laptop, which may be built for macOS or Windows and break on Linux
- `.env` and keys, which must never get into an image
- `.git` and logs, which change often and break the cache of `COPY . .`

`!` brings something back: `*.md` followed by `!README.md`.

### 3. Cache order

**Put what changes rarely at the top, and what changes often at the bottom.** Copy the lock file and install first, then copy the code. Change the code and see what runs again:

```bash
echo '// a small change' >> src/server.js
docker build --progress=plain -t df-opt:good . 2>&1 | grep -B1 CACHED | grep -oE '\[(build|stage-1) .*'
```

```text
[build 3/6] COPY package.json package-lock.json ./
[build 4/6] RUN --mount=type=cache,target=/root/.npm npm ci
[stage-1 4/5] RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
[stage-1 5/5] COPY --from=build /app/dist ./dist
```

Both `npm ci` steps came from the cache. With the bad Dockerfile, the full install would run again. Even the last `COPY` was cached here: the build removes comments, so `dist` did not change, and Docker compares **content**.

`npm ci` is better than `npm install` in a build: it installs exactly what the lock file says, and fails if the two files do not match.

### 4. Multi-stage build

Each `FROM` starts a new **stage**. Only the last stage becomes the image. Everything else (compilers, dev packages, source) is thrown away unless you copy it with `COPY --from=`. This is usually the biggest win for compiled languages: build Java with a JDK and run with a JRE, build React with Node and serve it with nginx.

You can also stop at a stage by name: `docker build --target build .` This is handy for running tests in CI.

### 5. Clean up in the same layer

A layer can never make an older layer smaller:

```dockerfile
# file: two.Dockerfile
FROM alpine:3.22
RUN head -c 20000000 /dev/urandom > /tmp/download
RUN rm /tmp/download
```

```dockerfile
# file: one.Dockerfile
FROM alpine:3.22
RUN head -c 20000000 /dev/urandom > /tmp/download \
 && rm /tmp/download
```

```bash
docker build -q -f two.Dockerfile -t df-clean:two . > /dev/null
docker build -q -f one.Dockerfile -t df-clean:one . > /dev/null
docker image ls df-clean --format '{{.Tag}} RUN: {{.Size}}' | sort
```

```text
one RUN: 13.3MB
two RUN: 53.4MB
```

The 20 MB file is gone from `two` when you look inside, but the older layer still carries it. (It adds 40 MB to this number because Docker counts the stored layer and the unpacked copy.)

The common package managers:

| Tool | Command that leaves no junk |
|---|---|
| apk | `apk add --no-cache curl` |
| apt | `apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*` |
| pip | `pip install --no-cache-dir -r requirements.txt` |
| npm | `npm ci --omit=dev` with a cache mount |

Old guides say "join everything into one `RUN` to have fewer layers". The number of layers is hardly a problem now. Join steps that **belong together** (download, use, delete), and keep the rest apart for a better cache.

### 6. Cache mounts

`RUN --mount=type=cache,target=/root/.npm` gives the step a folder that **stays on the builder** between builds, but never goes into the image. When the lock file changes, npm downloads only the new packages.

| Tool | Cache folder |
|---|---|
| npm | `/root/.npm` |
| pip | `/root/.cache/pip` (then do not use `--no-cache-dir`) |
| Maven | `/root/.m2` |
| Go | `/root/.cache/go-build` and `/go/pkg/mod` |

On CI runners that start as a fresh machine each time, this folder starts empty. There, export the layer cache with `--cache-to` and `--cache-from`.

### 7. Non-root and no secrets

If an attacker breaks into the app, a normal user can do less damage than root. Put `USER` **after** the install steps, because those need root.

When a build needs a token, use a **secret mount**. The file exists only during that one `RUN`:

```dockerfile
# file: secret.Dockerfile
FROM alpine:3.22
RUN --mount=type=secret,id=npm_token \
    echo "token has $(wc -c < /run/secrets/npm_token) characters" > /result.txt
CMD ["sh", "-c", "cat /result.txt; ls /run/secrets 2>/dev/null | wc -l"]
```

```bash
printf 'not-a-real-token' > token.txt
docker build -q -f secret.Dockerfile --secret id=npm_token,src=token.txt -t df-secret . > /dev/null
docker run --rm df-secret
```

```text
token has 16 characters
0
```

The build used the token, but the image does not have it.

## Find what is big

- `docker image history IMG` shows the size of every layer.
- `docker run --rm IMG du -sh /app/*` shows the big folders.
- The free tool **dive** lets you look through the layers.
- `docker scout cves IMG` or **Trivy** lists known security holes.

## Common mistakes

- `COPY . .` in the last stage, which brings the source and junk back.
- No `.dockerignore`, so a laptop `node_modules` overwrites the clean one.
- `chown -R` on a big folder in its own `RUN`: it stores all files a second time. Use `COPY --chown=`.
- Saving 20 MB on the base and then losing days to musl problems. Small is good, working is better.

## Clean up

```bash
docker image rm df-opt:bad df-opt:good df-clean:one df-clean:two df-secret
```

---
← [What is a Docker image?](03-what-is-a-docker-image.md) | [Section overview](README.md) · [Quick view](notes.md) | [Build a web server image](05-build-a-web-server-image.md) →

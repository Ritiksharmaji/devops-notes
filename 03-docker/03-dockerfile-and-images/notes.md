# Dockerfile and Images — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [What is a Dockerfile?](01-what-is-a-dockerfile.md) | A text file with the steps to build an image |
| 2 | [Dockerfile syntax](02-dockerfile-syntax.md) | The instructions, and pairs like `CMD` / `ENTRYPOINT` |
| 3 | [What is a Docker image?](03-what-is-a-docker-image.md) | Read-only layers + config, named by tags and digests |
| 4 | [How to optimize an image](04-optimize-an-image.md) | Multi-stage, cache order, small base, non-root |
| 5 | [How to build a web server image](05-build-a-web-server-image.md) | nginx for static files, Node for an API |

## Cheat sheet

```bash
# no-run  (templates)
docker build -t app:1.0 .                    # build from ./Dockerfile
docker build -f api.Dockerfile -t api:1.0 .  # another file
docker build --build-arg VERSION=1.0 .       # value for an ARG
docker build --target build .                # stop at one stage
docker build --pull --no-cache -t app:1.0 .  # completely fresh
docker build --check .                       # lint only
docker build --platform linux/amd64 .        # for another CPU
docker build --secret id=token,src=token.txt .
docker image ls                              # list
docker image history app:1.0                 # layers and sizes
docker image inspect app:1.0                 # config
docker image tag app:1.0 yourname/app:1.0    # second name
docker image rm app:1.0                      # remove
```

## A good production Dockerfile

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build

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

## Which one when

| Pair | Use the first | Use the second |
|---|---|---|
| `COPY` / `ADD` | Almost always | To unpack a local tar, or download with a checksum |
| `CMD` / `ENTRYPOINT` | Default command, easy to replace | The image is a tool with one fixed program |
| `ARG` / `ENV` | Only needed during the build | The running app needs it |
| Exec / shell form | `CMD`, `ENTRYPOINT` | `RUN` |
| Tag / digest | Daily work | Exact, repeatable deployments |
| `RUN` / `CMD` | Build time | Container start |
| `-alpine` / `-slim` | Smallest size, your packages work with musl | glibc needed, fewer surprises |

| `ENTRYPOINT` | `CMD` | `docker run img` | `docker run img X` |
|---|---|---|---|
| - | `["a"]` | `a` | `X` |
| `["e"]` | `["a"]` | `e a` | `e X` |

## Seven ways to a better image

1. Small base image
2. `.dockerignore`
3. Rare changes first, code last
4. Multi-stage build
5. Clean up in the same `RUN`
6. Cache mounts for package managers
7. `USER` that is not root, secrets only with `--secret`

## Traps to remember

- `EXPOSE` does not publish a port. `-p` does.
- A cache miss runs **all** later steps again.
- Deleting a file in a later layer does not make the image smaller.
- `latest` is just a tag name, not "the newest".
- `ARG` and `ENV` are not safe for secrets.
- With the shell form, `SIGTERM` may never reach your app: a slow stop and exit code 137.
- `CMD ['x']` with single quotes is not the exec form.
- An `ARG` before `FROM` must be declared again inside the stage.
- A server must stay in the foreground and listen on `0.0.0.0`.
- `VITE_...` variables are fixed at build time.
- An arm64 image from a Mac does not run on an amd64 server.

### One line to remember

**Dockerfile = recipe, image = read-only layers, container = image + a writable layer + a running process.**

## Practice questions

**1.** Every code change makes `npm ci` run again. Why, and how do you fix it?

<details><summary>Answer</summary>

`COPY . .` stands before the install, so any changed file breaks the cache there and for all later steps. Copy `package.json` and `package-lock.json` first, run `npm ci`, and then copy the code.
</details>

**2.** An image has `ENTRYPOINT ["ping"]` and `CMD ["localhost"]`. What does `docker run img example.com` run?

<details><summary>Answer</summary>

`ping example.com`. The argument replaces `CMD` and is added to `ENTRYPOINT`.
</details>

**3.** `docker stop` takes 10 seconds and the exit code is 137. What is wrong?

<details><summary>Answer</summary>

The app did not react to `SIGTERM`, so Docker sent `SIGKILL` (128 + 9 = 137). Either a shell is PID 1 (use the exec form, or `exec` in the start script), or the app has no `SIGTERM` handler.
</details>

**4.** Line 1 is `RUN curl -o big.zip ...` and line 2 is `RUN rm big.zip`. Is the image small?

<details><summary>Answer</summary>

No. The first layer still has the file. Download, use and delete it in one `RUN`, or do it in an earlier stage of a multi-stage build.
</details>

**5.** Why is a multi-stage build also safer, not only smaller?

<details><summary>Answer</summary>

Compilers, dev packages and source code are not in the final image. An attacker finds fewer tools, and there are fewer packages with known security holes.
</details>

**6.** Is it safe to pass a token with `--build-arg TOKEN=...` if the Dockerfile never prints it?

<details><summary>Answer</summary>

No. Build arguments can be visible in the image history and build metadata. Use `RUN --mount=type=secret,id=token` with `docker build --secret`.
</details>

**7.** What is the difference between a tag and a digest?

<details><summary>Answer</summary>

A tag is a name that can be moved to another image. A digest is a hash of the content, so it always means exactly the same image.
</details>

**8.** Your nginx container exits right after the start. You wrote `CMD ["nginx"]` on a plain Alpine image. Why?

<details><summary>Answer</summary>

nginx goes to the background, the main process ends, and the container stops. Use `CMD ["nginx", "-g", "daemon off;"]`, or the official nginx image.
</details>

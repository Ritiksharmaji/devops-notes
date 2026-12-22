# Docker security best practices

> Part of **Docker Swarm and security** (GeeksforGeeks Docker tutorial, section 10). Notes are in my own words.

## Think about it this way

A container is **not a small VM**. It is a normal process on the host, with walls around it (namespaces, cgroups, capabilities, seccomp). All containers share **one kernel**.

So the plan has two parts:

1. Make it hard to break **into** the app: small, fresh images, few open ports.
2. If someone gets in anyway, make sure they can do **almost nothing**: no root, no extra powers, no writing, no secrets lying around.

What Docker already gives you with no flags: a reduced set of Linux capabilities, a **seccomp** filter that blocks around 44 risky system calls, and an AppArmor profile where the host supports it. Don't switch these off.

## 1. Don't run as root

By default the process in a container is **root** (UID 0). It is limited, but if it escapes, or if you mount a host folder, it acts as root on the host too.

```dockerfile
# file: Dockerfile
FROM node:22-alpine
WORKDIR /app
COPY --chown=node:node server.js .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

```js
// file: server.js
const http = require("node:http");
http.createServer((req, res) => res.end("ok\n")).listen(3000, "0.0.0.0");
process.on("SIGTERM", () => process.exit(0));
```

```bash
docker build -q -t sec2-app . >/dev/null
echo "plain alpine: $(docker run --rm alpine:3.22 id -un)"
echo "my image:     $(docker run --rm sec2-app id -un)"
echo "with --user:  $(docker run --rm --user 10001:10001 alpine:3.22 id -u)"
```

```text
plain alpine: root
my image:     node
with --user:  10001
```

The `node` user already exists in the Node image. In other images, create one: `RUN adduser -D -u 10001 app` (Alpine).

## 2. Drop capabilities

Linux cuts root's power into about 40 pieces called **capabilities**. Docker keeps a small set. Most web apps need **none** of them.

```bash
echo "default:      $(docker run --rm alpine:3.22 grep CapEff /proc/self/status)"
echo "one added:    $(docker run --rm --cap-add NET_ADMIN alpine:3.22 grep CapEff /proc/self/status)"
echo "all dropped:  $(docker run --rm --cap-drop ALL alpine:3.22 grep CapEff /proc/self/status)"
```

```text
default:      CapEff:	00000000a80425fb
one added:    CapEff:	00000000a80435fb
all dropped:  CapEff:	0000000000000000
```

Each bit of the number is one capability. All zeros means that even root in this container has no special power:

```bash
docker run --rm --cap-drop ALL alpine:3.22 chown nobody /etc/passwd 2>&1 || true
```

```text
chown: /etc/passwd: Operation not permitted
```

Pattern: `--cap-drop ALL`, then add back only what breaks, for example `--cap-add NET_BIND_SERVICE`.

**Never use `--privileged` to fix a problem.** It gives all capabilities and access to host devices. In practice, a privileged container **is** root on the host.

## 3. no-new-privileges

A file with the **setuid** bit (like `su`) lets a normal user become root. This flag forbids a process from gaining more rights than it started with.

```bash
docker run --rm --security-opt no-new-privileges alpine:3.22 grep NoNewPrivs /proc/self/status
```

```text
NoNewPrivs:	1
```

## 4. Read-only file system

An attacker likes to drop a script and run it. Take away the place to write.

```bash
docker run --rm --read-only alpine:3.22 sh -c 'echo x > /evil.sh' 2>&1 || true
docker run --rm --read-only --tmpfs /tmp:rw,noexec,nosuid,size=16m alpine:3.22 sh -c 'echo x > /tmp/ok && echo "tmp is writable"'
```

```text
sh: can't create /evil.sh: Read-only file system
tmp is writable
```

Give a `tmpfs` for temporary files and a volume for real data. Mount config files with `:ro`.

## 5. Set limits

With no limit, one leaking or attacked container can eat the whole host.

```bash
docker run --rm --memory 64m --cpus 0.5 --pids-limit 100 alpine:3.22 \
  sh -c 'cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/cpu.max /sys/fs/cgroup/pids.max'
```

```text
67108864
50000 100000
100
```

That is 64 MB, half a CPU (50 ms of every 100 ms), and 100 processes, which stops a "fork bomb".

## 6. Keep secrets out of images and environment

A secret in `ENV` or `ARG` stays **in the image** for anyone who can pull it:

```bash
printf 'FROM alpine:3.22\nENV API_KEY=demo-123\nRUN unset API_KEY\n' | docker build -q -t sec2-leak - >/dev/null 2>&1
docker image inspect -f '{{json .Config.Env}}' sec2-leak | grep -o 'API_KEY=[a-z0-9-]*'
```

```text
API_KEY=demo-123
```

`unset` or `rm` in a later step does not help, as the earlier layer or config remains. Do this instead:

| When | Use |
|---|---|
| During the build (private npm token) | `RUN --mount=type=secret` |
| At run time with Compose | `secrets:` → file in `/run/secrets` |
| At run time in Swarm | `docker secret` |
| In the cloud | The cloud's secret manager |

A build secret is visible only during that one `RUN`:

```dockerfile
# file: Dockerfile.secret
FROM alpine:3.22
RUN --mount=type=secret,id=npm_token \
    test -s /run/secrets/npm_token && echo "token was used" > /result
RUN ls /run/secrets/npm_token 2>/dev/null || echo "gone in the next step" >> /result
```

```bash
printf 'demo-token' > npm_token.txt
docker build -q -f Dockerfile.secret --secret id=npm_token,src=npm_token.txt -t sec2-secret . >/dev/null
docker run --rm sec2-secret cat /result
```

```text
token was used
gone in the next step
```

Environment variables at run time are easy, but anyone with `docker inspect` can read them, and they often end up in crash logs. Files are safer. Also put `.env` and keys in `.dockerignore` and `.gitignore`.

## 7. Never hand out docker.sock

`/var/run/docker.sock` is the remote control of Docker, and the daemon runs as root. Whoever can use it can start a container that mounts the host's `/`. So:

- Mounting the socket in a container = giving that container **root on the host**. The `:ro` flag does **not** help: it protects the file, not the API calls sent through it.
- A user in the **`docker` group** has root-level power too. Add people with care.
- Never open the API on TCP without TLS. For remote work use SSH:

```bash
# no-run  (needs a remote server)
docker context create prod --docker "host=ssh://deploy@server.example.com"
docker --context prod ps
```

If a tool truly needs the socket (a monitoring agent, for example), put a filtering socket proxy in between, or look for a tool that doesn't.

## 8. Rootless mode

Normally the daemon itself is root. **Rootless mode** runs the daemon *and* the containers as a normal user. If someone escapes, they are only that user.

```bash
# no-run  (Linux host, as a normal user; needs the uidmap package)
sudo apt-get install -y uidmap docker-ce-rootless-extras
dockerd-rootless-setuptool.sh install
docker context use rootless
docker info -f '{{.SecurityOptions}}'      # the list contains name=rootless
```

| | Rootful (default) | `userns-remap` | Rootless |
|---|---|---|---|
| Daemon runs as | root | root | normal user |
| Root in the container is, on the host | root | a powerless high UID | your user |
| Limits | none | some features, like host network, clash | no overlay network, no AppArmor, ports under 1024 need extra setup |

## 9. Safe images

- Use **official** or verified images, and a small base (Alpine, slim, distroless). Fewer packages mean fewer holes.
- Pin a version, not `latest`. For full safety pin the **digest**, because a tag can be moved:

```bash
docker image inspect -f '{{index .RepoDigests 0}}' alpine:3.22
```

```text
alpine@sha256:49340b…
```

- **Multi-stage builds** leave compilers and dev packages behind.
- Rebuild often. An image never patches itself.
- Scan in CI. See [Docker security tools](03-security-tools.md).

## 10. Network

- Publish only what the outside needs; use `127.0.0.1:` for local-only ports.
- Remember that published ports [bypass ufw](../07-networking/02-docker-ports.md).
- One network per project, and `internal: true` for databases.

## 11. The host

Update the kernel and Docker Engine: a container escape is usually fixed there. Run little else on the machine, and send logs elsewhere so an attacker can't delete them.

## All of it in one Compose file

```yaml
# file: compose.yaml
name: sec2-demo
services:
  api:
    image: sec2-app
    pull_policy: never            # local demo image
    init: true
    user: "1000:1000"
    read_only: true
    tmpfs:
      - /tmp:size=16m,noexec,nosuid
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    mem_limit: 128m
    cpus: 0.5
    pids_limit: 100
    ports:
      - "127.0.0.1:8202:3000"
    restart: unless-stopped
```

```bash
docker compose up -d 2>/dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://127.0.0.1:8202
docker compose exec -T api sh -c 'id -u; grep -E "CapEff|NoNewPrivs|Seccomp:" /proc/self/status; touch /x' 2>&1 || true
```

```text
ok
1000
CapEff:	0000000000000000
NoNewPrivs:	1
Seccomp:	2
touch: /x: Read-only file system
```

The app works, as a normal user with no capabilities, no way to gain more, and nowhere to write. `Seccomp: 2` means the filter is on.

## Common mistakes

- `--privileged` or `chmod 777` to make an error go away.
- `USER node`, but files owned by root, so the app can't write its uploads. Use `COPY --chown`, and give the volume folder the right owner.
- Mounting `/`, `/etc` or `docker.sock` "just for a tool".
- Believing a private registry makes secrets in images safe.
- Hardening the container and then publishing the database to the world.

## Checklist

| Check | Setting |
|---|---|
| Non-root user | `USER` / `user:` |
| No capabilities | `cap_drop: [ALL]` |
| No privilege gain | `no-new-privileges:true` |
| Read-only root | `read_only: true` + `tmpfs` |
| Limits | memory, CPU, PIDs |
| Secrets as files | `secrets:` |
| No socket mount | search for `docker.sock` |
| Pinned, scanned, small image | tag or digest, CI scan |
| Minimal ports | none, or `127.0.0.1:` |

## Clean up

```bash
docker compose down 2>/dev/null
docker image rm sec2-app sec2-leak sec2-secret >/dev/null
```

---

← [Docker Swarm](01-docker-swarm.md) | [Section overview](README.md) · [Quick view](notes.md) | [Docker security tools](03-security-tools.md) →

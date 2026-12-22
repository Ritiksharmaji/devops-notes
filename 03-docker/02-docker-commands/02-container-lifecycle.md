# Container lifecycle

> Part of **Docker commands** (GeeksforGeeks Docker tutorial, section 2). Notes are in my own words.

## The states

```text
              create                start
   (image) ----------> created ----------> running <-------+
                                            |   |  ^       |
                                      pause |   |  | unpause
                                            v   |  |       |
                                          paused --+       | start / restart
                                                |          |
                      main process ends, stop or kill      |
                                                v          |
                                              exited ------+
                                                |
                                                | rm
                                                v
                                              (gone)
```

| State | Meaning |
|---|---|
| `created` | Exists, but its process was never started |
| `running` | Main process is alive |
| `paused` | Process is frozen, and still uses memory |
| `restarting` | A restart policy is about to start it again |
| `exited` | Process ended. Files, logs and settings are kept until `rm` |
| `dead` | Removal failed half way. Rare |

**The main rule:** a container lives exactly as long as its **main process (PID 1)**. That is why `docker run alpine` stops at once: its default shell has no input, so it ends.

## Step by step

```bash
docker create --name life-web -p 8040:80 nginx:1.29-alpine > /dev/null
state() { docker inspect -f '{{.State.Status}}' life-web; }

echo "after create:  $(state)"
docker start life-web   > /dev/null; echo "after start:   $(state)"
docker pause life-web   > /dev/null; echo "after pause:   $(state)"
docker unpause life-web > /dev/null; echo "after unpause: $(state)"
docker stop life-web    > /dev/null; echo "after stop:    $(state)"
docker start life-web   > /dev/null; echo "start again:   $(state)"
```

```text
after create:  created
after start:   running
after pause:   paused
after unpause: running
after stop:    exited
start again:   running
```

`docker run` is `create` plus `start` in one command.

**`run` or `start`?** `run` always makes a **new** container. `start` brings back an **existing** one with the same settings and files. Running `run` with the same name twice fails:

```bash
docker run -d --name life-web nginx:1.29-alpine || true
```

```text
docker: Error response from daemon: Conflict. The container name "/life-web" is already in use by container "65d75b3b6450…". You have to remove (or rename) that container to be able to reuse that name.
```

Ports, volumes and environment variables are fixed when the container is created. To change them, remove the container and run a new one. That is normal: containers are meant to be replaced.

## `docker run` options you will use

| Option | Meaning | Example |
|---|---|---|
| `-d` | Run in the background | `-d` |
| `--name` | Give it a name | `--name api` |
| `--rm` | Remove it when it exits | `--rm` |
| `-it` | Interactive terminal | `-it alpine sh` |
| `-p` | Publish a port, `host:container` | `-p 8080:80` |
| `-e`, `--env-file` | Environment variables | `-e NODE_ENV=production` |
| `-v`, `--mount` | Volume or bind mount | `-v pgdata:/var/lib/postgresql/data` |
| `--network` | Connect to a network | `--network shop` |
| `-w` | Working folder | `-w /app` |
| `-u` | User that runs the process | `-u 1000:1000` |
| `--entrypoint` | Replace the image's entrypoint | `--entrypoint sh` |
| `--restart` | Restart policy | `--restart unless-stopped` |
| `-m`, `--cpus` | Memory and CPU limits | `-m 512m --cpus 1` |
| `--init` | Small init process as PID 1 | `--init` |
| `--read-only` | Read-only root file system | `--read-only` |
| `--pull` | `missing` (default), `always` or `never` | `--pull always` |

A realistic command:

```bash
docker run -d --name life-api \
  -p 127.0.0.1:8041:3000 \
  -e APP_NAME=shop \
  -m 128m --cpus 0.5 \
  --init \
  --restart unless-stopped \
  node:22-alpine \
  node -e 'require("http").createServer((q,r)=>r.end("hello from "+process.env.APP_NAME+"\n")).listen(3000)'

curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://127.0.0.1:8041
```

```text
babb03537744…
hello from shop
```

`127.0.0.1:` in front of the port means only this machine can reach it.

## `stop` and `kill`

| Command | What happens |
|---|---|
| `docker stop` | Sends **SIGTERM**, waits (10 seconds by default), then sends **SIGKILL** |
| `docker stop -t 30` | Same, but waits up to 30 seconds |
| `docker kill` | Sends SIGKILL at once. No chance to finish work |
| `docker kill -s HUP` | Sends another signal, for example to reload settings |
| `docker restart` | `stop`, then `start` |
| `docker rm -f` | SIGKILL, then remove |

An image can choose another stop signal with `STOPSIGNAL` (nginx uses SIGQUIT).

Your app should catch SIGTERM, finish open requests and exit. There is a trap here: Linux protects **PID 1**, so a process without its own SIGTERM handler ignores the signal, and `docker stop` waits the full time. `sleep` shows this:

```bash
docker run -d --name life-slow alpine:3.22 sleep 300 > /dev/null
docker run -d --name life-init --init alpine:3.22 sleep 300 > /dev/null

docker stop -t 3 life-slow life-init > /dev/null
docker inspect -f '{{.Name}} exit={{.State.ExitCode}}' life-slow life-init
```

```text
/life-slow exit=137
/life-init exit=143
```

- `life-slow` ignored SIGTERM and was killed after 3 seconds: 137 = 128 + 9 (SIGKILL).
- `life-init` stopped immediately: 143 = 128 + 15 (SIGTERM). With `--init` a tiny program is PID 1, passes signals on, and cleans up finished child processes.

Another common cause is the shell form `CMD npm start` in a Dockerfile: the shell gets the signal, not your app. Use `CMD ["node", "server.js"]`.

## Exit codes and `wait`

```bash
docker run -d --name life-job alpine:3.22 sh -c 'echo working; exit 3' > /dev/null
echo "exit code: $(docker wait life-job)"
docker ps -a --filter name=life-job --format '{{.Names}}: {{.Status}}'
```

```text
exit code: 3
life-job: Exited (3) Less than a second ago
```

`docker wait` blocks until the container ends and prints its exit code. It is handy in scripts. The meaning of each code is in the [troubleshooting guide](../11-docker-vs-kubernetes/02-troubleshooting-guide.md).

## Restart policies

| Policy | After a crash | After you `stop` it | After the daemon restarts |
|---|---|---|---|
| `no` (default) | Stays down | Stays down | Stays down |
| `on-failure[:N]` | Restarts if the code is not 0, at most N times | Stays down | Stays down |
| `always` | Restarts | Stays down | **Starts again** |
| `unless-stopped` | Restarts | Stays down | Stays down if you stopped it, otherwise starts |

For most services on one server, choose `unless-stopped`.

```bash
docker run -d --name life-retry --restart on-failure:2 alpine:3.22 sh -c 'echo try; exit 1' > /dev/null
for i in $(seq 1 40); do
  [ "$(docker inspect -f '{{.State.Status}}' life-retry)" = exited ] && break
  sleep 0.5
done
docker inspect -f 'restarts={{.RestartCount}} status={{.State.Status}}' life-retry
docker logs life-retry
```

```text
restarts=2 status=exited
try
try
try
```

One normal run plus two retries. Docker waits a little longer before each try. You can change the policy of a live container with `docker update --restart no life-api`.

A restart policy reacts only when the process **ends**. If the app hangs but does not exit, plain Docker does nothing. A failing `HEALTHCHECK` only marks the container `unhealthy`. Swarm replaces such a container; Kubernetes ignores `HEALTHCHECK` and uses its own **probes**.

## Common mistakes

- **Using `run` each time and collecting old containers.** Use `--rm` for one-off tasks.
- **Starting the app in the background inside the container** (`nginx &`, `service x start`). PID 1 ends and the container stops. Run the app in the foreground.
- **Combining `--rm` and `--restart`.** Docker refuses it.
- **Using `docker kill` on a database.** Give it time: `docker stop -t 60`.

## Clean up

```bash
docker rm -f life-web life-api life-slow life-init life-job life-retry
```

---
← [Docker commands](01-docker-commands.md) | [Section overview](README.md) · [Quick view](notes.md) | [Inspect, logs, copy, clean up](03-inspect-logs-copy-cleanup.md) →

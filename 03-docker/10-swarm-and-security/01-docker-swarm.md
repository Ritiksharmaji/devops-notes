# Docker Swarm

> Part of **Docker Swarm and security** (GeeksforGeeks Docker tutorial, section 10). Notes are in my own words.

## What it is and why it exists

`docker run` and Compose work on **one machine**. If that machine dies, the app dies. If one machine is too small, you are stuck.

**Swarm mode** turns several Docker hosts into one cluster. You say *what* you want ("3 copies of this image, port 80 open") and Swarm keeps it true. This job is called **orchestration**.

It is built into Docker Engine; there is nothing extra to install. (An older separate product, "Classic Swarm", is dead. Ignore guides that run a `swarm` container.)

## Where Swarm stands today

Be honest about this in an interview:

- **Kubernetes is the standard.** Most jobs, cloud services and tools are for Kubernetes.
- **Swarm is not dead.** It still ships in Docker Engine 29 and still gets bug and security fixes. Mirantis has promised to support Swarm inside its own paid product, Mirantis Kubernetes Engine 3, [until at least 2030](https://www.mirantis.com/blog/mirantis-guarantees-long-term-support-for-swarm/).
- It has a small ecosystem, no built-in autoscaling, and few managed cloud offers.

| Choose | When |
|---|---|
| **Compose** | One server is enough |
| **Swarm** | A few servers, a small team that knows Compose, simple needs |
| **Kubernetes** (or ECS) | Autoscaling, many teams, cloud-managed, or career value |

Learning Swarm is still useful: services, replicas, rolling updates and secrets have the same meaning in Kubernetes.

## The words you need

| Word | Meaning | Kubernetes cousin |
|---|---|---|
| **Node** | One Docker host in the swarm | Node |
| **Manager** | Node that stores the state and makes decisions | Control plane |
| **Worker** | Node that only runs containers | Worker node |
| **Service** | The wish: image, number of copies, ports, networks | Deployment + Service |
| **Task** | One copy: one container placed on one node | Pod |
| **Stack** | A group of services from one YAML file | A set of manifests, or a Helm chart |
| **Overlay network** | One network across all nodes | Pod network |
| **Ingress / routing mesh** | A published port is open on **every** node | NodePort |

```text
 you -> docker service create --replicas 3
              |
        +-----v-----+   decides and watches
        |  manager  |
        +--+-----+--+
           |     |
     +-----v+   +v-----+
     |node A|   |node B|
     |web.1 |   |web.2 |
     |web.3 |   |      |     node A dies -> web.1 and web.3 start on node B
     +------+   +------+
```

Managers agree with each other through the **Raft** protocol. It needs a **majority** alive:

| Managers | Can lose |
|---|---|
| 1 | 0 |
| 3 | 1 |
| 5 | 2 |

So use an **odd** number. Two managers are worse than one: losing either one stops all changes. When the majority is lost, running containers go on, but you can't change anything.

## Two images to play with

All commands here run on **one** node, so you can try everything on a laptop. The page tells which copy answered.

```dockerfile
# file: Dockerfile
FROM busybox:1.37
ARG VERSION
ENV VERSION=$VERSION
CMD ["sh", "-c", "mkdir -p /www; echo \"version $VERSION from $HOSTNAME\" > /www/index.html; exec httpd -f -p 8080 -h /www"]
```

```bash
docker build -q --build-arg VERSION=1 -t swarm1-web:1 . >/dev/null
docker build -q --build-arg VERSION=2 -t swarm1-web:2 . >/dev/null
docker image ls --format '{{.Repository}}:{{.Tag}}' swarm1-web
```

```text
swarm1-web:1
swarm1-web:2
```

On a real cluster you must **push** the image to a registry. Every node pulls it from there; Swarm does not copy images, and it does not build.

## Start the swarm

```bash
docker swarm init --advertise-addr 127.0.0.1 >/dev/null
docker node ls --format 'table {{.Hostname}}\t{{.Status}}\t{{.Availability}}\t{{.ManagerStatus}}'
```

```text
HOSTNAME       STATUS    AVAILABILITY   MANAGER STATUS
colima-notes   Ready     Active         Leader
```

`--advertise-addr` is the address other nodes use. On real servers give the **private IP**, and it must be fixed. `127.0.0.1` is only for this one-node test.

To add machines, `init` prints a join command with a secret token:

```bash
# no-run  (needs more machines)
docker swarm join-token worker                          # on the manager: show the command
docker swarm join --token "$TOKEN" 10.0.0.10:2377        # on the new machine
docker node promote node-2                              # make it a manager
docker node update --availability drain node-3          # move work away before maintenance
```

Between nodes open `2377/tcp` (managers), `7946/tcp+udp` (node gossip) and `4789/udp` (overlay data). Keep them closed to the internet, and keep tokens secret: a token lets a machine join your cluster.

## Create a service

```bash
docker network create -d overlay --attachable swarm1-net >/dev/null
docker service create -q --no-resolve-image --init --name swarm1-web \
  --network swarm1-net --replicas 3 -p 8201:8080 swarm1-web:1 >/dev/null
docker service ls
```

```text
ID             NAME         MODE         REPLICAS   IMAGE          PORTS
ompit0vcg14b   swarm1-web   replicated   3/3        swarm1-web:1   *:8201->8080/tcp
```

```bash
docker service ps swarm1-web --format 'table {{.Name}}\t{{.Image}}\t{{.DesiredState}}\t{{.CurrentState}}'
```

```text
NAME           IMAGE          DESIRED STATE   CURRENT STATE
swarm1-web.1   swarm1-web:1   Running         Running 5 seconds ago
swarm1-web.2   swarm1-web:1   Running         Running 5 seconds ago
swarm1-web.3   swarm1-web:1   Running         Running 5 seconds ago
```

- `--no-resolve-image` is here only because the image is local. Leave it out in real life: then Swarm pins the image **digest**, so all nodes run the same bytes.
- `--init` adds a tiny init process, so the container stops fast.

Two modes: **replicated** (N copies, the default) and **global** (`--mode global`, one copy on every node, good for log or monitoring agents).

## Load balancing

The service name resolves to one **virtual IP** (VIP). Swarm spreads connections over the healthy copies.

```bash
docker run --rm --network swarm1-net alpine:3.22 \
  sh -c 'for i in 1 2 3 4 5 6; do wget -qO- http://swarm1-web:8080; done' | sort | uniq -c
```

```text
   2 version 1 from 7926…
   2 version 1 from a3bd…
   2 version 1 from fbed…
```

From outside, use the published port on **any** node, even one that has no copy. The **routing mesh** forwards it. Here a container asks from the node's own network; on a Linux node, `curl http://localhost:8201` does the same.

```bash
docker run --rm --network host alpine:3.22 wget -T 5 -qO- http://127.0.0.1:8201
```

```text
version 1 from 7926…
```

With the mesh, the app sees an internal IP, not the client's. If you need the real client IP, publish with `mode=host`, which opens the port only on nodes that run a copy.

## Scale

```bash
docker service scale -d swarm1-web=5 >/dev/null
until [ "$(docker service ls -f name=swarm1-web --format '{{.Replicas}}')" = "5/5" ]; do sleep 1; done
docker service ls -f name=swarm1-web --format '{{.Name}} {{.Replicas}}'
docker service scale -d swarm1-web=3 >/dev/null
```

```text
swarm1-web 5/5
```

This is by hand. Swarm has **no autoscaler**.

## Self-healing

Kill one container, as if the app had crashed. Nobody restarts it by hand.

```bash
until [ "$(docker service ls -f name=swarm1-web --format '{{.Replicas}}')" = "3/3" ]; do sleep 1; done
VICTIM=$(docker ps -q -f label=com.docker.swarm.service.name=swarm1-web | head -1)
docker kill "$VICTIM" >/dev/null
until docker service ps swarm1-web --format '{{.CurrentState}}' | grep -q Failed; do sleep 1; done
until [ "$(docker service ls -f name=swarm1-web --format '{{.Replicas}}')" = "3/3" ]; do sleep 1; done
docker service ps swarm1-web --filter desired-state=shutdown --format '{{.Name}} {{.CurrentState}} {{.Error}}' | grep Failed
docker service ls -f name=swarm1-web --format '{{.Name}} {{.Replicas}}'
```

```text
swarm1-web.1 Failed 6 seconds ago "task: non-zero exit (137)"
swarm1-web 3/3
```

Swarm compares the **desired state** (3) with the **actual state** (2) and starts a new task. The task is **replaced**, not repaired.

## Rolling update and rollback

```bash
docker service update -q --no-resolve-image --image swarm1-web:2 \
  --update-parallelism 1 --update-order start-first \
  --update-failure-action rollback swarm1-web >/dev/null
docker run --rm --network swarm1-net alpine:3.22 wget -qO- http://swarm1-web:8080 | cut -d' ' -f1-2
```

```text
version 2
```

One copy at a time: start the new one, then stop the old one. Users see no gap, if the app shuts down cleanly and has a healthcheck.

| Flag | Meaning |
|---|---|
| `--update-parallelism 1` | How many tasks at a time (1 is the default) |
| `--update-delay 10s` | Wait between batches |
| `--update-order start-first` | New before old. The default is `stop-first` |
| `--update-failure-action rollback` | Go back by itself if new tasks fail. The default is `pause` |

Not happy with version 2? Go back:

```bash
docker service rollback -q swarm1-web >/dev/null
docker run --rm --network swarm1-net alpine:3.22 wget -qO- http://swarm1-web:8080 | cut -d' ' -f1-2
```

```text
version 1
```

## Secrets

A **secret** is stored encrypted in the managers' log, sent over TLS, and given only to services you name. In the container it is a **file in memory** at `/run/secrets/<name>`, not an environment variable.

```bash
printf 'demo-only-value' | docker secret create swarm1_db_password - >/dev/null
docker service create -q --name swarm1-reader --secret swarm1_db_password \
  alpine:3.22 sh -c 'echo "length: $(wc -c < /run/secrets/swarm1_db_password)"; mount | grep -o "swarm1_db_password type [a-z]*"; sleep 300' >/dev/null
until docker service logs swarm1-reader 2>/dev/null | grep -q type; do sleep 1; done
docker service logs --raw swarm1-reader
docker secret inspect -f '{{.Spec.Name}}: value shown? {{if .Spec.Data}}yes{{else}}no{{end}}' swarm1_db_password
```

```text
length: 15
swarm1_db_password type tmpfs
swarm1_db_password: value shown? no
```

- You can't read a secret back from Docker, and you can't change it. To rotate: create `db_password_v2`, then `docker service update --secret-rm old --secret-add source=new,target=db_password`.
- Official database images read files through variables such as `POSTGRES_PASSWORD_FILE`.
- For settings that are not secret, use `docker config` in the same way.

## Stacks: the real way to work

Nobody types long `service create` commands in production. Write a Compose-style file and deploy it as a **stack**.

```yaml
# file: stack.yaml
services:
  web:
    image: swarm1-web:2
    init: true
    networks: [app]
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:8080/"]
      interval: 3s
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        order: start-first
        failure_action: rollback
      restart_policy:
        condition: on-failure
      resources:
        limits:
          cpus: "0.25"
          memory: 32M
  cache:
    image: redis:8-alpine
    networks: [app]
    secrets: [swarm1_db_password]   # only here to show the syntax
networks:
  app:
secrets:
  swarm1_db_password:
    external: true
```

```bash
docker stack deploy --detach=true --resolve-image never -c stack.yaml swarm1shop
until [ "$(docker stack services swarm1shop --format '{{.Replicas}}' | sort | tr '\n' ' ')" = "1/1 2/2 " ]; do sleep 1; done
docker stack services swarm1shop --format 'table {{.Name}}\t{{.Mode}}\t{{.Replicas}}\t{{.Image}}'
```

```text
Creating network swarm1shop_app
Creating service swarm1shop_web
Creating service swarm1shop_cache
NAME               MODE         REPLICAS   IMAGE
swarm1shop_cache   replicated   1/1        redis:8-alpine
swarm1shop_web     replicated   2/2        swarm1-web:2
```

To change something, edit the file and run the **same** `stack deploy` again. Only the differences are applied.

Differences from `docker compose up`:

| | `docker compose` | `docker stack deploy` |
|---|---|---|
| `build:` | Works | Ignored. Push the image first |
| `container_name`, `depends_on` | Work | Ignored |
| `deploy:` | Only partly used | Fully used |
| File format | Current Compose Specification | The older version 3 format, so some new keys fail |
| Default network | bridge | overlay |

## Common mistakes

- **Data on local volumes.** If a database task moves to another node, its volume stays behind. Pin it with `--constraint node.labels.db==true`, use shared storage, or use a managed database.
- **An even number of managers**, or all managers in one data centre.
- **Images that exist only on one machine.** Other nodes fail with "No such image".
- **Passwords in `environment:`.** They show in `docker service inspect`. Use secrets.
- **Expecting `docker restart` to manage a service.** Work on the service, not on its containers.

## Clean up

`docker swarm leave --force` on the last manager **deletes the whole cluster state**: services, secrets and overlay networks. Good for a test, a disaster in production.

```bash
docker stack rm --detach=false swarm1shop >/dev/null || true
docker service rm swarm1-web swarm1-reader || true
docker secret rm swarm1_db_password || true
until [ -z "$(docker ps -aq -f label=com.docker.swarm.service.name=swarm1-web)$(docker ps -aq -f label=com.docker.swarm.service.name=swarm1-reader)" ]; do sleep 1; done
docker network rm swarm1-net || true
docker swarm leave --force
docker network rm docker_gwbridge
docker image rm swarm1-web:1 swarm1-web:2 >/dev/null
docker info -f 'swarm: {{.Swarm.LocalNodeState}}'
```

```text
docker_gwbridge
swarm: inactive
```

---

[Section overview](README.md) · [Quick view](notes.md) | [Docker security best practices](02-security-best-practices.md) →

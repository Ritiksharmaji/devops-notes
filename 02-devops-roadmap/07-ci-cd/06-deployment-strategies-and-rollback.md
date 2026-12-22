# Deployment strategies and rollback (my addition)

> Part of **CI/CD** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The question

Version 1 is running and users are on it. How do you get to version 2 with little risk?

| Strategy | How | Downtime | Extra servers | Rollback | Good for |
|---|---|---|---|---|---|
| **Recreate** | Stop all v1, start v2 | Yes | None | Slow | Dev; apps that can't run twice |
| **Rolling** | Replace a few at a time | No | Few | Medium: roll again | The default for most services |
| **Blue/green** | Start a full v2 next to v1, then switch all traffic | No | Double, for a while | **Instant**: switch back | Important apps, big changes |
| **Canary** | Send 1–10 % to v2, watch, then more | No | Few | Fast: weight to 0 | High traffic with good monitoring |
| **Feature flag** | Deploy v2 switched off, turn on per user | No | None | Instant: flag off | New features |

```text
rolling      v1 v1 v1 v1 -> v2 v1 v1 v1 -> v2 v2 v1 v1 -> v2 v2 v2 v2
blue/green   [blue v1] <== users          [blue v1]  idle, ready to go back
             [green v2] test it first     [green v2] <== users
canary       95% -> v1, 5% -> v2   ... errors ok? ...   50/50 ... 100% v2
```

Kubernetes details are in [its own notes](../../04-kubernetes/08-advanced/README.md). Here we see the idea with plain Docker and nginx.

## Blue/green by hand

Two versions of an app and a router in front. Only the router has a public port.

```bash
docker network create cd6-net >/dev/null
for v in blue green; do
  docker run -d --name cd6-$v --network cd6-net nginx:1.29-alpine >/dev/null
  docker exec cd6-$v sh -c "echo 'version: $v' > /usr/share/nginx/html/index.html"
done
docker run -d --name cd6-router --network cd6-net -p 127.0.0.1:8340:80 nginx:1.29-alpine >/dev/null
```

A small script writes the router's config and reloads nginx. A **reload** doesn't drop open connections.

```bash
cat > switch.sh <<'SH'
#!/usr/bin/env bash
# switch.sh COLOR : send all traffic to one color
set -euo pipefail
docker exec cd6-router curl -fsS "http://cd6-$1/" >/dev/null || { echo "cd6-$1 is not healthy, no switch"; exit 1; }
docker exec -i cd6-router sh -c 'cat > /etc/nginx/conf.d/default.conf' <<CONF
server {
  listen 80;
  location / { proxy_pass http://cd6-$1; }
}
CONF
docker exec cd6-router nginx -t -q
docker exec cd6-router nginx -s reload 2>/dev/null
echo "traffic -> $1"
SH
get() { curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://127.0.0.1:8340/; }

bash switch.sh blue
sleep 1; get
bash switch.sh green
sleep 1; get
```

```text
traffic -> blue
version: blue
traffic -> green
version: green
```

Something is wrong with green? Rollback is the same command, and takes a second, because blue is still running:

```bash
bash switch.sh blue
sleep 1; curl -s http://127.0.0.1:8340/
```

```text
traffic -> blue
version: blue
```

And if the new version is dead, the script refuses to switch:

```bash
docker stop -t 1 cd6-green >/dev/null
bash switch.sh green 2>/dev/null || true
curl -s http://127.0.0.1:8340/
docker start cd6-green >/dev/null
```

```text
cd6-green is not healthy, no switch
version: blue
```

## Canary with weights

Now 1 request in 10 goes to green.

```bash
docker exec -i cd6-router sh -c 'cat > /etc/nginx/conf.d/default.conf' <<'CONF'
upstream app {
  zone app 64k;                  # share the counter between nginx workers
  server cd6-blue  weight=9;
  server cd6-green weight=1;
}
server {
  listen 80;
  location / { proxy_pass http://app; }
}
CONF
docker exec cd6-router nginx -t -q
docker exec cd6-router nginx -s reload 2>/dev/null
sleep 1
for i in $(seq 1 50); do curl -s http://127.0.0.1:8340/; done | sort | uniq -c
```

```text
  45 version: blue
   5 version: green
```

If green shows no more errors than blue after some minutes, raise the weight: 10 → 50 → 100.

Two things to remember in real life:

- Split by **user** (cookie or user ID), not by request. Otherwise one person jumps between versions.
- A canary without **monitoring per version** is only a slow rolling update. See [Monitoring](../08-monitoring/README.md).

## Who does it for you

| Platform | Rolling | Blue/green | Canary |
|---|---|---|---|
| **Kubernetes** | Built in (Deployment) | Change a Service selector, or Argo Rollouts | Argo Rollouts, Flagger, Gateway API weights |
| **ECS** | Built in | Built in | Built in |
| **Lambda** | – | Alias switch | Weighted alias |
| **nginx, ALB** | – | Switch upstream or target group | Weights |

## Rollback

| Way | Speed | Note |
|---|---|---|
| Switch traffic back (blue/green, canary) | Seconds | The old version must still run |
| Redeploy the previous image tag | Minutes | Works because images are immutable |
| `git revert` and run the pipeline | Pipeline time | Keeps Git and production equal |
| Feature flag off | Seconds | Only for the flagged code |
| **Roll forward** (a quick fix) | Unknown | Tempting under stress. Prefer going back first |

**Code goes back, data does not.** If version 2 dropped a column, version 1 can't run. So make database changes in small steps that work with both versions (expand and contract, see the [previous topic](05-full-pipeline-node-api.md)).

Decide the limits **before** the deploy, for example: "error rate above 2 % for 5 minutes → roll back". In the middle of an incident people argue; a number does not.

## Common mistakes

- Blue/green with a shared database and a migration that breaks blue.
- Deleting the old version right after the switch.
- Sessions kept in the memory of the app. Every switch logs users out. Use Redis or a token.
- A "health check" that only says the process runs, not that it works.
- Never practising the rollback.

## Clean up

```bash
docker rm -f cd6-router cd6-blue cd6-green >/dev/null
docker network rm cd6-net
```

---

← [A full pipeline for a Node API](05-full-pipeline-node-api.md) | [Section overview](README.md) · [Quick view](notes.md) | [Pipeline security](07-pipeline-security.md) →

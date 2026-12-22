# Docker vs Kubernetes — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Docker vs Kubernetes](01-docker-vs-kubernetes.md) | Docker builds and runs containers; Kubernetes manages them on many machines |
| 2 | [Troubleshooting guide](02-troubleshooting-guide.md) | Exit codes, and symptom → cause → fix tables |
| 3 | [Interview questions](03-interview-questions.md) | 30 questions with answers over all sections |

## Docker or Kubernetes?

| Point | Docker (+ Compose) | Kubernetes |
|---|---|---|
| Main job | Build images, run containers | Manage containers at scale |
| Machines | One | Many |
| If a machine dies | App is down | Pods start on other nodes |
| Scaling | By hand | By hand or automatic (HPA) |
| Updates | Stop and start | Rolling update, easy rollback |
| Effort | Low | High |
| Use it for | Development, CI, a small server | Many services, high availability |

They work together: **Docker builds → registry stores → Kubernetes runs.**

## Which one when

| Situation | Choose |
|---|---|
| Local development | Docker + Compose |
| One small app, one server | Docker + Compose |
| A few services on AWS, small team | ECS on Fargate |
| Many services or teams, autoscaling | Managed Kubernetes (EKS, GKE, AKS) |
| Small cluster, simple needs | Docker Swarm |

## Matching names

| Docker | Kubernetes |
|---|---|
| Container | Pod |
| Compose service | Deployment + Service |
| `HEALTHCHECK` | Probes |
| `-p` | Service, Ingress, Gateway API |
| Named volume | PersistentVolumeClaim |
| `--env-file` | ConfigMap, Secret |

## Exit codes

| Code | Meaning | Check |
|---|---|---|
| 0 | Finished normally | Should it have kept running? |
| 1 | App error | Logs |
| 125 | `docker run` failed | Flags, port, name, image |
| 126 | Cannot execute | `chmod +x` |
| 127 | Command not found | Spelling, no bash in Alpine |
| 137 | SIGKILL (128 + 9) | `OOMKilled`, or stop timeout |
| 143 | SIGTERM (128 + 15) | A normal stop |

## Cheat sheet

```bash
# no-run  (templates)
docker ps -a
docker logs --tail 50 NAME
docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}' NAME
docker run --rm -it --entrypoint sh IMAGE
docker port NAME
docker events --since 10m
docker system df

# the same habits in Kubernetes
kubectl get pods
kubectl logs POD
kubectl logs POD --previous        # logs of the crashed container
kubectl describe pod POD
kubectl exec -it POD -- sh
kubectl scale deployment/web --replicas=5
kubectl rollout undo deployment/web
```

## Traps to remember

- Kubernetes does **not** replace `docker build`.
- Kubernetes 1.24 removed **dockershim**, not support for Docker images.
- Kubernetes ignores the `HEALTHCHECK` in your image.
- Compose on one server is not high availability.
- 137 is not always memory. Check `OOMKilled`.
- Inside a container, `localhost` is the container itself.
- An app must listen on `0.0.0.0`, or a published port does not help.
- `exec format error` means the wrong CPU architecture.
- Removing a container removes its logs. Read them first.

### One line to remember

**Docker answers "how do I pack and run this app?", Kubernetes answers "how do I keep many of them running on many machines?"**

## Practice questions

<details><summary>1. Why is "Kubernetes vs Docker Swarm" a fairer comparison than "Kubernetes vs Docker"?</summary>

Kubernetes and Swarm are both orchestrators: they run services across several machines. Docker itself builds images and runs containers on one machine.
</details>

<details><summary>2. You `docker rm -f` a container that has `--restart always`. Does it come back? What about a pod of a Deployment?</summary>

The container does not come back: its restart policy was deleted with it. The pod is replaced, because the Deployment still wants the same number of replicas.
</details>

<details><summary>3. A container has exit code 137 and `OOMKilled=false`. What happened?</summary>

It got SIGKILL for another reason: usually `docker stop` ran out of time because the app ignored SIGTERM, or somebody used `docker kill` or `rm -f`.
</details>

<details><summary>4. The API container gets "connection refused" for `localhost:5432`, but PostgreSQL runs in another container. Fix?</summary>

Put both on the same user-defined network (Compose does it for you) and connect to the service name, for example `db:5432`.
</details>

<details><summary>5. An image built on an Apple silicon Mac fails on an amd64 server with `exec format error`. Fix?</summary>

The image is arm64. Build for the server: `docker buildx build --platform linux/amd64 …`, or build a multi-platform image for both.
</details>

<details><summary>6. A startup has one Node API and one database. Should it use Kubernetes?</summary>

Probably not yet. Compose on one server, or ECS on Fargate with a managed database, is cheaper and easier to run. The image stays the same if they move to Kubernetes later.
</details>

<details><summary>7. What does "desired state" mean?</summary>

You declare the result you want, such as 3 replicas of version 1.4. The system compares it with reality all the time and corrects differences by itself.
</details>

---
[Section overview](README.md) · [Docker overview](../README.md)

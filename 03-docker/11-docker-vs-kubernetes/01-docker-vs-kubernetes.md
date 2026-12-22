# Docker vs Kubernetes

> Part of **Docker vs Kubernetes** (GeeksforGeeks Docker tutorial, section 11). Notes are in my own words.

## The short answer

- **Docker** builds images and runs containers, normally on **one machine**.
- **Kubernetes** (K8s) runs containers across **many machines** and keeps them in the state you asked for.

"Docker or Kubernetes?" is a slightly wrong question. Most teams use **both**: Docker to build the image, Kubernetes to run it. The fair comparison is Kubernetes with **Docker Swarm** or **Docker Compose**, because those also manage groups of containers.

```text
 Your laptop / CI                         Production cluster

 Dockerfile --docker build--> image --push--> Registry
                                                 |
                                                 | pull
                                                 v
                                      Kubernetes: 3 nodes, 10 copies,
                                      each node runs containerd
```

## What problem Kubernetes solves

With `docker run` or Compose on one server, these jobs are yours:

| Question | Docker on one server | Kubernetes |
|---|---|---|
| The server dies. Who starts the app elsewhere? | You | The scheduler places new pods on healthy nodes |
| Traffic grows. Who adds copies? | You, by hand | `kubectl scale`, or automatically with an HPA |
| How do I deploy without downtime? | A script or a proxy you set up | Rolling update is the default for a Deployment |
| The new version is bad | Start the old tag again | `kubectl rollout undo` |
| How do services on different machines find each other? | Extra tools | Service names in cluster DNS |
| The process hangs but does not exit | Marked `unhealthy`, nothing more | A failing liveness probe restarts it |

The key idea is **desired state**. You do not say "start a container". You say "there must be 3 copies of this", and Kubernetes compares wish and reality all the time and repairs the difference.

## Desired state, seen from the Docker side

Plain Docker repairs one case only: a process that exits. This demo removes a container and shows that nobody brings it back.

```bash
docker run -d --name k8s-cmp --restart always nginx:1.29-alpine > /dev/null
docker inspect -f 'policy={{.HostConfig.RestartPolicy.Name}} status={{.State.Status}}' k8s-cmp

docker rm -f k8s-cmp > /dev/null
echo "containers named k8s-cmp now: $(docker ps -aq --filter name=k8s-cmp | wc -l | tr -d ' ')"
```

```text
policy=always status=running
containers named k8s-cmp now: 0
```

In Kubernetes, if you delete a pod that belongs to a Deployment, a new one appears within seconds, because the wish "3 copies" is still stored in the cluster.

## The same app in both

**Compose**, for one machine:

```yaml
# file: compose.yaml
services:
  web:
    image: nginx:1.29-alpine
    ports:
      - "8225:80"
    restart: unless-stopped
```

```bash
docker compose -p k8scmp up -d --quiet-pull 2> /dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8225 | grep '<title>'
docker compose -p k8scmp down 2> /dev/null
```

```text
<title>Welcome to nginx!</title>
```

**Kubernetes**, for a cluster. The same image, with three copies behind one name:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          ports:
            - containerPort: 80
          resources:
            requests: { cpu: 50m, memory: 32Mi }
            limits: { memory: 64Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: { app: web }
  ports:
    - port: 80
```

```bash
# no-run (needs a Kubernetes cluster)
kubectl apply -f web.yaml
kubectl scale deployment/web --replicas=5
kubectl set image deployment/web web=nginx:1.30-alpine
kubectl rollout undo deployment/web
```

More YAML, but you also get spreading over nodes, load balancing, self-healing and rolling updates.

## Names that match

| Docker | Kubernetes | Difference |
|---|---|---|
| Container | **Pod** | A pod holds one or more containers that share network and volumes |
| Compose service | **Deployment** + **Service** | One runs the copies, the other gives them a stable name |
| `docker run --restart` | `restartPolicy` + controllers | A controller can also create the pod on another node |
| `HEALTHCHECK` | **Liveness, readiness, startup probes** | Kubernetes ignores the image's `HEALTHCHECK` |
| `-p 8080:80` | Service (`NodePort`, `LoadBalancer`), Ingress or Gateway API | |
| Named volume | **PersistentVolumeClaim** | Storage can follow the pod to another node |
| `--env-file` | **ConfigMap** and **Secret** | Secrets are not encrypted in storage by default |
| User-defined network | One flat pod network + **NetworkPolicy** | Pods can reach each other unless a policy blocks it |
| `docker ps`, `logs`, `exec` | `kubectl get pods`, `logs`, `exec` | Almost the same habits |

## Docker, Compose, Swarm, Kubernetes

| Point | Docker / Compose | Docker Swarm | Kubernetes |
|---|---|---|---|
| Machines | One | Many | Many |
| Setup | Very easy | Easy (`docker swarm init`) | Hard alone, easier as a managed service |
| Learning effort | Small | Medium | Large |
| Move to another machine on failure | No | Yes | Yes |
| Automatic scaling by load | No | No | Yes (HPA, needs metrics) |
| Rolling update and rollback | No | Yes | Yes, with more control |
| Extra tools (Helm, operators, monitoring) | Few | Few | Very many |
| Jobs on the market | A basic skill everywhere | Few | Many |
| Good for | Local work, CI, one small server | A small cluster with simple needs | Many services, high availability, several teams |

## "Kubernetes removed Docker": what really happened

Kubernetes used to include an adapter called **dockershim** to talk to Docker Engine. It was removed in version **1.24** (2022). Since then a node normally runs **containerd** or **CRI-O**.

What this changes for you:

- **Images built with Docker still work.** They follow the OCI standard.
- On a node, `docker ps` does not show the pods. Use `crictl ps`.
- Pods that mounted `/var/run/docker.sock`, for example to build images, stopped working. Build in CI, or use BuildKit.
- Docker Engine as a runtime is still possible with a separate adapter, `cri-dockerd`.

## Which one to choose

| Situation | Choose |
|---|---|
| Learning, local development | Docker + Compose |
| One small app on one server, short downtime is OK | Docker + Compose |
| A few services on AWS, small team, no wish to run a cluster | A managed service such as **Amazon ECS on Fargate** ([ECS notes](../../05-aws/ecs.md)) |
| Many services, several teams, autoscaling, or more than one cloud | Kubernetes, managed (EKS, GKE, AKS) |
| You already run a small Swarm that works | Keep it |

Kubernetes has a cost: control plane, upgrades, monitoring, and people who understand it. **Start with the simplest thing that meets your need.** Because the image is standard, you can move later.

**Learning order:** Docker first, then Compose, then Kubernetes. Pods, probes and Services make sense only when images, ports and networks are clear.

To try Kubernetes on your laptop, use **kind**, **minikube**, or the Kubernetes switch in Docker Desktop.

## Common mistakes

- **Saying "Kubernetes replaces Docker".** It replaces manual container management, not image building.
- **Using Kubernetes for one small app.** You will spend more time on the cluster than on the app.
- **Using Compose files in production and expecting high availability.** One machine is one point of failure.
- **Building on the cluster nodes.** Build in CI, push to a registry, let the cluster pull.
- **Deploying `:latest`.** A rollback needs a different, known tag.

---
[Section overview](README.md) · [Quick view](notes.md) | [Troubleshooting guide](02-troubleshooting-guide.md) →

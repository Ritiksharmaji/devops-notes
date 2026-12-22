# Introduction to Kubernetes

> Part of **Kubernetes basics** (GeeksforGeeks Kubernetes tutorial, section 1). Notes are in my own words.

## What it is

**Kubernetes** (short: **K8s**, 8 letters between K and s) is an open source system that runs containers on a **group of machines** and keeps them running the way you asked. Google released it in 2014, using its experience with running containers inside the company. The name is Greek for "helmsman".

Running containers across many machines automatically is called **container orchestration**.

## The problem it solves

`docker run` is fine for one server. Then the app grows:

| Question | With plain Docker | With Kubernetes |
|---|---|---|
| A container crashes at 3 a.m. | A restart policy helps on that host | Restarted, or replaced |
| The whole server dies | You start everything elsewhere by hand | Pods of a Deployment are created again on other nodes |
| Traffic needs 10 copies | You start them and edit the proxy | Change `replicas: 10` |
| Which server has free memory? | You check | The **scheduler** decides |
| How does `web` find `api`? | Works on one host's network | A **Service** gives one stable name for all copies |
| New version with no downtime | Your own script | **Rolling update**, and one command to go back |
| Config and passwords | Files on each server | **ConfigMap** and **Secret** objects |

## The main idea: desired state

You don't tell Kubernetes the steps. You write down the **result you want**, and it works on it without stopping.

```text
        you write                 Kubernetes repeats forever
   +------------------+        +--------------------------------+
   | desired state    |        | 1. look at the actual state     |
   | "3 copies of     | -----> | 2. compare it with the desired  |
   |  nginx:1.29"     |        | 3. fix the difference           |
   +------------------+        +--------------------------------+
```

This is a **control loop** (or reconcile loop), and the program that runs it is a **controller**. A thermostat is the same idea: you set 22 degrees, it switches the heater on and off.

- **Imperative**: "start a container, then another one".
- **Declarative**: "there should be 3". If one disappears, you do nothing.

## See it work

You need a cluster ([local cluster](05-local-cluster-minikube-kind.md)). This file is the desired state:

```yaml
# file: hello.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
spec:
  replicas: 3
  selector:
    matchLabels: { app: hello }
  template:
    metadata:
      labels: { app: hello }
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          ports:
            - containerPort: 80
          resources:
            requests: { cpu: 20m, memory: 32Mi }
            limits: { memory: 64Mi }
```

```bash
kubectl create namespace intro
kubectl apply -n intro -f hello.yaml
kubectl rollout status -n intro deployment/hello --timeout=120s
kubectl get pods -n intro
```

Output looks like this (example):

```text
NAME                     READY   STATUS    RESTARTS   AGE
hello-6c9f7d8b5c-4xk2p   1/1     Running   0          20s
hello-6c9f7d8b5c-9lqzt   1/1     Running   0          20s
hello-6c9f7d8b5c-tm7wd   1/1     Running   0          20s
```

Now delete one Pod. You did not change the desired state, so a new one takes its place:

```bash
POD=$(kubectl get pods -n intro -l app=hello -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod -n intro "$POD"
kubectl rollout status -n intro deployment/hello --timeout=120s
kubectl get pods -n intro
```

You see 3 Pods again, one with a new name and a small age. To really have fewer, change the desired state:

```bash
kubectl scale -n intro deployment/hello --replicas=1
```

## The words you meet first

| Word | Meaning |
|---|---|
| **Cluster** | All the machines together |
| **Node** | One machine (VM or physical) |
| **Control plane** | The part that decides; stores the desired state |
| **Pod** | Smallest unit: one or a few containers that share an IP |
| **Deployment** | "Keep N copies of this Pod", with updates and rollback |
| **ReplicaSet** | Made by a Deployment; does the counting |
| **Service** | One stable name and IP in front of changing Pods |
| **Ingress / Gateway API** | HTTP routing from outside to Services |
| **ConfigMap / Secret** | Settings / sensitive values |
| **PersistentVolume** | Storage that outlives a Pod |
| **Namespace** | A folder-like group for names, access rules and quotas |

## What Kubernetes does not do

- It does **not build images**. You build with Docker or CI, and push to a registry.
- It does **not fix your app**. A slow or stateful design is still slow or stateful.
- It includes no database, message queue, or full logging and monitoring system. You add them.
- It does not replace containers. It uses a runtime such as **containerd** to run them. Images made with Docker work without change.

## When not to use it

Kubernetes has a real cost: more parts, more YAML, regular upgrades, and people who understand it. A simpler choice is often better:

| Situation | Better choice |
|---|---|
| One small app, one server | Docker Compose |
| Website or API, small team | A PaaS, or a managed container service (AWS ECS/Fargate, Google Cloud Run) |
| Functions that run sometimes | Serverless (AWS Lambda) |
| Nobody has time for operations | Any managed service |

It starts to pay off with **many services**, several teams, real scaling needs, or when you must run the same way on different clouds.

## Common mistakes

- Using Kubernetes because it is popular, not because there is a problem it solves.
- Creating bare Pods by hand. If the node dies, nobody recreates them. Use a **Deployment**.
- Fixing things by hand on a node. The controller will put the old state back; change the YAML instead.
- "Self-healing" is not a backup. If you delete the data, Kubernetes keeps it deleted.

## Clean up

```bash
kubectl delete namespace intro
```

---

[Section overview](README.md) · [Quick view](notes.md) | [Physical servers vs VMs vs containers](02-servers-vms-containers.md) →

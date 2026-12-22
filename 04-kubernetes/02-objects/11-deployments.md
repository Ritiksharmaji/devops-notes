# Deployments

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## What it is and why it exists

A **Deployment** runs a stateless app (web server, API, worker) and **changes it safely**. You describe the wanted state; the Deployment gets there step by step, and can go back.

It does not manage Pods directly. It manages **ReplicaSets**, one per version:

```text
Deployment web
  |-- ReplicaSet web-6c9f…   (image 1.28)   3 -> 2 -> 1 -> 0      old version
  '-- ReplicaSet web-7d4b…   (image 1.29)   0 -> 1 -> 2 -> 3      new version
```

The old ReplicaSet stays with 0 Pods. That is what makes a rollback fast.

| | Pod | ReplicaSet | Deployment |
|---|---|---|---|
| Runs containers | Yes | Through Pods | Through ReplicaSets |
| Heals and scales | No | Yes | Yes |
| Rolling update, rollback, history | No | No | **Yes** |

## Create one

```bash
kubectl create namespace obj-deploy
```

```yaml
# file: web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  annotations:
    kubernetes.io/change-cause: "first version, nginx 1.28"    # shown in the history
spec:
  replicas: 3
  revisionHistoryLimit: 5          # old ReplicaSets to keep (default 10)
  progressDeadlineSeconds: 60      # report "stuck" after this time (default 600)
  selector:
    matchLabels:
      app: web                     # can't be changed later
  strategy:
    type: RollingUpdate            # the default
    rollingUpdate:
      maxSurge: 1                  # at most 1 Pod more than 3
      maxUnavailable: 0            # never fewer than 3 ready Pods
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.28-alpine
          ports:
            - containerPort: 80
          readinessProbe:          # "may I get traffic?"
            httpGet:
              path: /
              port: 80
            periodSeconds: 2
          resources:
            requests: {cpu: 20m, memory: 32Mi}
            limits: {memory: 128Mi}
```

```bash
kubectl apply -f web.yaml -n obj-deploy
kubectl rollout status deployment/web -n obj-deploy --timeout=80s
kubectl get deployment,rs,pods -n obj-deploy
```

Output looks like this (example). Read the names: Deployment → ReplicaSet → Pod.

```text
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/web   3/3     3            3           15s

NAME                             DESIRED   CURRENT   READY   AGE
replicaset.apps/web-6c9f7d5b8c   3         3         3       15s

NAME                       READY   STATUS    RESTARTS   AGE
pod/web-6c9f7d5b8c-4hx9z   1/1     Running   0          15s
...
```

| Column | Meaning |
|---|---|
| `READY` | Ready Pods / wanted Pods |
| `UP-TO-DATE` | Pods that already have the newest template |
| `AVAILABLE` | Pods that users can use |

A starter file without typing: `kubectl create deployment web --image=nginx:1.29-alpine --dry-run=client -o yaml`.

## Rolling update

**A new rollout starts only when `spec.template` changes**: image, env, labels of the Pods, resources and so on. Changing `replicas` is just scaling.

```bash
kubectl set image deployment/web nginx=nginx:1.29-alpine -n obj-deploy     # container-name=image
kubectl annotate deployment/web kubernetes.io/change-cause="upgrade to nginx 1.29" --overwrite -n obj-deploy
kubectl rollout status deployment/web -n obj-deploy --timeout=80s
kubectl get rs -n obj-deploy                                               # two now, the old one has 0 Pods
```

`kubectl set image` is good for learning. In a team, change the file in git and run `kubectl apply`, so that the file and the cluster stay equal.

### maxSurge and maxUnavailable

| Field | Means | Default | Percent is rounded |
|---|---|---|---|
| **maxSurge** | How many **extra** Pods are allowed | 25% | **Up** |
| **maxUnavailable** | How many Pods may be **missing** | 25% | **Down** |

With 3 replicas and the defaults: surge 1, unavailable 0. Both can't be 0, because then nothing could move.

| Settings | Effect | Choose it when |
|---|---|---|
| `1` / `0` | Slow, always full capacity | Production, the safe choice |
| `100%` / `0` | All new Pods at once, then remove the old | Room for twice the Pods |
| `0` / `1` | No extra Pods | Cluster has no free room |

### Zero downtime needs more than a rolling update

1. **Readiness probe.** Without it, a Pod counts as ready as soon as its process starts, and users get errors.
2. **Clean stop.** The app must handle SIGTERM and finish open requests. A short `preStop` sleep helps, because load balancers learn about a stopping Pod a moment later.
3. **Both versions run at the same time** for a while. So database changes must work with the old **and** the new code.
4. At least 2 replicas are useful for other reasons too, such as node failures.

## When a rollout goes wrong

Use a tag that doesn't exist:

```bash
kubectl set image deployment/web nginx=nginx:no-such-tag -n obj-deploy
kubectl annotate deployment/web kubernetes.io/change-cause="broken image" --overwrite -n obj-deploy
kubectl rollout status deployment/web -n obj-deploy --timeout=20s || echo "not finished"
kubectl get pods -n obj-deploy
```

The one new Pod can't start, but the **three old Pods still serve users**. The rollout simply stops there. After `progressDeadlineSeconds`, `rollout status` returns an error, so a CI pipeline can notice it.

**Kubernetes does not roll back by itself.** It only reports. You, your pipeline or a tool like Argo Rollouts must act.

## Rollback and history

```bash
kubectl rollout history deployment/web -n obj-deploy
```

Output looks like this (example):

```text
REVISION  CHANGE-CAUSE
1         first version, nginx 1.28
2         upgrade to nginx 1.29
3         broken image
```

```bash
kubectl rollout undo deployment/web -n obj-deploy                    # back to the one before
kubectl rollout status deployment/web -n obj-deploy --timeout=80s
kubectl get deployment web -n obj-deploy -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'

kubectl rollout undo deployment/web --to-revision=1 -n obj-deploy    # or to an exact one
kubectl rollout status deployment/web -n obj-deploy --timeout=80s
kubectl rollout history deployment/web -n obj-deploy
```

- A rollback is a **new rollout** with an old template. Revision 2 comes back with a new number (4), and number 2 leaves the list.
- `kubectl rollout history deployment/web --revision=4` shows the details of one.
- Only the **Pod template** goes back. The replica count, ConfigMaps, Secrets and your **database** do not.
- `CHANGE-CAUSE` comes from the annotation `kubernetes.io/change-cause`. The old `--record` flag that filled it is deprecated.
- If your files are in git (GitOps), roll back **in git**. After `rollout undo`, the next `apply` would bring the bad version back.

## Other everyday jobs

**Restart all Pods** without a change, for example to read a changed Secret:

```bash
kubectl rollout restart deployment/web -n obj-deploy
kubectl rollout status deployment/web -n obj-deploy --timeout=80s
```

**Make several changes, but only one rollout:**

```bash
kubectl rollout pause deployment/web -n obj-deploy
kubectl set image deployment/web nginx=nginx:1.29-alpine -n obj-deploy
kubectl set env deployment/web APP_ENV=prod -n obj-deploy
kubectl rollout resume deployment/web -n obj-deploy
kubectl rollout status deployment/web -n obj-deploy --timeout=80s
```

You can't undo while it is paused.

**Scale:**

```bash
kubectl scale deployment/web --replicas=5 -n obj-deploy
kubectl rollout status deployment/web -n obj-deploy --timeout=80s
```

For automatic scaling, use a HorizontalPodAutoscaler: `kubectl autoscale deployment web --min=2 --max=10 --cpu=70%`. It needs metrics-server and CPU requests. Then remove `replicas` from your file, or each `apply` fights with the autoscaler.

## The Recreate strategy

```yaml
strategy:
  type: Recreate
```

All old Pods stop **first**, then the new ones start. There is **downtime**. Use it when two versions must never run together, or when a disk can be used by only one Pod at a time.

Blue/green and canary are not Deployment settings. You build them with two Deployments and labels, or with extra tools: see [Advanced Kubernetes](../08-advanced/README.md).

## Common mistakes

- **Same tag, new code.** The template is unchanged, so nothing happens. Use a new tag for every build.
- **Changing a ConfigMap and expecting a restart.** Environment variables are read only at start. Run `rollout restart`.
- **Editing the ReplicaSet or the Pods.** The Deployment puts it back.
- **Trying to change the selector.** It is immutable.
- **A Deployment for a database.** Use a StatefulSet or a managed database.
- **Trusting `kubectl apply` in CI.** It returns success before anything runs. Add `kubectl rollout status --timeout=…`.

## Clean up

```bash
kubectl delete namespace obj-deploy
```

---

← [ReplicationController (legacy) and how it differs from ReplicaSet](10-replicationcontroller.md) | [Section overview](README.md) · [Quick view](notes.md) | [Jobs and CronJobs](12-jobs-and-cronjobs.md) →

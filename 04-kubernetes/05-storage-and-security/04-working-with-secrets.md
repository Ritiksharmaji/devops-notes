# Working with Secrets

> Part of **Storage and security** (GeeksforGeeks Kubernetes tutorial, section 5). Notes are in my own words.

## The job

[Secrets](03-secrets.md) explained what a Secret is. This page is the daily work: give it to a pod, change it, and pull private images with it.

| Way | Good | Bad |
|---|---|---|
| **Environment variable** | Simple; every framework reads it | Never updated while the pod runs. Leaks easily: crash reports, debug pages, child processes |
| **File in a volume** | Updated automatically; lives in memory; you control the file mode | The app must read a file |
| **Kubernetes API** | Full control | Needs RBAC rights and code. Rarely worth it |

**Prefer files** when the app allows it. The pod and the Secret must be in the **same namespace**.

## Setup

```bash
kubectl create namespace ws-demo
kubectl create secret generic db -n ws-demo \
  --from-literal=username=shop --from-literal=password=old-demo-value
```

## One pod, both ways

```yaml
# file: app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  namespace: ws-demo
spec:
  replicas: 1
  selector:
    matchLabels: {app: app}
  template:
    metadata:
      labels: {app: app}
    spec:
      terminationGracePeriodSeconds: 1
      volumes:
        - name: db
          secret:
            secretName: db         # "secretName" here, "name" in env. Easy to mix up
            defaultMode: 0440      # read-only for owner and group
      containers:
        - name: app
          image: busybox:1.37
          command: ["sleep", "3600"]
          env:
            - name: DB_USER        # 1. one key as a variable, with a name you choose
              valueFrom:
                secretKeyRef: {name: db, key: username}
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef: {name: db, key: password}
          volumeMounts:
            - name: db             # 2. each key becomes a file
              mountPath: /etc/db
              readOnly: true
          resources:
            requests: {cpu: 10m, memory: 16Mi}
            limits: {memory: 32Mi}
```

```bash
kubectl apply -f app.yaml
kubectl rollout status deployment/app -n ws-demo --timeout=120s
kubectl exec -n ws-demo deploy/app -- sh -c 'echo "env:  $DB_USER / $DB_PASSWORD"; echo "file: $(cat /etc/db/username) / $(cat /etc/db/password)"'
kubectl exec -n ws-demo deploy/app -- ls -la /etc/db
```

Both show the **decoded** value. You never decode base64 in your app.

In the `ls` output, `password` is a link to `..data/password`. The kubelet uses this trick to change all files at once when the Secret changes.

### All keys at once

```yaml
envFrom:
  - secretRef:
      name: db
    prefix: DB_        # optional: username -> DB_username
```

Handy, but you can't see in the YAML which variables exist. The key names become the variable names, so use names such as `DB_PASSWORD` as keys if you plan this.

### Only some keys, with other file names

```yaml
volumes:
  - name: db
    secret:
      secretName: db
      items:
        - key: password
          path: postgres/pass.txt    # -> <mountPath>/postgres/pass.txt
          mode: 0400
```

### Apps that read files by convention

Many official images accept a variable with `_FILE` at the end, so the password never becomes an environment variable:

```yaml
env:
  - name: POSTGRES_PASSWORD_FILE
    value: /etc/db/password
```

In your own Node code it is one line: `fs.readFileSync("/etc/db/password", "utf8").trim()`. Spring Boot can read a mounted folder with `spring.config.import=configtree:/etc/db/`.

## If the Secret does not exist

```yaml
# file: missing.yaml
apiVersion: v1
kind: Pod
metadata:
  name: missing
  namespace: ws-demo
spec:
  containers:
    - name: app
      image: busybox:1.37
      command: ["sleep", "3600"]
      env:
        - name: API_KEY
          valueFrom:
            secretKeyRef: {name: not-there, key: key}
      resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
```

```bash
kubectl apply -f missing.yaml
kubectl wait -n ws-demo pod/missing --timeout=90s \
  --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=CreateContainerConfigError
kubectl get pod missing -n ws-demo
kubectl delete pod missing -n ws-demo --now
```

| Status | Usual reason |
|---|---|
| `CreateContainerConfigError` | Secret or key for an **env** variable is missing |
| `ContainerCreating` for a long time, event `FailedMount` | Secret for a **volume** is missing |

The kubelet keeps trying, so the pod starts by itself once you create the Secret. With `optional: true` on the reference, the pod starts without it.

## Changing a Secret (rotation)

`kubectl create secret` fails if the Secret exists. The usual trick is to build the YAML locally and pipe it to `apply`:

```bash
kubectl create secret generic db -n ws-demo \
  --from-literal=username=shop --from-literal=password=new-demo-value \
  --dry-run=client -o yaml | kubectl apply -f -
```

(The first time you may see a warning about a missing `last-applied-configuration` annotation. It is harmless.)

The **file** changes by itself after a while, normally within a minute or two. Changing an annotation of the pod makes the kubelet look at once:

```bash
POD=$(kubectl get pod -n ws-demo -l app=app -o jsonpath='{.items[0].metadata.name}')
kubectl annotate pod "$POD" -n ws-demo refresh="$(date +%s)" --overwrite
kubectl exec -n ws-demo "$POD" -- sh -c '
  for i in $(seq 1 80); do grep -q new /etc/db/password && break; sleep 1; done
  echo "file: $(cat /etc/db/password)"
  echo "env:  $DB_PASSWORD"'
```

Output looks like this (example):

```text
file: new-demo-value
env:  old-demo-value
```

The **variable still has the old value**. It is fixed when the container starts. So restart the pods:

```bash
kubectl rollout restart deployment/app -n ws-demo
kubectl rollout status deployment/app -n ws-demo --timeout=120s
kubectl exec -n ws-demo deploy/app -- sh -c 'echo "env:  $DB_PASSWORD"'
```

| How you use it | New value arrives |
|---|---|
| Env variable | Only after a pod restart |
| Volume | By itself, after a short delay. The app must **read the file again** |
| Volume with `subPath` | Only after a pod restart |

### Rotating a real password without downtime

Changing the Secret does **not** change the password inside Postgres. `POSTGRES_PASSWORD` is used only when the database is created. A safe order:

1. Create a **second** user or password in the database. Both work now.
2. Update the Secret.
3. Restart the app (or let it read the file again) and check it.
4. Remove the old user or password.

## Immutable Secrets

```bash
kubectl patch secret db -n ws-demo -p '{"immutable":true}'
kubectl patch secret db -n ws-demo -p '{"stringData":{"password":"x"}}' || true
```

The second command is refused. Immutable Secrets can't be changed by accident, and the kubelet doesn't have to watch them, which helps in very big clusters. You can't undo it: delete the Secret and create it again, or better, make a new one with a version in the name (`db-v2`) and point the Deployment to it.

## Pulling private images

The kubelet needs a login for a private registry. Make a Secret of the registry type:

```bash
kubectl create secret docker-registry regcred -n ws-demo \
  --docker-server=registry.example.com \
  --docker-username=ci-bot --docker-password=demo-token
kubectl get secret regcred -n ws-demo -o jsonpath='{.type}{"\n"}'
```

Use it in the pod:

```yaml
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: app
      image: registry.example.com/shop/api:1.4.2
```

Or attach it to the ServiceAccount, so that **every** new pod with that account gets it:

```bash
kubectl patch serviceaccount default -n ws-demo -p '{"imagePullSecrets":[{"name":"regcred"}]}'
kubectl get serviceaccount default -n ws-demo -o jsonpath='{.imagePullSecrets}{"\n"}'
```

- Use a **token** with pull rights only, never your own password.
- `--docker-server` must match the start of the image name. For Docker Hub it is `https://index.docker.io/v1/`.
- On AWS, nodes normally pull from **ECR** with their IAM role, so no Secret is needed. An ECR login token is valid for only 12 hours, so a stored one soon stops working.
- `ImagePullBackOff` with `unauthorized` or `denied` in the events: wrong login, wrong server, or the Secret is in another namespace.

## Common mistakes

- Expecting env variables to change without a restart.
- `secretName` or `name` in the wrong place.
- Secret in namespace `default`, pod in `shop`.
- Mounting a Secret over `/etc` or `/app` and hiding everything there.
- A non-root app can't read a file with mode `0400`. The files belong to root. Set `fsGroup` and use `0440`.
- `kubectl exec ... env` during a screen share.

## Clean up

```bash
kubectl delete namespace ws-demo
```

---

← [Secrets](03-secrets.md) | [Section overview](README.md) · [Quick view](notes.md) | [RBAC and ServiceAccounts](05-rbac-and-service-accounts.md) →

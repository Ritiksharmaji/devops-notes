# Private Git server on Kubernetes with Gitea

> Part of **Projects and practice** (GeeksforGeeks Kubernetes tutorial, section 9). Notes are in my own words.

**Gitea** is a small, free Git server with a web page: repositories, issues, pull requests, packages, and CI ("Gitea Actions"). It is like a private mini GitHub.

It is a good project because it is **stateful**: the repositories must survive everything.

| Reasons to host it yourself | Reasons not to |
|---|---|
| Code must stay in your network | **You** do backups, updates and security |
| Many private users, no price per user | GitHub or GitLab is free for small teams |
| Learning | If it is down, nobody can push |

## The plan

```text
 git push / browser --> Service gitea:3000 (HTTP) --+
                                                    +--> Pod gitea --> PVC (repos, SQLite, config)
 git over SSH       --> Service gitea:22 -> 2222  --+
```

First by hand on any local cluster, to understand each part. Then with Helm on **AKS**, as in the tutorial.

## Part 1: by hand on a local cluster

```yaml
# file: gitea.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: gitea
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 5Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gitea
spec:
  replicas: 1
  strategy:
    type: Recreate            # stop the old Pod before starting the new one
  selector:
    matchLabels: { app: gitea }
  template:
    metadata:
      labels: { app: gitea }
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
      containers:
        - name: gitea
          image: gitea/gitea:28.5.0-rootless
          env:
            - { name: GITEA__database__DB_TYPE, value: sqlite3 }
            - { name: GITEA__server__ROOT_URL, value: "http://localhost:3000/" }
            - { name: GITEA__server__SSH_PORT, value: "2222" }
            - { name: GITEA__service__DISABLE_REGISTRATION, value: "true" }
            - { name: GITEA__security__INSTALL_LOCK, value: "true" }
            - name: GITEA__security__SECRET_KEY
              valueFrom:
                secretKeyRef: { name: gitea-key, key: secret-key }
          ports:
            - { name: http, containerPort: 3000 }
            - { name: ssh, containerPort: 2222 }
          startupProbe:
            httpGet: { path: /api/healthz, port: http }
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            httpGet: { path: /api/healthz, port: http }
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { memory: 512Mi }
          volumeMounts:
            - { name: data, mountPath: /var/lib/gitea, subPath: data }
            - { name: data, mountPath: /etc/gitea, subPath: config }
      volumes:
        - name: data
          persistentVolumeClaim: { claimName: gitea }
---
apiVersion: v1
kind: Service
metadata:
  name: gitea
spec:
  selector: { app: gitea }
  ports:
    - { name: http, port: 3000, targetPort: http }
    - { name: ssh, port: 22, targetPort: ssh }
```

What matters here:

- **Settings by environment:** `GITEA__<section>__<KEY>` fills Gitea's config file `app.ini`.
- **`Recreate`:** SQLite and a `ReadWriteOnce` disk don't like two Pods at once. A rolling update would start the second one while the first still writes.
- **`INSTALL_LOCK`:** without it, the first visitor sees the setup page and can become the admin.
- **`SECRET_KEY`:** encrypts data such as two-factor secrets. If you lose it, that data is lost, so back it up.
- **`rootless` image:** Gitea runs as user 1000 and has its own SSH server on port 2222.

```bash
kubectl create namespace git
kubectl create secret generic gitea-key -n git --from-literal=secret-key="$(openssl rand -hex 32)"
kubectl apply -n git -f gitea.yaml
kubectl rollout status -n git deployment/gitea --timeout=300s
kubectl get pod,pvc,svc -n git
```

### Create the first admin

Registration is closed, so create the user with Gitea's own command. The name `admin` is not allowed.

```bash
(umask 077; openssl rand -hex 12 > pass.txt)
kubectl exec -n git deployment/gitea -- gitea admin user create --admin \
  --username dev --email dev@example.com \
  --password "$(cat pass.txt)" --must-change-password=false
```

### Create a repository and push

In the browser: `kubectl port-forward -n git service/gitea 3000:3000`, then open `http://localhost:3000`. As a script, with Gitea's API and normal Git:

```bash
kubectl port-forward -n git service/gitea 3000:3000 >/dev/null &
PF=$!
trap 'kill $PF' EXIT
export GITEA_PASS="$(cat pass.txt)"
curl -s --retry 10 --retry-connrefused --retry-delay 1 http://localhost:3000/api/healthz >/dev/null

curl -sf -o /dev/null -w 'create repo: %{http_code}\n' -u "dev:$GITEA_PASS" \
  -H 'Content-Type: application/json' -d '{"name":"demo","private":true}' \
  http://localhost:3000/api/v1/user/repos

mkdir demo && cd demo
git init -q -b main
echo '# demo' > README.md
git add README.md
git -c user.name=dev -c user.email=dev@example.com commit -qm 'first commit'
git remote add origin http://localhost:3000/dev/demo.git
git config --add credential.helper ''          # don't use (or fill) the laptop's own password store
git config --add credential.helper '!f() { echo username=dev; echo "password=$GITEA_PASS"; }; f'
git push -q origin main
git ls-remote origin
```

The last command lists `refs/heads/main` on the server. The credential helper gives Git the password from a variable, so the password itself is not in the URL or in `.git/config`. In daily work, use an **access token** or an SSH key and not your password.

### Is it really safe on the disk?

```bash
kubectl delete pod -n git -l app=gitea
kubectl rollout status -n git deployment/gitea --timeout=300s
kubectl exec -n git deployment/gitea -- ls /var/lib/gitea/git/repositories/dev
```

`demo.git` is still there, in a new Pod.

## Part 2: AKS with Helm

**Helm** is a package manager: a **chart** is a set of templates, and your **values** file fills them. The Gitea project publishes an official chart.

First the cluster. This costs money until you delete it:

```bash
# no-run  (needs an Azure account, costs money)
az login
az group create --name git-rg --location centralindia
az aks create --resource-group git-rg --name git-aks --node-count 2 --generate-ssh-keys
az aks get-credentials --resource-group git-rg --name git-aks
kubectl get nodes
```

Then look at the versions and at the values of the version you choose:

```bash
# no-run  (needs Helm and a cluster)
helm repo add gitea-charts https://dl.gitea.com/charts/
helm repo update
helm search repo gitea-charts/gitea --versions | head
helm show values gitea-charts/gitea --version 12.7.0 > defaults.yaml
```

A small setup for chart **12.7.0**, one Pod with SQLite:

```yaml
# file: values.yaml
strategy:
  type: Recreate
postgresql-ha:
  enabled: false
postgresql:
  enabled: false
valkey-cluster:
  enabled: false
valkey:
  enabled: false
persistence:
  enabled: true
  size: 20Gi
gitea:
  admin:
    existingSecret: gitea-admin       # keys: username, password
    email: dev@example.com
  config:
    database:
      DB_TYPE: sqlite3
    session:
      PROVIDER: memory
    cache:
      ADAPTER: memory
    queue:
      TYPE: level
    service:
      DISABLE_REGISTRATION: true
```

```bash
# no-run  (needs Helm and a cluster)
kubectl create namespace git
kubectl create secret generic gitea-admin -n git \
  --from-literal=username=dev --from-literal=password="$(openssl rand -hex 16)"
helm install gitea gitea-charts/gitea -n git --version 12.7.0 -f values.yaml
kubectl get pods,pvc -n git
helm upgrade gitea gitea-charts/gitea -n git --version 12.7.0 -f values.yaml   # after a change
helm rollback gitea 1 -n git
```

**Always pin `--version`.** The names of the values change between major versions. Chart 13 moves the admin and storage settings to other places, so this file does not fit there. Read the upgrade notes in the chart's README first.

For a team, use PostgreSQL (for example, Azure Database for PostgreSQL) and not SQLite.

### Reach it from outside

- **Web:** an Ingress or an HTTPRoute with TLS, and `ROOT_URL` set to the public address. Never use plain HTTP over the internet; passwords would be readable.
- **SSH:** an HTTP router can't carry SSH. It needs its own `LoadBalancer` Service on port 22, or use HTTPS only.

Delete everything when you are done:

```bash
# no-run  (deletes the Azure resource group and all data in it)
az group delete --name git-rg
```

## Backups

The disk is **not** a backup. Someone can delete the PVC. You need three things: the repositories, the database, and the config with its `SECRET_KEY`. Options: a volume snapshot (stop Gitea for a moment first), Velero for the whole namespace, or `gitea dump`. Then **test a restore**.

## Common mistakes

- Two replicas with SQLite. The database can be damaged.
- `ROOT_URL` is wrong, so clone links and redirects point to `localhost`.
- Changing from the normal image to the `rootless` one on an old volume. The folders are different.
- Installing the chart without `--version`, and getting a surprise with the next release.

## Clean up

```bash
rm -rf demo pass.txt
kubectl delete namespace git
```

---

← [Full project](01-full-project.md) | [Section overview](README.md) · [Quick view](notes.md) | [Remote debugging a Java app](03-remote-debug-java.md) →

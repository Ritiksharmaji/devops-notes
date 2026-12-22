# Project 4: Kubernetes with GitOps and monitoring

> Part of **Practice** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

**Size:** two weeks · **Cost:** nothing, it runs on your laptop · **Needs:** [Kubernetes](../../04-kubernetes/README.md), [Monitoring](../08-monitoring/README.md), project 2

> **Not run:** the YAML below was checked for syntax only. Commands follow the official docs of kind, Argo CD and the Helm charts.

## Goal

The image from [project 2](02-project-container-ci.md) runs in a cluster. To release a version, you change one line **in Git**; you never type `kubectl apply` for the app. A dashboard shows it, and an alert comes when it breaks.

## Architecture

```text
 repo "shop" (code) -- CI --> ghcr.io/yourname/shop:<commit>
                                        |
 repo "shop-deploy" (YAML) <-- change the tag (pull request)
        ^                               |
        | pulls every few minutes       | image
 +------+--------------- kind cluster --+-----------------+
 |  Argo CD --> Deployment (2 Pods) --> Service "shop"    |
 |                                         ^ /metrics     |
 |  Prometheus --------------------------- +              |
 |     `--> Grafana, Alertmanager                         |
 +--------------------------------------------------------+
```

Two repos (or two folders) are used on purpose: a new version does not need a new build of the deployment files, and a change of the replica count does not start the build of the app.

## Steps

### 1. A cluster and Argo CD

```bash
# no-run  (needs Docker, kind, kubectl)
kind create cluster --name shop
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
kubectl -n argocd port-forward svc/argocd-server 8443:443      # then open https://localhost:8443
```

`--server-side` is needed because some definitions are too big for the normal way of applying.

### 2. The app, described in the deploy repo

```yaml
# file: shop/app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop
  labels: {app: shop}
spec:
  replicas: 2
  selector:
    matchLabels: {app: shop}
  strategy:
    rollingUpdate: {maxUnavailable: 0, maxSurge: 1}
  template:
    metadata:
      labels: {app: shop}
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        seccompProfile: {type: RuntimeDefault}
      containers:
        - name: shop
          image: ghcr.io/yourname/shop:3f2a1bc
          ports:
            - {name: http, containerPort: 8000}
          readinessProbe:
            httpGet: {path: /health, port: http}
            periodSeconds: 5
          livenessProbe:
            httpGet: {path: /health, port: http}
            periodSeconds: 10
            failureThreshold: 3
          resources:
            requests: {cpu: 50m, memory: 64Mi}
            limits: {memory: 128Mi}
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: {drop: [ALL]}
---
apiVersion: v1
kind: Service
metadata:
  name: shop
  labels: {app: shop}
spec:
  selector: {app: shop}
  ports:
    - {name: http, port: 80, targetPort: http}
```

New packages on GHCR are private: make the package public in its settings, or add an `imagePullSecret`.

Be ready to defend each part: why `maxUnavailable: 0`, why two probes, why a memory limit but no CPU limit (a CPU limit slows the app down even when the node is idle; a memory limit protects the neighbours).

### 3. Tell Argo CD to watch it

```yaml
# file: argocd/shop.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shop
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/yourname/shop-deploy.git
    targetRevision: main
    path: shop
  destination:
    server: https://kubernetes.default.svc
    namespace: shop
  syncPolicy:
    automated:
      prune: true        # removed from Git = removed from the cluster
      selfHeal: true     # changes by hand are put back
    syncOptions:
      - CreateNamespace=true
```

```bash
# no-run
kubectl apply -f argocd/shop.yaml          # the last apply by hand
kubectl -n shop get pods -w
kubectl -n shop port-forward svc/shop 8000:80
```

### 4. Release, break, repair

| Try | What you should see |
|---|---|
| Change the image tag in Git and push | After some minutes, new Pods; the old ones go only when the new are ready |
| `kubectl -n shop scale deploy shop --replicas 5` | Argo CD sets it back to 2: **self-heal** |
| Push a tag that does not exist | `ImagePullBackOff` on the new Pod; the **old Pods still serve** |
| `git revert` of that commit | Healthy again. This is your rollback |
| Delete a Pod during a load test | A few or no errors; note the number |

To let CI change the tag, add a job in the app repo that opens a pull request in the deploy repo. A person merges it for production.

### 5. Monitoring

```bash
# no-run  (needs Helm)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```

This chart brings Prometheus, Alertmanager, Grafana and ready dashboards. Tell it about the app, and add one alert. Save this file as `shop/monitoring.yaml` in the deploy repo **after** the chart is installed, because the chart brings the definitions of these kinds:

```yaml
# file: shop/monitoring.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: shop
  labels: {release: monitoring}      # = the Helm release name; the chart looks for it by default
spec:
  selector:
    matchLabels: {app: shop}
  endpoints:
    - {port: http, path: /metrics, interval: 15s}
---
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: shop
  labels: {release: monitoring}
spec:
  groups:
    - name: shop
      rules:
        - alert: ShopPodsMissing
          expr: kube_deployment_status_replicas_available{namespace="shop", deployment="shop"} < 2
          for: 5m
          labels: {severity: warning}
          annotations:
            summary: "Only {{ $value }} of 2 shop Pods are available"
            runbook: "https://github.com/yourname/shop-deploy/blob/main/RUNBOOK.md"
```

Build one Grafana panel yourself: `sum by (path) (rate(shop_requests_total[5m]))`.

### 6. Clean up

```bash
# no-run
kind delete cluster --name shop
```

## Make it better

- Make the YAML a Helm chart or Kustomize overlays for `staging` and `production`.
- Add a NetworkPolicy that allows only the needed traffic.
- Let traffic in from outside with the **Gateway API**. Don't start a new project on the community `ingress-nginx` controller: its retirement was announced in November 2025.
- Encrypt secrets for Git (Sealed Secrets, SOPS) or load them from a secret store.

## What it proves

- You understand desired state, not only commands.
- You can release and roll back without downtime, and show it.
- You know what Kubernetes does alone, and what you must add (monitoring, secrets, policies).

---

← [Project 3: a server from code](03-project-infrastructure.md) | [Section overview](README.md) · [Quick view](notes.md) | [Project 5: complete platform on AWS](05-project-complete-platform.md) →

# Prometheus and Grafana on Kubernetes with Helm

> Part of **Monitoring** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## One chart instead of ten

On Kubernetes you need Prometheus, Grafana, Alertmanager, exporters, dashboards and rules, all connected. The Helm chart **`kube-prometheus-stack`** installs all of it.

| Part | Job |
|---|---|
| **Prometheus Operator** | Watches special objects and writes the Prometheus config for you |
| **Prometheus**, **Alertmanager** | As in the topics before |
| **Grafana** | With the data source and many dashboards ready |
| **node-exporter** | A DaemonSet: one pod per node |
| **kube-state-metrics** | Wanted replicas, pod status, restarts |
| **Rules** | Ready alerts such as `KubePodCrashLooping` |

Some tutorials install Prometheus and Grafana as **separate** charts and connect them by hand in the UI. That works for learning, but you miss the operator, the dashboards and the rules. Others, the GeeksforGeeks page too, still add the old `stable` repository (`charts.helm.sh/stable`). It is archived and you don't need it.

I did **not run** the commands on this page: the images are not in my test setup. If Helm is new to you, read the [Kubernetes notes](../../04-kubernetes/08-advanced/README.md) first.

## Values

```yaml
# file: values.yaml
grafana:
  admin:
    existingSecret: grafana-admin     # keys: admin-user, admin-password
  persistence:
    enabled: true
    size: 5Gi

prometheus:
  prometheusSpec:
    retention: 15d
    resources:
      requests: { cpu: 250m, memory: 1Gi }
      limits: { memory: 2Gi }
    storageSpec:                      # without this, data is lost when the pod moves
      volumeClaimTemplate:
        spec:
          accessModes: [ReadWriteOnce]
          resources:
            requests:
              storage: 30Gi
    # Find ServiceMonitors and rules of all teams, not only of this Helm release
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false

# On EKS, GKE and AKS the provider hides these parts, so their targets would always be "down"
kubeControllerManager: { enabled: false }
kubeScheduler: { enabled: false }
kubeEtcd: { enabled: false }
```

## Install

```bash
# no-run  (needs a cluster with about 2 GB of free memory)
kubectl create namespace monitoring
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin \
  --from-literal=admin-password="$(openssl rand -hex 16)"

helm show chart oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack   # see the newest version
helm upgrade --install monitoring \
  oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
  --namespace monitoring --version "$CHART_VERSION" -f values.yaml --wait
kubectl -n monitoring get pods
```

The chart changes quickly (major version 96 in December 2026), so **pin the version** in `CHART_VERSION`. The older way with `helm repo add prometheus-community https://prometheus-community.github.io/helm-charts` still works.

## Open it

```bash
# no-run  (needs the installation above)
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090
kubectl -n monitoring get secret grafana-admin -o jsonpath='{.data.admin-password}' | base64 -d
```

`port-forward` keeps the tools private. Don't make them `LoadBalancer` services: Prometheus has no login.

## Scrape your own app: ServiceMonitor

With the operator you don't edit `prometheus.yml`. You create a **ServiceMonitor** object next to your app.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: shop
  namespace: shop
  labels: { app: shop }
spec:
  selector: { app: shop }
  ports:
    - { name: http, port: 80, targetPort: 8000 }
    - { name: metrics, port: 9000, targetPort: 9000 }
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: shop
  namespace: shop
spec:
  selector:
    matchLabels: { app: shop }      # labels of the SERVICE, not of the pod
  endpoints:
    - port: metrics                 # the NAME of the port in the Service
      interval: 30s
```

```text
ServiceMonitor --selects--> Service --> pods
      ^
      | found by the Operator --> writes scrape config --> Prometheus reloads
```

For pods without a Service, use a **PodMonitor**. Alert rules are objects too:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: shop
  namespace: shop
spec:
  groups:
    - name: shop
      rules:
        - alert: ShopRestarting
          expr: increase(kube_pod_container_status_restarts_total{namespace="shop"}[15m]) > 3
          for: 5m
          labels: { severity: page }
          annotations:
            summary: "{{ $labels.pod }} restarts again and again"
```

## My target does not appear

Check in this order:

| Check | Typical mistake |
|---|---|
| Is the ServiceMonitor **selected**? | By default only objects with the label `release: <helm release name>` are found. Add the label, or use the `...NilUsesHelmValues: false` lines above |
| Do the **labels** match the Service? | The selector points at pod labels |
| Is `port` the **name**? | Someone wrote the number 9000 |
| Does the Service have **endpoints**? `kubectl get endpointslices` | The Service selector is wrong |
| Does a **NetworkPolicy** block the `monitoring` namespace? | Default deny without an exception |
| Look at **Status → Target health** in Prometheus | It shows the exact scrape error |

## Dashboards in Git

A sidecar in the Grafana pod loads every ConfigMap that has the label `grafana_dashboard`:

```bash
# no-run  (needs the installation above)
kubectl -n monitoring create configmap shop-dashboard --from-file=shop.json
kubectl -n monitoring label configmap shop-dashboard grafana_dashboard=1
```

## Upgrade and remove

- Before a **major** chart upgrade, read the chart's `UPGRADE.md`. The CRDs often need a step of their own, because plain `helm upgrade` does not update CRDs.
- `helm uninstall` leaves the CRDs and the volumes. Deleting the CRDs also deletes **every** ServiceMonitor and PrometheusRule in the cluster.

## Do you need it?

| Situation | Choice |
|---|---|
| Learning, or full control in your own cluster | This chart |
| EKS, and nobody wants to run it | Amazon Managed Prometheus and Managed Grafana, or CloudWatch Container Insights |
| Many clusters | A small Prometheus or agent in each, `remote_write` to one central store |

`kubectl top` and the autoscaler use **metrics-server**. That is a different, much smaller thing, and you need it as well.

## Common mistakes

- No persistent storage: the history is gone after a restart.
- No memory limit planning. Memory grows with the number of series, so watch the labels.
- Keeping all default alerts without looking at them. Tune or remove, or the team learns to ignore them.

---

← [Lab: a full monitoring stack](06-lab-monitoring-stack.md) | [Section overview](README.md) · [Quick view](notes.md) | [Logs and traces](08-logs-and-traces.md) →

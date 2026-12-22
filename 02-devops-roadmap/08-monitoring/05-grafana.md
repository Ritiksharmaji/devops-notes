# Grafana

> Part of **Monitoring** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What it is

**Grafana** draws dashboards. It stores **almost no data itself**: each panel sends a query to a **data source** (Prometheus, Loki, PostgreSQL, CloudWatch and many more) and draws the answer.

| Word | Meaning |
|---|---|
| **Data source** | A connection to a system with data |
| **Dashboard** | A page of panels, stored as JSON |
| **Panel** | One graph, number or table, with its query |
| **Variable** | A drop-down on top (`$instance`), so that one dashboard works for all servers |
| **Folder** | Groups dashboards and holds permissions |
| **Provisioning** | Loading data sources and dashboards from files |

## Dashboards as code

You can click a dashboard together. But then it exists only in Grafana's own database, nobody reviews changes, and it is gone with the container. So keep it in Git and let Grafana **load it from files** at start.

```text
grafana/
  provisioning/
    datasources/prometheus.yml     where is the data?
    dashboards/files.yml           where are the dashboard files?
  dashboards/prom.json             the dashboard
```

```yaml
# file: grafana/provisioning/datasources/prometheus.yml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prom                       # fixed id, so dashboards can point to it
    type: prometheus
    access: proxy                   # the Grafana server asks, not the browser
    url: http://mon5-prom:9090
    isDefault: true
    jsonData:
      timeInterval: 5s              # same as the scrape interval
```

```yaml
# file: grafana/provisioning/dashboards/files.yml
apiVersion: 1
providers:
  - name: files
    folder: Demo
    type: file
    allowUiUpdates: false           # Git is the only source of truth
    options:
      path: /var/lib/grafana/dashboards
```

A small dashboard with two panels:

```bash
mkdir -p grafana/dashboards
cat > grafana/dashboards/prom.json <<'JSON'
{
  "uid": "demo-prom",
  "title": "Prometheus itself",
  "refresh": "10s",
  "time": { "from": "now-15m", "to": "now" },
  "panels": [
    {
      "id": 1,
      "type": "stat",
      "title": "Targets up",
      "gridPos": { "x": 0, "y": 0, "w": 6, "h": 8 },
      "datasource": { "type": "prometheus", "uid": "prom" },
      "targets": [ { "refId": "A", "expr": "sum(up)" } ]
    },
    {
      "id": 2,
      "type": "timeseries",
      "title": "HTTP requests per second",
      "gridPos": { "x": 6, "y": 0, "w": 18, "h": 8 },
      "datasource": { "type": "prometheus", "uid": "prom" },
      "fieldConfig": { "defaults": { "unit": "reqps" }, "overrides": [] },
      "targets": [
        {
          "refId": "A",
          "expr": "sum by (handler) (rate(prometheus_http_requests_total[$__rate_interval]))",
          "legendFormat": "{{handler}}"
        }
      ]
    }
  ]
}
JSON
```

You don't write this JSON by hand from zero. Build the panel in the UI, export the dashboard as JSON, and put the file in Git. The grid is **24** units wide.

## Run it

The admin password comes from a file, so it is not visible in `docker inspect`.

```bash
openssl rand -hex 12 > admin_password.txt
chmod 644 admin_password.txt        # Grafana runs as user 472 and must be able to read it
docker network create mon5-net >/dev/null
docker run -d --name mon5-prom --network mon5-net prom/prometheus:v3.8.0 >/dev/null
docker run -d --name mon5-grafana --network mon5-net -p 127.0.0.1:8365:3000 \
  -e GF_SECURITY_ADMIN_PASSWORD__FILE=/run/secrets/admin \
  -e GF_USERS_ALLOW_SIGN_UP=false \
  -e GF_ANALYTICS_REPORTING_ENABLED=false \
  -v "$PWD/admin_password.txt:/run/secrets/admin:ro" \
  -v "$PWD/grafana/provisioning:/etc/grafana/provisioning:ro" \
  -v "$PWD/grafana/dashboards:/var/lib/grafana/dashboards:ro" \
  grafana/grafana:12.3.0 >/dev/null
curl -s --retry 60 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8365/api/health
```

```text
{
  "database": "ok",
  "version": "12.3.0",
  "commit": "20051fb1fc604fc54aae76356da1c14612af41d0"
}
```

Every setting in `grafana.ini` can be an environment variable: `GF_<SECTION>_<KEY>`. With `__FILE` at the end, the value is read from a file.

Now open `http://localhost:8365` and log in as `admin`. The same check with the API:

```bash
cat > api.sh <<'SH'
curl -s --retry 10 --retry-delay 1 --retry-all-errors -u "admin:$(cat admin_password.txt)" "http://localhost:8365$1"
SH
echo "data sources:"; bash api.sh /api/datasources | grep -o '"name":"[^"]*"'
echo "dashboards:";   bash api.sh '/api/search?type=dash-db' | grep -o '"title":"[^"]*"'
echo "test:";         bash api.sh /api/datasources/uid/prom/health | grep -o '"status":"[^"]*"'
```

```text
data sources:
"name":"Prometheus"
dashboards:
"title":"Prometheus itself"
test:
"status":"OK"
```

Nobody clicked anything, and everything is there. Delete the container and start it again: the same result.

## Good dashboards

1. One dashboard answers **one question**. "Is the shop healthy?"
2. Put the **golden signals** on top: traffic, errors, latency, saturation. Details below.
3. Always set the **unit** (seconds, bytes, percent) and a clear title.
4. Draw the **SLO** as a threshold line, so that everyone sees what "bad" is.
5. At most about 10 panels. A person must read it at 3 a.m.
6. Show **deploys** as annotations. Many problems start at a deploy.
7. Use `$__rate_interval` inside `rate()`, not a fixed `[1m]`.

### Variables

A variable named `instance` with the query `label_values(up, instance)` gives a drop-down. Use it as `up{instance=~"$instance"}`. The `=~` is needed when "All" or several values are chosen.

### Ready-made dashboards

The public library at grafana.com has thousands. For node-exporter, number **1860** ("Node Exporter Full") is the famous one. Import by number, save the JSON in Git, and delete what you don't need.

## Other ways "as code"

| Way | Good for |
|---|---|
| **File provisioning** (this page) | Containers, small teams |
| **Terraform provider** `grafana/grafana` | Grafana Cloud, folders, permissions, alerts |
| **Helm sidecar** (dashboards in ConfigMaps) | Kubernetes, see [topic 7](07-kube-prometheus-stack.md) |
| **Git Sync** | Newer Grafana versions, edit in the UI and save to Git |

## Security

- The default login is `admin` / `admin`. Change it before anyone else can reach the page.
- Don't put Grafana on the internet without TLS and single sign-on or strong passwords.
- A user who may query a data source can read **everything** in it, also what is not on the dashboard. Give the database data source a read-only user.

## Common mistakes

- `url: http://localhost:9090` in the data source. Inside the Grafana container, that is Grafana itself. Use the service name.
- A dashboard exported "for sharing externally" and then provisioned. It contains a placeholder `${DS_PROMETHEUS}` instead of a real data source, and shows errors. Use a fixed `uid`.
- Editing a provisioned dashboard in the UI and expecting it to be saved.
- A `$` in a provisioning file. Grafana reads it as a variable; write `$$`.

## Clean up

```bash
docker rm -fv mon5-grafana mon5-prom >/dev/null
docker network rm mon5-net
```

---

← [Alerting](04-alerting.md) | [Section overview](README.md) · [Quick view](notes.md) | [Lab: a full monitoring stack](06-lab-monitoring-stack.md) →

# Helm basics (my addition)

> Part of **Advanced Kubernetes** (GeeksforGeeks Kubernetes tutorial, section 8). Notes are in my own words.

## The problem

One app soon has a Deployment, Service, ConfigMap, Ingress, HPA and PDB. Then you need the same for dev, staging and production, with a few different values. Copying YAML files does not end well.

**Helm** is the package manager for Kubernetes. You write the manifests once as **templates**, keep the differences in **values**, and install everything with one command.

| Word | Meaning |
|---|---|
| **Chart** | The package: a folder (or `.tgz`) with templates and default values |
| **Values** | The settings you can change |
| **Release** | One installed copy of a chart, with a name. The same chart can be installed many times |
| **Revision** | A numbered state of a release: 1, 2, 3... Used for rollback |
| **Repository / OCI registry** | Where charts are shared. Search them on Artifact Hub |

```text
chart templates + values.yaml + your values  --helm-->  plain manifests  -->  API server
```

Helm runs on your machine or in CI. It has no server part in the cluster (the old "Tiller" went away with Helm 3). It saves each revision as a Secret in the namespace of the release.

**Version:** Helm **4** is current. Charts for Helm 3 still work. Security fixes for Helm 3 were planned only until November 2026, so use 4 for new work. Each Helm version supports a range of Kubernetes versions, so check the version support page in the Helm docs.

## Using a chart from others

```bash
# no-run  (templates; podinfo is a small public demo app)
helm show values oci://ghcr.io/stefanprodan/charts/podinfo --version 6.11.2     # what can I set?
helm install demo oci://ghcr.io/stefanprodan/charts/podinfo --version 6.11.2 \
  -n demo --create-namespace --set replicaCount=2

helm repo add kedacore https://kedacore.github.io/charts       # the classic repository type
helm repo update
helm search repo keda
```

Always give `--version`. Without it you get the newest chart, and next month that is another one.

## The parts of a chart

```text
shop-web/
  Chart.yaml           name and versions of the chart          (required)
  values.yaml          default settings
  templates/           manifests with {{ placeholders }}
    _helpers.tpl       reusable pieces; files with _ make no manifest
    NOTES.txt          text shown after the install            (optional)
  charts/              charts this one depends on              (optional)
  crds/                CRDs, installed before the rest         (optional)
```

`helm create NAME` makes a full example, but it is big. A small one is easier to learn from.

## A small chart of my own

```yaml
# file: shop-web/Chart.yaml
apiVersion: v2               # chart format for Helm 3 and 4
name: shop-web
description: A small web page, to learn Helm
type: application
version: 0.1.0               # version of the CHART: raise it when templates change
appVersion: "1.29"           # version of the APP inside, only information
```

```yaml
# file: shop-web/values.yaml
replicaCount: 1

image:
  repository: nginx
  tag: 1.29-alpine

message: Hello from Helm

service:
  port: 80

resources:
  requests: {cpu: 20m, memory: 32Mi}
  limits: {memory: 64Mi}

pdb:
  enabled: false
```

```text
# file: shop-web/templates/_helpers.tpl
{{- define "shop-web.selector" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{- define "shop-web.labels" -}}
{{ include "shop-web.selector" . }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version }}
{{- end }}
```

```yaml
# file: shop-web/templates/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-page
  labels:
    {{- include "shop-web.labels" . | nindent 4 }}
data:
  index.html: {{ .Values.message | quote }}
```

```yaml
# file: shop-web/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-web
  labels:
    {{- include "shop-web.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "shop-web.selector" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "shop-web.selector" . | nindent 8 }}
      annotations:
        # changes when the page changes, so the Pods are replaced
        checksum/page: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      containers:
        - name: web
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - name: http
              containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: http
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          volumeMounts:
            - name: page
              mountPath: /usr/share/nginx/html
      volumes:
        - name: page
          configMap:
            name: {{ .Release.Name }}-page
```

```yaml
# file: shop-web/templates/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-web
  labels:
    {{- include "shop-web.labels" . | nindent 4 }}
spec:
  selector:
    {{- include "shop-web.selector" . | nindent 4 }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: http
```

```yaml
# file: shop-web/templates/pdb.yaml
{{- if .Values.pdb.enabled }}
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: {{ .Release.Name }}-web
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      {{- include "shop-web.selector" . | nindent 6 }}
{{- end }}
```

And a file with only the differences for production:

```yaml
# file: values-prod.yaml
replicaCount: 3
message: Hello from production
pdb:
  enabled: true
```

### Template language in one table

| Write | Meaning |
|---|---|
| `{{ .Values.message }}` | A value from `values.yaml` or your override |
| `{{ .Release.Name }}`, `{{ .Release.Namespace }}` | Facts about this install |
| `{{ .Chart.Version }}` | A field of `Chart.yaml` |
| `{{ .Values.x \| default "abc" \| quote }}` | A pipe: default value, then quotes |
| `{{- if .Values.pdb.enabled }} ... {{- end }}` | Only if true |
| `{{- range .Values.hosts }} ... {{- end }}` | Loop |
| `{{ include "name" . \| nindent 4 }}` | Insert a named piece, new line, 4 spaces in |
| `{{-` | Remove the white space before this point |

Most template errors are wrong **indentation**. `nindent` must match the place in the YAML.

## Install, upgrade, roll back

Look at the result first. These two need no cluster:

```bash
# no-run  (needs helm)
helm lint ./shop-web
helm template shop ./shop-web -f values-prod.yaml      # print the final manifests
```

```bash
# no-run  (needs helm and a cluster)
helm install shop ./shop-web -n adv-helm --create-namespace --wait
helm list -n adv-helm
kubectl get deploy,svc,cm -n adv-helm

helm upgrade shop ./shop-web -n adv-helm -f values-prod.yaml --wait     # revision 2
helm history shop -n adv-helm
helm get values shop -n adv-helm           # which values were given?
helm get manifest shop -n adv-helm         # what was really applied?

helm upgrade shop ./shop-web -n adv-helm -f values-prod.yaml --set image.tag=no-such-tag --wait --timeout 40s || true
helm rollback shop 2 -n adv-helm --wait    # back to the state of revision 2
```

A rollback does not delete history. It makes a **new** revision with the old content.

In CI, use one command that works the first time and every time:

```bash
# no-run  (needs helm and a cluster)
helm upgrade --install shop ./shop-web -n adv-helm --create-namespace \
  -f values-prod.yaml --set image.tag=1.29-alpine \
  --rollback-on-failure --timeout 5m
```

`--rollback-on-failure` goes back by itself if the new version does not get ready. In Helm 3 this flag was called `--atomic`.

### Which value wins?

```text
values.yaml in the chart   <   first -f file   <   last -f file   <   --set
```

Give **the same `-f` files on every upgrade**. If you pass only a new `--set`, the settings from your earlier `-f` file are not kept. `--reset-then-reuse-values` is there for the case when you want to keep them.

## Sharing a chart

```bash
# no-run  (needs helm and your own registry)
helm package ./shop-web                                  # makes shop-web-0.1.0.tgz
helm registry login registry.example.com
helm push shop-web-0.1.0.tgz oci://registry.example.com/charts
```

## Helm or Kustomize?

| | Helm | Kustomize |
|---|---|---|
| How | Templates and values | Plain YAML plus patches per environment |
| Built into kubectl | No | Yes: `kubectl apply -k` |
| History and rollback | Yes, releases | No, use Git |
| Good for | Sharing with others, installing third-party software | Your own app in a few environments |

Both work with GitOps tools like Argo CD and Flux.

## Common mistakes

- **Secrets in `values.yaml`.** They land in Git and in the release Secret. Use existing Secrets, External Secrets or Sealed Secrets.
- **`kubectl edit` on something Helm made.** The next upgrade may overwrite it or stop with a conflict. Change the chart or the values.
- **Version labels in the selector.** Selectors of a Deployment can't change, so the next upgrade fails. Keep them to name and instance, as above.
- **ConfigMap changed, Pods not restarted.** That is what the `checksum/page` annotation solves.
- **CRDs in `crds/`.** Helm installs them once, but does not upgrade or delete them. Read the chart's upgrade notes.
- Templating everything. A chart with 300 values is harder than plain YAML.

## Clean up

```bash
# no-run  (needs helm and a cluster)
helm uninstall shop -n adv-helm
kubectl delete namespace adv-helm
```

---

← [Graceful shutdown and PodDisruptionBudgets (my addition)](09-graceful-shutdown-and-pdb.md) | [Section overview](README.md) · [Quick view](notes.md)

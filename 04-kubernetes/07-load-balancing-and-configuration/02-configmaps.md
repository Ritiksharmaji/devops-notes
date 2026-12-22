# ConfigMaps

> Part of **Load balancing and configuration** (GeeksforGeeks Kubernetes tutorial, section 7). Notes are in my own words.

## The problem

The same image should run in development, test and production. But the log level, the API address and the feature flags are different. If you put them into the image, you need three images, and you never test the one that goes live.

A **ConfigMap** keeps the settings **outside** the image, as an object in the cluster. It is a simple list of keys and text values.

```text
image shop/api:1.4.2  (the same everywhere)
   + ConfigMap in "dev"   LOG_LEVEL=debug
   + ConfigMap in "prod"  LOG_LEVEL=warn
```

## What it looks like

A ConfigMap has no `spec`. It has `data` (text) and `binaryData` (base64, for binary files).

```bash
kubectl create namespace cm-demo
```

```yaml
# file: settings.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: settings
  namespace: cm-demo
data:
  # simple values
  LOG_LEVEL: info
  MAX_ITEMS: "50"          # always text: quote numbers and true/false
  FEATURE_CART: "true"
  # a whole file as one value
  app.properties: |
    theme=dark
    page.size=20
```

```bash
kubectl apply -f settings.yaml
kubectl get configmap settings -n cm-demo
kubectl describe configmap settings -n cm-demo
kubectl get configmap settings -n cm-demo -o jsonpath='{.data.LOG_LEVEL}{"\n"}'
kubectl get configmap settings -n cm-demo -o jsonpath='{.data.app\.properties}'
```

(A dot in a key needs a backslash in `jsonpath`.)

| Rule | Detail |
|---|---|
| Keys | Letters, digits, `-`, `_` and `.` |
| Values | Only text |
| Size | At most **1 MiB** in total |
| Namespace | Pod and ConfigMap must be in the **same** one |
| Encryption | None. Not for passwords |

## Four ways to use it

| Way | Good for | Changes arrive |
|---|---|---|
| **Environment variables** | Simple settings | After a pod restart |
| **Command arguments** | Programs with flags | After a pod restart |
| **Files in a volume** | Config files such as `nginx.conf` | By themselves, after a delay |
| **Kubernetes API** | Controllers and special apps | At once, if the app watches |

This pod uses the first three:

```yaml
# file: pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
  namespace: cm-demo
spec:
  terminationGracePeriodSeconds: 1
  volumes:
    - name: config
      configMap:
        name: settings
        items:
          - key: app.properties        # only this key
            path: app.properties
  containers:
    - name: app
      image: busybox:1.37
      env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef: {name: settings, key: LOG_LEVEL}
      command: ["sh", "-c"]
      args: ["echo started with level $(LOG_LEVEL); exec sleep 3600"]   # Kubernetes fills in $(...)
      volumeMounts:
        - {name: config, mountPath: /etc/app, readOnly: true}
      resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
```

```bash
kubectl apply -f pod.yaml
kubectl wait --for=condition=Ready pod/app -n cm-demo --timeout=120s
kubectl logs -n cm-demo app
kubectl exec -n cm-demo app -- cat /etc/app/app.properties
```

Details are in [environment variables](04-configmap-as-environment-variables.md) and [files](05-configmap-as-files.md).

## If it is missing

The pod does **not start** if the ConfigMap, or a key you named, doesn't exist. You see `CreateContainerConfigError` (for env) or a `FailedMount` event (for a volume). Once you create it, the pod starts by itself. Use `optional: true` if the app can live without it.

## Immutable ConfigMaps

```yaml
# file: frozen.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: settings-v1
  namespace: cm-demo
immutable: true
data:
  LOG_LEVEL: info
```

```bash
kubectl apply -f frozen.yaml
kubectl patch configmap settings-v1 -n cm-demo -p '{"data":{"LOG_LEVEL":"debug"}}' || true
```

The change is refused. This protects against accidents, and in very large clusters it saves work, because the kubelets stop watching it. It can't be undone; you can only delete the ConfigMap.

It fits a good pattern: **a new name for each version** (`settings-v2`). You change the name in the Deployment, a normal rolling update follows, and `kubectl rollout undo` also brings back the old settings. **Kustomize** does this for you with a hash in the name (see [Resource model and YAML](06-resource-model-and-yaml.md)).

## ConfigMap or Secret?

| | ConfigMap | Secret |
|---|---|---|
| Log level, URLs, feature flags, `nginx.conf` | Yes | |
| Passwords, tokens, private keys, URLs **with a password in them** | | Yes |

See [Secrets](../05-storage-and-security/README.md).

Big data (more than 1 MiB), such as a machine learning model, belongs in a volume or in object storage.

## Common mistakes

- A number or `true` without quotes. The API refuses it: `cannot unmarshal number into Go struct field … of type string`.
- A password in a ConfigMap, for example inside `DATABASE_URL`.
- Changing the ConfigMap and expecting the env variables to follow.
- One giant ConfigMap for all apps. Then every change concerns everybody.
- ConfigMap in another namespace than the pod.

## Clean up

```bash
kubectl delete namespace cm-demo
```

---

← [LoadBalancer Service](01-loadbalancer-service.md) | [Section overview](README.md) · [Quick view](notes.md) | [Creating ConfigMaps](03-creating-configmaps.md) →

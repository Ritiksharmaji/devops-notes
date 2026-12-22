# ConfigMap as environment variables

> Part of **Load balancing and configuration** (GeeksforGeeks Kubernetes tutorial, section 7). Notes are in my own words.

## When to use it

Environment variables are the simplest way to give settings to an app: `process.env.LOG_LEVEL` in Node, `System.getenv("LOG_LEVEL")` in Java. Use them for **short, simple values**. For whole config files, [mount files](05-configmap-as-files.md).

| | `env` + `configMapKeyRef` | `envFrom` + `configMapRef` |
|---|---|---|
| Takes | One key | **All** keys |
| Variable name | You choose it | The key itself (with an optional prefix) |
| Easy to see in the YAML | Yes | No |
| New key in the ConfigMap | Must be added in the pod | Comes with the next restart |

## Example

```bash
kubectl create namespace cme-demo
```

```yaml
# file: config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api
  namespace: cme-demo
data:
  LOG_LEVEL: info
  PAGE_SIZE: "20"
  cache.ttl: "300"
```

```yaml
# file: deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: cme-demo
spec:
  replicas: 1
  selector:
    matchLabels: {app: api}
  template:
    metadata:
      labels: {app: api}
    spec:
      terminationGracePeriodSeconds: 1
      containers:
        - name: api
          image: busybox:1.37
          command: ["sleep", "3600"]
          envFrom:                       # all keys
            - configMapRef:
                name: api
          env:                           # single values
            - name: CACHE_SECONDS        # own name for the key cache.ttl
              valueFrom:
                configMapKeyRef: {name: api, key: cache.ttl}
            - name: THEME
              valueFrom:
                configMapKeyRef: {name: api, key: theme, optional: true}
            - name: PAGE_SIZE            # env wins over envFrom
              value: "50"
            - name: POD_NAME             # information about the pod itself
              valueFrom:
                fieldRef: {fieldPath: metadata.name}
            - name: BANNER               # built from other variables
              value: "$(POD_NAME) at level $(LOG_LEVEL)"
          resources:
            requests: {cpu: 10m, memory: 16Mi}
            limits: {memory: 32Mi}
```

```bash
kubectl apply -f config.yaml -f deploy.yaml
kubectl rollout status deployment/api -n cme-demo --timeout=120s
kubectl exec -n cme-demo deploy/api -- env | grep -E 'LOG_LEVEL|PAGE_SIZE|CACHE|cache|THEME|POD_NAME|BANNER' | sort
```

Output looks like this (example):

```text
BANNER=api-6c9f… at level info
CACHE_SECONDS=300
LOG_LEVEL=info
PAGE_SIZE=50
POD_NAME=api-6c9f…
cache.ttl=300
```

What to notice:

- `PAGE_SIZE` is 50. If a name comes twice, **`env` wins over `envFrom`**. Among several `envFrom` sources, the last one wins.
- `THEME` is missing, because the key doesn't exist and is `optional`. Without `optional`, the pod would not start.
- `$(NAME)` is filled in by **Kubernetes**, also in `command` and `args`. It is not the shell's `$NAME`. If the name is unknown, the text stays as it is.

### Key names

`cache.ttl` is a legal key, and it also arrives as a variable. But a shell can't read `$cache.ttl`, so name keys that become variables `UPPER_CASE_WITH_UNDERSCORES`.

**What changed:** older clusters skipped keys that start with a digit, such as `1st_item`, and only wrote an event about it. Since v1.34 almost every printable character is allowed in a variable name.

A prefix helps when two ConfigMaps have the same keys:

```yaml
envFrom:
  - configMapRef: {name: mail}
    prefix: MAIL_          # HOST -> MAIL_HOST
  - configMapRef: {name: db}
    prefix: DB_
  - secretRef: {name: db-login}   # Secrets work in the same way
```

## Changing the ConfigMap does not change the pod

Environment variables are set once, when the container starts.

```bash
kubectl patch configmap api -n cme-demo -p '{"data":{"LOG_LEVEL":"debug"}}'
kubectl exec -n cme-demo deploy/api -- sh -c 'echo "still: $LOG_LEVEL"'
kubectl rollout restart deployment/api -n cme-demo
kubectl rollout status deployment/api -n cme-demo --timeout=120s
kubectl exec -n cme-demo deploy/api -- sh -c 'echo "now: $LOG_LEVEL"'
```

Output looks like this (example, only the two important lines):

```text
still: info
now: debug
```

There is a hidden danger here. If you change the ConfigMap and do nothing, the old pods keep the old value. Days later one pod is replaced, and it starts with the **new** value. Now the same app runs with two different settings.

Ways to avoid it:

| Way | How |
|---|---|
| By hand | `kubectl rollout restart` after every change |
| **New name for each version** | Kustomize generator: the hash changes, so the Deployment changes, so it rolls out |
| Checksum in the pod template | Common in Helm charts: `checksum/config: …` as an annotation |
| A small controller | An add-on such as Reloader watches and restarts |

## How to look at it

```bash
kubectl set env deployment/api -n cme-demo --list
kubectl set env deployment/api -n cme-demo --list --resolve
```

The first command shows where the values come from, the second also shows the values.

`kubectl set env deployment/api LOG_LEVEL=warn` can also change a variable, and starts a rollout. It is good for a quick test, but the next `kubectl apply` from Git brings your YAML back.

## Common mistakes

- Waiting for a changed value without a restart.
- `value: 20`. Env values must be **text**: `value: "20"`.
- In the app, `"false"` is a text that is not empty, so `if (process.env.FEATURE_CART)` is **true** in JavaScript. Compare with `=== "true"`.
- `$LOG_LEVEL` in `command: ["myapp", "$LOG_LEVEL"]`. There is no shell, so nothing is replaced. Write `$(LOG_LEVEL)`.
- A `$(NAME)` that is defined **later** in the `env` list. It must come before.
- A key called `PATH` or `HOME` together with `envFrom`. It overwrites the variable of the image.

## Clean up

```bash
kubectl delete namespace cme-demo
```

---

← [Creating ConfigMaps](03-creating-configmaps.md) | [Section overview](README.md) · [Quick view](notes.md) | [ConfigMap as files](05-configmap-as-files.md) →

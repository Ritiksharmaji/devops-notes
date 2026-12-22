# ConfigMap as files

> Part of **Load balancing and configuration** (GeeksforGeeks Kubernetes tutorial, section 7). Notes are in my own words.

## When to use it

Many programs don't read environment variables; they want a **config file**: `nginx.conf`, `application.yaml`, `redis.conf`, `prometheus.yml`. Mount the ConfigMap as a **volume**. Then:

- each **key** becomes a file name, and each **value** becomes the content of the file,
- the files are **updated by themselves** when the ConfigMap changes (with one exception, below).

## Example: nginx with its own config

```bash
kubectl create namespace cmf-demo
```

```yaml
# file: site.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-conf
  namespace: cmf-demo
data:
  default.conf: |
    server {
      listen 8080;
      location / {
        root /usr/share/nginx/html;
      }
      location /healthz {
        access_log off;
        return 200 "ok\n";
      }
    }
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: page
  namespace: cmf-demo
data:
  index.html: |
    version one
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: site
  namespace: cmf-demo
spec:
  replicas: 1
  selector:
    matchLabels: {app: site}
  template:
    metadata:
      labels: {app: site}
    spec:
      volumes:
        - name: conf
          configMap:
            name: nginx-conf
        - name: page
          configMap:
            name: page
      containers:
        - name: nginx
          image: nginx:1.29-alpine
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet: {path: /healthz, port: 8080}
          volumeMounts:
            - name: conf                        # the whole folder is replaced
              mountPath: /etc/nginx/conf.d
              readOnly: true
            - name: page                        # updated automatically
              mountPath: /usr/share/nginx/html
              readOnly: true
            - name: page                        # one single file: NOT updated
              mountPath: /srv/frozen.html
              subPath: index.html
              readOnly: true
          resources:
            requests: {cpu: 20m, memory: 32Mi}
            limits: {memory: 64Mi}
```

```bash
kubectl apply -f site.yaml
kubectl rollout status deployment/site -n cmf-demo --timeout=120s
kubectl exec -n cmf-demo deploy/site -- curl -s http://localhost:8080/
kubectl exec -n cmf-demo deploy/site -- ls -la /usr/share/nginx/html
```

Output of the last command looks like this (example, shortened):

```text
..2026_01_15_10_20_30.123456789
..data -> ..2026_01_15_10_20_30.123456789
index.html -> ..data/index.html
```

`index.html` is a link through `..data`. For an update, the kubelet writes a new folder and then switches the `..data` link once. So the app never sees half of the new files.

Notice that `50x.html`, which is in the nginx image, is gone. **A mounted volume hides everything that was in this folder.**

## Updating

```bash
kubectl patch configmap page -n cmf-demo -p '{"data":{"index.html":"version two\n"}}'
POD=$(kubectl get pod -n cmf-demo -l app=site -o jsonpath='{.items[0].metadata.name}')
kubectl annotate pod "$POD" -n cmf-demo refresh="$(date +%s)" --overwrite
kubectl exec -n cmf-demo "$POD" -- sh -c '
  for i in $(seq 1 80); do grep -q two /usr/share/nginx/html/index.html && break; sleep 1; done
  echo "folder mount:  $(cat /usr/share/nginx/html/index.html)"
  echo "subPath mount: $(cat /srv/frozen.html)"'
```

Output looks like this (example):

```text
folder mount:  version two
subPath mount: version one
```

Normally the new content arrives after up to a minute or two. The annotation is only a small trick to make the kubelet look at once.

### Two things people forget

1. **The app must read the file again.** nginx sends the HTML file from disk for each request, so the page changes. But it reads its *config* only at the start or on a reload:

```bash
kubectl exec -n cmf-demo deploy/site -- nginx -t
kubectl exec -n cmf-demo deploy/site -- nginx -s reload
```

2. **`subPath` is never updated.** The container keeps the file that it got at the start.

For most teams the clearest way is still a normal rollout: `kubectl rollout restart deployment/site`, or a new ConfigMap name for each version. Then a bad config stops the rollout at the readiness probe, instead of breaking all pods at the same time.

## The subPath question

You want to add **one** file to a folder that already has files, for example `/etc/nginx/nginx.conf`.

| Way | Other files stay? | Automatic update? |
|---|---|---|
| Mount on the folder | **No**, they are hidden | Yes |
| `subPath` with one file | Yes | **No** |
| Mount on a new folder, and tell the app where the file is | Yes | Yes |

The third way is the best if the program has an option for it, such as `--config=/etc/myapp/config.yaml`, or an include folder like nginx's `conf.d`.

If you forget `subPath` and write `mountPath: /etc/nginx/nginx.conf`, Kubernetes tries to mount a **folder** at this path, and the container does not start.

## Choosing keys, names and modes

```yaml
volumes:
  - name: conf
    configMap:
      name: nginx-conf
      defaultMode: 0444           # default is 0644
      optional: true              # start with an empty folder if it is missing
      items:                      # only these keys
        - key: default.conf
          path: sites/shop.conf   # -> <mountPath>/sites/shop.conf
          mode: 0440
```

- With `items`, a key that is not in the list does **not** appear.
- A script needs a mode with `x`, for example `0555`.
- The files are read-only for the app. If the program wants to change its own config, copy it to an `emptyDir` in an init container first.

To put several ConfigMaps and Secrets into **one** folder, use a `projected` volume (see [Volumes](../05-storage-and-security/README.md)).

## Env or file?

| | Env variables | Files |
|---|---|---|
| Good for | A few short values | Complete config files |
| Update without restart | Never | Yes, but not with `subPath` |
| Structure (lists, sections) | Poor | Any format |
| App needs | Nothing special | To know the path |

Often you use both: a file for the structure, and variables for the few values that differ between environments.

## Common mistakes

- Mounting on a folder of the image and losing its files.
- `subPath` and then waiting for an update.
- The file changed, but the program was not reloaded.
- `volumes[].configMap.name` with a wrong name: the pod stays in `ContainerCreating`. `kubectl describe pod` shows `FailedMount`.
- Wrong indentation in the block after `|`. Check it with `kubectl get cm nginx-conf -o yaml`.

## Clean up

```bash
kubectl delete namespace cmf-demo
```

---

← [ConfigMap as environment variables](04-configmap-as-environment-variables.md) | [Section overview](README.md) · [Quick view](notes.md) | [Resource model and YAML](06-resource-model-and-yaml.md) →

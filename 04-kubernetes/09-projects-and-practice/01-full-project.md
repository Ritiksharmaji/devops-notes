# Full project: deploy a web app on Kubernetes

> Part of **Projects and practice** (GeeksforGeeks Kubernetes tutorial, section 9). Notes are in my own words.

One project that uses most of what you learned: a small **notes app** with a web page, an API and Redis.

```text
 browser
    |  port-forward (or Ingress / Gateway)
    v
 Service web --> 2 Pods nginx --/api/--> Service api --> 2 Pods Node.js --> Service redis --> redis-0
                 page + proxy                            Secret, ConfigMap                     PVC (disk)
```

| Need | Object |
|---|---|
| Web page and proxy | Deployment + Service `web` |
| API, 2 copies, no downtime | Deployment + Service `api`, probes |
| Data that survives a restart | StatefulSet `redis` + PVC |
| Password | Secret |
| Settings | ConfigMap |

**A shortcut to know about:** the code is mounted from ConfigMaps into standard images, so you can run the project without building an image or having a registry. In real work you build your own image. See [the end](#build-real-images).

## Step 1: namespace, password, settings

```yaml
# file: 00-namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: notes
  labels:
    pod-security.kubernetes.io/enforce: baseline
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-settings
  namespace: notes
data:
  TITLE: "Team notes"
  REDIS_HOST: redis
```

The label switches on **Pod Security Admission**: Pods with dangerous settings, such as `privileged`, are refused in this namespace.

The password is made by a command. It is in no file, so it can't get into Git:

```bash
kubectl apply -f 00-namespace.yaml
kubectl create secret generic redis-auth -n notes \
  --from-literal=password="$(openssl rand -hex 16)"
kubectl get secret redis-auth -n notes
```

## Step 2: Redis with a disk

```yaml
# file: 10-redis.yaml
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: notes
spec:
  clusterIP: None          # headless: the name points straight to the Pod
  selector: { app: redis }
  ports:
    - port: 6379
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
  namespace: notes
spec:
  serviceName: redis
  replicas: 1
  selector:
    matchLabels: { app: redis }
  template:
    metadata:
      labels: { app: redis }
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 999      # the redis user of this image
        runAsGroup: 1000
        fsGroup: 1000       # lets that user write to the disk
      containers:
        - name: redis
          image: redis:8-alpine
          args: ["redis-server", "--appendonly", "yes", "--requirepass", "$(REDISCLI_AUTH)"]
          env:
            - name: REDISCLI_AUTH      # redis-cli reads this name by itself
              valueFrom:
                secretKeyRef: { name: redis-auth, key: password }
          ports:
            - containerPort: 6379
          readinessProbe:
            exec:
              command: ["sh", "-c", "redis-cli ping | grep -q PONG"]
            periodSeconds: 5
            timeoutSeconds: 3
          resources:
            requests: { cpu: 50m, memory: 64Mi }
            limits: { memory: 256Mi }
          volumeMounts:
            - { name: data, mountPath: /data }
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: 1Gi
```

- **StatefulSet**, not Deployment: the Pod always has the name `redis-0` and always gets the **same** disk back.
- `$(REDISCLI_AUTH)` in `args` is replaced by **Kubernetes**, not by a shell.
- `--appendonly yes` makes Redis write every change to the disk.

```bash
kubectl apply -f 10-redis.yaml
kubectl rollout status -n notes statefulset/redis --timeout=180s
kubectl get pod,pvc -n notes
```

## Step 3: the API

It needs no npm packages, only a few lines that speak to Redis.

```js
// file: server.js
const http = require("node:http");
const net = require("node:net");
const { REDIS_HOST, REDIS_PASSWORD, TITLE, APP_VERSION } = process.env;

// Send commands over one short connection and return the raw reply text.
function redis(...commands) {
  const wire = [["AUTH", REDIS_PASSWORD], ...commands, ["QUIT"]]
    .map((c) => `*${c.length}\r\n` + c.map((a) => `$${Buffer.byteLength(a)}\r\n${a}\r\n`).join(""))
    .join("");
  return new Promise((resolve, reject) => {
    let out = "";
    const s = net.connect(6379, REDIS_HOST, () => s.write(wire));
    s.setEncoding("utf8");
    s.setTimeout(2000, () => s.destroy(new Error("redis timeout")));
    s.on("data", (d) => { out += d; });
    s.on("error", reject);
    s.on("close", () => (/^-/m.test(out) ? reject(new Error(out.trim())) : resolve(out)));
  });
}

async function handle(req) {
  if (req.url === "/healthz") return "alive";               // liveness: no dependencies here
  if (req.url === "/readyz") { await redis(["PING"]); return "ready"; }
  if (req.url !== "/api/notes") return null;
  if (req.method === "POST") {
    let body = "";
    for await (const chunk of req) body += chunk;
    const note = JSON.stringify({ text: String(JSON.parse(body).text), at: new Date().toISOString() });
    await redis(["RPUSH", "notes", note]);
  }
  const reply = await redis(["LRANGE", "notes", "0", "-1"]);
  const notes = reply.split("\r\n").filter((l) => l.startsWith("{")).map((l) => JSON.parse(l));
  return { title: TITLE, version: APP_VERSION, pod: process.env.HOSTNAME, notes };
}

const server = http.createServer(async (req, res) => {
  try {
    const out = await handle(req);
    res.writeHead(out === null ? 404 : 200, { "content-type": "application/json" });
    res.end(JSON.stringify(out) + "\n");
  } catch (e) {
    console.error(req.url, e.message);
    res.writeHead(503).end("not available\n");
  }
});
server.listen(3000, () => console.log(`api ${APP_VERSION} on 3000`));
process.on("SIGTERM", () => server.close(() => process.exit(0)));
```

```bash
kubectl create configmap api-code -n notes --from-file=server.js \
  --dry-run=client -o yaml | kubectl apply -f -
```

```yaml
# file: 20-api.yaml
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: notes
spec:
  selector: { app: api }
  ports:
    - port: 80
      targetPort: http
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: notes
spec:
  replicas: 2
  selector:
    matchLabels: { app: api }
  strategy:
    rollingUpdate:
      maxUnavailable: 0    # never fewer than 2 ready Pods
      maxSurge: 1
  template:
    metadata:
      labels: { app: api }
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: api
          image: node:22-alpine
          command: ["node", "/app/server.js"]
          envFrom:
            - configMapRef: { name: api-settings }
          env:
            - name: APP_VERSION
              value: "1.0"
            - name: REDIS_PASSWORD
              valueFrom:
                secretKeyRef: { name: redis-auth, key: password }
          ports:
            - { name: http, containerPort: 3000 }
          readinessProbe:
            httpGet: { path: /readyz, port: http }
            periodSeconds: 5
            timeoutSeconds: 3
          livenessProbe:
            httpGet: { path: /healthz, port: http }
            initialDelaySeconds: 5
            periodSeconds: 10
          lifecycle:
            preStop:
              sleep: { seconds: 5 }
          resources:
            requests: { cpu: 50m, memory: 64Mi }
            limits: { memory: 192Mi }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: [ALL] }
          volumeMounts:
            - { name: code, mountPath: /app, readOnly: true }
      volumes:
        - name: code
          configMap: { name: api-code }
```

Why these settings:

| Setting | Reason |
|---|---|
| `/readyz` checks Redis | No traffic to a Pod that can't answer |
| `/healthz` does **not** check Redis | If Redis is down, restarting the API does not help. It only makes things worse |
| `preStop` sleep 5 | The Pod leaves the Service first, then stops. No lost requests during a rollout |
| `maxUnavailable: 0` | The new Pod must be Ready before an old one goes |
| Memory limit, no CPU limit | Memory can kill the node's other Pods. A CPU limit mostly slows your own app |

```bash
kubectl apply -f 20-api.yaml
kubectl rollout status -n notes deployment/api --timeout=180s
```

## Step 4: the web page

```html
<!-- file: index.html -->
<!doctype html>
<meta charset="utf-8">
<title>Notes</title>
<h1 id="title">Notes</h1>
<form id="form"><input id="text" required maxlength="200"> <button>Add</button></form>
<ul id="list"></ul>
<small id="info"></small>
<script>
  const el = (id) => document.getElementById(id);
  async function show(options) {
    const data = await (await fetch("/api/notes", options)).json();
    el("title").textContent = data.title;
    el("info").textContent = `API ${data.version}, answered by ${data.pod}`;
    el("list").replaceChildren(...data.notes.map((n) => {
      const li = document.createElement("li");
      li.textContent = n.text;                 // textContent, not innerHTML: no script injection
      return li;
    }));
  }
  el("form").addEventListener("submit", (e) => {
    e.preventDefault();
    show({ method: "POST", body: JSON.stringify({ text: el("text").value }) });
    e.target.reset();
  });
  show();
</script>
```

```nginx
# file: default.conf
server {
  listen 80;
  root /usr/share/nginx/html;
  location /api/ {
    proxy_pass http://api;
    proxy_set_header Host $host;
  }
}
```

`http://api` is the **Service name**. The browser never talks to the API directly, so there is no CORS problem.

```yaml
# file: 30-web.yaml
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: notes
spec:
  selector: { app: web }
  ports:
    - port: 80
      targetPort: http
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: notes
spec:
  replicas: 2
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
        - name: nginx
          image: nginx:1.29-alpine
          ports:
            - { name: http, containerPort: 80 }
          readinessProbe:
            httpGet: { path: /, port: http }
            periodSeconds: 5
          resources:
            requests: { cpu: 20m, memory: 32Mi }
            limits: { memory: 64Mi }
          volumeMounts:
            - { name: page, mountPath: /usr/share/nginx/html, readOnly: true }
            - { name: conf, mountPath: /etc/nginx/conf.d, readOnly: true }
      volumes:
        - name: page
          configMap: { name: web-page }
        - name: conf
          configMap: { name: web-conf }
```

```bash
kubectl create configmap web-page -n notes --from-file=index.html
kubectl create configmap web-conf -n notes --from-file=default.conf
kubectl apply -f 30-web.yaml
kubectl rollout status -n notes deployment/web --timeout=180s
kubectl get all,pvc -n notes
```

## Step 5: use it

For the browser, keep this open and go to `http://localhost:8090`:

```bash
# no-run  (stays open until Ctrl+C)
kubectl port-forward -n notes service/web 8090:80
```

The same as a script:

```bash
kubectl port-forward -n notes service/web 8090:80 >/dev/null &
PF=$!
trap 'kill $PF' EXIT
curl -s --retry 10 --retry-connrefused --retry-delay 1 http://localhost:8090 | grep '<title>'
curl -s -d '{"text":"learn probes"}' http://localhost:8090/api/notes
curl -s http://localhost:8090/api/notes
```

The answer looks like this (example):

```text
{"title":"Team notes","version":"1.0","pod":"api-7d9c…","notes":[{"text":"learn probes","at":"2026-12-22T11:33:46.991Z"}]}
```

## Step 6: prove that the data survives

```bash
kubectl delete pod redis-0 -n notes
kubectl rollout status -n notes statefulset/redis --timeout=120s
kubectl wait -n notes --for=condition=Available deployment/api --timeout=60s
kubectl exec -n notes redis-0 -- redis-cli LRANGE notes 0 -1
```

The note is still there: a new Pod, the same disk. While Redis was away, the API Pods were not Ready, but they were **not restarted**. That is the difference between the two probes.

## Step 7: a good update

Change the version in the file and apply it:

```bash
sed 's/value: "1.0"/value: "1.1"/' 20-api.yaml > new.yaml && mv new.yaml 20-api.yaml
kubectl diff -f 20-api.yaml || true
kubectl apply -f 20-api.yaml
kubectl annotate deployment/api -n notes kubernetes.io/change-cause="version 1.1" --overwrite
kubectl rollout status -n notes deployment/api --timeout=180s
kubectl rollout history -n notes deployment/api
```

**ConfigMap changes are different.** Values used as environment variables are read only when a container starts. After a change, restart the Pods:

```bash
kubectl patch configmap api-settings -n notes --type=merge -p '{"data":{"TITLE":"Our notes"}}'
kubectl rollout restart -n notes deployment/api
kubectl rollout status -n notes deployment/api --timeout=180s
```

(The `patch` keeps this example short. In real work, change `00-namespace.yaml` and apply it.)

## Step 8: a bad update, and the rollback

An image tag that does not exist:

```bash
kubectl set image -n notes deployment/api api=node:22-alpine-typo
kubectl rollout status -n notes deployment/api --timeout=30s || true
kubectl get pods -n notes -l app=api
```

Output looks like this (example):

```text
NAME                   READY   STATUS             RESTARTS   AGE
api-5f7c9d6b8-2xkqp    1/1     Running            0          2m
api-5f7c9d6b8-m9zrt    1/1     Running            0          2m
api-84b6f5c7d9-tq5wn   0/1     ImagePullBackOff   0          30s
```

The new Pod never became Ready, so the two old ones stayed. **Users see nothing.** Go back:

```bash
kubectl rollout undo -n notes deployment/api
kubectl rollout status -n notes deployment/api --timeout=120s
kubectl get deployment api -n notes -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

`undo` repairs the cluster, not your files. If the bad image is in Git, revert it there too, or the next `apply` brings it back. A rollback also does **not** undo database changes.

## Step 9: open it to the world

`port-forward` is only for you. For real users you need HTTP routing. With **Ingress** (needs an ingress controller in the cluster):

```yaml
# file: ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: notes
spec:
  ingressClassName: traefik      # the class of your controller: kubectl get ingressclass
  rules:
    - host: notes.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port: { number: 80 }
```

Or with the newer **Gateway API** (needs its CRDs and a Gateway, here called `public`, that allows routes from this namespace):

```yaml
# file: route.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web
  namespace: notes
spec:
  parentRefs:
    - name: public
      namespace: gateway
  hostnames: ["notes.example.com"]
  rules:
    - backendRefs:
        - name: web
          port: 80
```

```bash
# no-run  (needs a controller; choose one)
kubectl apply -f ingress.yaml
kubectl apply -f route.yaml
```

The Kubernetes project recommends Gateway API for new work; Ingress stays but gets no new features. Many old guides install **ingress-nginx**. It was retired in March 2026 and gets no security fixes, so choose another controller.

## Build real images

Mounting code from a ConfigMap is for learning: the limit is 1 MiB, and there is no version history. For a real project:

```dockerfile
# file: Dockerfile
FROM node:22-alpine
WORKDIR /app
COPY server.js .
USER node
CMD ["node", "server.js"]
```

```bash
# no-run  (needs Docker and a registry)
docker build -t registry.example.com/notes-api:1.1 .
docker push registry.example.com/notes-api:1.1
kind load docker-image registry.example.com/notes-api:1.1    # local cluster: no push needed
```

Then set this image in `20-api.yaml`, and remove `command`, the `code` volume and its mount.

## What is missing for production

- TLS, for example with cert-manager.
- A NetworkPolicy, so that only `api` can reach `redis`.
- Backups of the Redis volume, or a managed database.
- A PodDisruptionBudget and Pods spread over nodes.
- CI/CD that applies the files, monitoring and alerts.

## Common mistakes

- Liveness probe on the database. One database problem then restarts all API Pods.
- Password in the YAML file in Git. Base64 is not encryption.
- A Deployment with 1 replica and `Recreate`, then surprise about downtime.
- Rolling back and forgetting the file in Git.

## Clean up

```bash
kubectl delete namespace notes
```

This also deletes the PVC, and with it the data.

---

[Section overview](README.md) · [Quick view](notes.md) | [Private Git server with Gitea](02-gitea-private-git-server.md) →

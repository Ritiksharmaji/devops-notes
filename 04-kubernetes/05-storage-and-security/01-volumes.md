# Volumes

> Part of **Storage and security** (GeeksforGeeks Kubernetes tutorial, section 5). Notes are in my own words.

## The problem

A container's own file system lives as long as **that container**. When it crashes, the kubelet starts a **new** container from the image, and every file the app wrote is gone. Also, two containers in one pod can't see each other's files.

A **volume** solves both. It is a directory that belongs to the **pod** (or lives even longer), and containers mount it.

| Where the file is | Container crash | Pod deleted | Node lost |
|---|---|---|---|
| Container file system | Lost | Lost | Lost |
| `emptyDir` | **Kept** | Lost | Lost |
| `hostPath` | Kept | Stays on **that node** | Lost |
| PersistentVolume on network storage | Kept | **Kept** | **Kept** |

## Two steps, always

```yaml
spec:
  volumes:              # 1. the pod says WHAT the volume is
    - name: cache
      emptyDir: {}
  containers:
    - name: app
      image: busybox:1.37
      volumeMounts:     # 2. each container says WHERE it wants it
        - name: cache   # same name as above
          mountPath: /cache
          readOnly: false
```

Mounting over a directory that has files in the image **hides** those files.

## Types you will meet

| Type | What it is | Use |
|---|---|---|
| **emptyDir** | Empty directory, lives as long as the pod | Scratch space, sharing between containers |
| **configMap**, **secret** | Files made from the objects | Config, passwords |
| **downwardAPI** | Information about the pod itself as files | Labels, limits |
| **projected** | Several of the above in **one** directory | Service account tokens, combined config |
| **persistentVolumeClaim** | Real storage that outlives the pod | Databases, uploads |
| **hostPath** | A path of the node | Node agents only |
| **nfs** | A shared network folder | Old shared storage |
| **image** | The files of a container image, read-only | Shipping data or models as an image (stable since v1.36) |

**What changed:** old lists show `awsElasticBlockStore`, `gcePersistentDisk` and `azureDisk` in the pod spec. Cloud disks now come from **CSI drivers**, used through a claim. `gitRepo` no longer works either; clone in an init container into an emptyDir.

## emptyDir

It is created empty when the pod lands on a node, and deleted for ever when the pod leaves.

### Sharing files between two containers

```bash
kubectl create namespace vol-demo
```

```yaml
# file: shared.yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared
  namespace: vol-demo
spec:
  terminationGracePeriodSeconds: 1
  volumes:
    - name: html
      emptyDir:
        sizeLimit: 50Mi
  containers:
    - name: writer
      image: busybox:1.37
      command: ["sh", "-c", "while true; do date > /out/index.html; sleep 2; done"]
      volumeMounts:
        - {name: html, mountPath: /out}
      resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
    - name: web
      image: nginx:1.29-alpine
      volumeMounts:
        - {name: html, mountPath: /usr/share/nginx/html, readOnly: true}
      resources: {requests: {cpu: 20m, memory: 32Mi}, limits: {memory: 64Mi}}
```

```bash
kubectl apply -f shared.yaml
kubectl wait --for=condition=Ready pod/shared -n vol-demo --timeout=120s
kubectl exec -n vol-demo shared -c web -- sh -c 'until curl -fs http://localhost; do sleep 1; done'
```

nginx serves a file that the other container writes. The mount paths may be different; the volume is the same.

### It survives a crash

This pod writes one line to the volume and one to its own `/tmp`, then crashes on purpose the first time.

```yaml
# file: crash.yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash
  namespace: vol-demo
spec:
  terminationGracePeriodSeconds: 1
  volumes:
    - name: data
      emptyDir: {}
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c"]
      args:
        - |
          echo start >> /data/starts
          echo start >> /tmp/starts
          if [ "$(wc -l < /data/starts)" -ge 2 ]; then
            touch /tmp/ready
            exec sleep 3600
          fi
          exit 1
      readinessProbe:
        exec: {command: ["test", "-f", "/tmp/ready"]}
        periodSeconds: 2
      volumeMounts:
        - {name: data, mountPath: /data}
      resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
```

```bash
kubectl apply -f crash.yaml
kubectl wait --for=condition=Ready pod/crash -n vol-demo --timeout=120s
kubectl exec -n vol-demo crash -- sh -c 'echo "volume: $(wc -l < /data/starts)  own fs: $(wc -l < /tmp/starts)"'
```

Output looks like this (example):

```text
volume: 2  own fs: 1
```

The volume remembers both starts. The container's own file system started from zero.

### Options

| Option | Meaning |
|---|---|
| `emptyDir: {}` | On the node's disk |
| `medium: Memory` | In RAM (tmpfs). Fast and never on disk, but it **counts against the container's memory limit** |
| `sizeLimit: 500Mi` | A maximum. A pod that goes over it on disk is **evicted** |

Good uses: temp files when the root file system is read-only, caches, files fetched by an init container. Never for data you want to keep: a normal rolling update makes a new pod, and the emptyDir is gone.

## hostPath

It mounts a real path of the **node**.

```yaml
# file: hostpath.yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-logs
  namespace: vol-demo
spec:
  terminationGracePeriodSeconds: 1
  volumes:
    - name: logs
      hostPath:
        path: /var/log
        type: Directory       # must already exist
  containers:
    - name: sh
      image: busybox:1.37
      command: ["sleep", "3600"]
      volumeMounts:
        - {name: logs, mountPath: /host/logs, readOnly: true}
      resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
```

```bash
kubectl apply -f hostpath.yaml
kubectl wait --for=condition=Ready pod/node-logs -n vol-demo --timeout=120s
kubectl exec -n vol-demo node-logs -- ls /host/logs
```

| `type` | Meaning |
|---|---|
| `""` | No check (default) |
| `Directory` / `File` | Must exist |
| `DirectoryOrCreate` / `FileOrCreate` | Created if missing |
| `Socket` | A UNIX socket must exist |

**Why to avoid it for apps:**

- The data stays on **one node**. If the pod moves, it sees another, empty directory.
- It is a **security hole**. A pod that can write to `/` of the node owns the node. The `baseline` and `restricted` security levels forbid hostPath (see [Pod security](06-pod-security.md)).

Real users are node agents, such as log collectors and monitoring, normally as a DaemonSet with a read-only mount.

## projected

It puts several sources into **one** directory: `secret`, `configMap`, `downwardAPI`, `serviceAccountToken` and `clusterTrustBundle`. With normal mounts you can't do that, because two volumes can't share one mount path.

```yaml
# file: projected.yaml
apiVersion: v1
kind: ConfigMap
metadata: {name: app-config, namespace: vol-demo}
data:
  log-level: info
---
apiVersion: v1
kind: Pod
metadata:
  name: projected
  namespace: vol-demo
  labels: {app: demo, tier: backend}
spec:
  terminationGracePeriodSeconds: 1
  volumes:
    - name: all
      projected:
        sources:
          - configMap:
              name: app-config
          - downwardAPI:
              items:
                - path: labels
                  fieldRef: {fieldPath: metadata.labels}
          - serviceAccountToken:
              path: token
              audience: billing-api       # who may accept this token
              expirationSeconds: 3600     # at least 600
  containers:
    - name: sh
      image: busybox:1.37
      command: ["sleep", "3600"]
      volumeMounts:
        - {name: all, mountPath: /etc/app, readOnly: true}
      resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {memory: 32Mi}}
```

```bash
kubectl apply -f projected.yaml
kubectl wait --for=condition=Ready pod/projected -n vol-demo --timeout=120s
kubectl exec -n vol-demo projected -- sh -c 'ls /etc/app; cat /etc/app/log-level; echo; cat /etc/app/labels'
```

You already use this type without knowing it: the API token that Kubernetes puts into a pod is a projected volume. The kubelet replaces the token before it expires.

## subPath: only a part of a volume

`subPath` mounts one file or sub-directory instead of the whole volume.

```yaml
volumeMounts:
  - name: site
    mountPath: /var/www/uploads
    subPath: uploads          # the folder "uploads" inside the volume
```

**Trap:** a ConfigMap or Secret mounted with `subPath` is **never updated** while the pod runs.

## Common mistakes

- Using `emptyDir` for a database or for uploads.
- `volumeMounts.name` that doesn't match a name in `volumes`. The API rejects the pod.
- Mounting on `/app` or `/etc/nginx` and hiding the files of the image.
- `medium: Memory` without thinking of the memory limit: the container is killed (OOM).
- `hostPath` for app data, because "it works on my one-node cluster".
- `Permission denied` for a non-root user on a mounted volume: set `fsGroup` in the pod's `securityContext`.

## Clean up

```bash
kubectl delete namespace vol-demo
```

---

[Section overview](README.md) · [Quick view](notes.md) | [PersistentVolumes, claims and StorageClasses](02-persistent-volumes-and-storage-classes.md) →

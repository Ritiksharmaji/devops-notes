# StatefulSets

> Part of **Advanced Kubernetes** (GeeksforGeeks Kubernetes tutorial, section 8). Notes are in my own words.

## What it is and why it exists

Pods of a **Deployment** are all the same. Names are random, and any Pod can replace any other. That fits a web API.

A database cluster is different. Copy 0 may be the primary, copy 1 a replica, and each has **its own data**. If copy 1 is replaced, the new one must come back with the same name and the same disk. A **StatefulSet** gives that.

| | Deployment | StatefulSet |
|---|---|---|
| Pod names | `web-7d9f…-x2k` (random) | `web-0`, `web-1`, `web-2` |
| DNS name per Pod | No | Yes, with a headless Service |
| Storage | All Pods share the volumes in the template | One PersistentVolumeClaim **per Pod** |
| Create and scale | All at once | In order: 0, 1, 2. Down: 2, 1, 0 |
| Update | New Pod first, then delete the old | Delete, then create the same name, from the highest number down |
| Use for | Stateless apps | Databases, Kafka, ZooKeeper, etcd, search clusters |

A StatefulSet does **not** copy data between Pods. Replication is the job of the database itself or of its operator.

## The three parts

1. A **headless Service** (`clusterIP: None`). It has no virtual IP. DNS returns the Pod IPs, and each Pod gets its own name.
2. The **StatefulSet**, with `serviceName` pointing to that Service.
3. **`volumeClaimTemplates`**: a pattern from which each Pod gets its own claim.

```text
web-0  <->  PVC data-web-0     web-0.web.adv-state.svc.cluster.local
web-1  <->  PVC data-web-1     web-1.web.adv-state.svc.cluster.local
web-2  <->  PVC data-web-2     web-2.web.adv-state.svc.cluster.local
             ^ <template name>-<pod name>    ^ <pod>.<service>.<namespace>.svc.<cluster domain>
```

## Example

On its first start each Pod writes a page to its own volume. Later starts keep the file, so we can prove that the data stays.

```yaml
# file: web.yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  clusterIP: None              # headless
  selector: {app: web}
  ports:
    - {name: http, port: 80}
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: web             # the headless Service above
  replicas: 3
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          env:
            - {name: VERSION, value: v1}
          command:
            - sh
            - -c
            - |
              f=/usr/share/nginx/html/index.html
              [ -f $f ] || echo "data of $(hostname), written $(date +%T)" > $f
              exec nginx -g 'daemon off;'
          ports:
            - {name: http, containerPort: 80}
          readinessProbe:
            httpGet: {path: /, port: http}
            periodSeconds: 2
          volumeMounts:
            - {name: data, mountPath: /usr/share/nginx/html}
          resources:
            requests: {cpu: 20m, memory: 32Mi}
            limits: {memory: 64Mi}
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests: {storage: 64Mi}
        # no storageClassName: the default class of the cluster is used
```

```bash
kubectl create namespace adv-state
kubectl apply -n adv-state -f web.yaml
kubectl rollout status -n adv-state statefulset/web --timeout=85s
kubectl get pods,pvc -n adv-state
```

Output looks like this (example, shortened):

```text
NAME        READY   STATUS    RESTARTS   AGE
pod/web-0   1/1     Running   0          40s
pod/web-1   1/1     Running   0          28s
pod/web-2   1/1     Running   0          15s

NAME                               STATUS   CAPACITY   ACCESS MODES
persistentvolumeclaim/data-web-0   Bound    64Mi       RWO
persistentvolumeclaim/data-web-1   Bound    64Mi       RWO
persistentvolumeclaim/data-web-2   Bound    64Mi       RWO
```

The ages show the order: `web-1` started only when `web-0` was Ready.

### Stable names

```bash
kubectl run client -n adv-state --image=busybox:1.37 --restart=Never --command -- sleep 3600
kubectl wait -n adv-state --for=condition=Ready pod/client --timeout=60s
kubectl exec -n adv-state client -- nslookup web.adv-state.svc.cluster.local     # all Pod IPs
kubectl exec -n adv-state client -- wget -qO- http://web-1.web                   # exactly Pod 1
```

This is how an app finds the primary: `db-0.db`. IPs change after a restart; the names do not.

### Stable storage

```bash
kubectl exec -n adv-state web-1 -- cat /usr/share/nginx/html/index.html
kubectl delete pod web-1 -n adv-state
kubectl rollout status -n adv-state statefulset/web --timeout=60s
kubectl exec -n adv-state web-1 -- cat /usr/share/nginx/html/index.html
```

The name and the written time are the same. A new container, the old data.

### Scaling down keeps the claims

```bash
kubectl scale statefulset web -n adv-state --replicas=1
kubectl wait -n adv-state --for=delete pod/web-1 --timeout=60s
kubectl get pvc -n adv-state
```

All three claims are still there, and you still pay for the disks. If you scale up again, `web-1` gets its old data back. To let Kubernetes delete them, set the retention policy (stable since v1.32; both default to `Retain`):

```yaml
spec:
  persistentVolumeClaimRetentionPolicy:
    whenScaled: Retain     # Delete: remove the claim when its replica is scaled away
    whenDeleted: Delete    # Delete: remove all claims together with the StatefulSet
```

## Updates

| `updateStrategy.type` | Behaviour |
|---|---|
| `RollingUpdate` (default) | One Pod at a time, from the highest number to 0; waits for Ready |
| `OnDelete` | Nothing happens until **you** delete a Pod |
| `Recreate` | Deletes all Pods, then creates the new ones. New: beta in v1.38 |

With **`partition`** only Pods with a number ≥ partition are updated. That is a canary for stateful apps:

```bash
kubectl scale statefulset web -n adv-state --replicas=3
kubectl rollout status -n adv-state statefulset/web --timeout=80s
kubectl patch statefulset web -n adv-state -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":2}}}}'
kubectl set env -n adv-state statefulset/web VERSION=v2
kubectl rollout status -n adv-state statefulset/web --timeout=80s
kubectl get pods -n adv-state -l app=web -o custom-columns='POD:.metadata.name,VERSION:.spec.containers[0].env[0].value'
```

Only `web-2` has `v2`. Set the partition to 0 to finish.

If the Pods don't need the order at start, `podManagementPolicy: Parallel` starts and stops them all at once when scaling. Names and disks stay stable.

## When a rollout is stuck

If the new version never gets Ready, the StatefulSet waits for ever. With the default policy, putting the old template back is **not enough**: you must also delete the broken Pod, then it is created again from the good template.

If a **node** dies, its Pod is not replaced quickly either. Kubernetes can't know if the old `web-1` still writes to the disk, and two of them could damage the data. Force-delete such a Pod only when you are sure the machine is off.

## Should you run a database in Kubernetes?

| Choice | When |
|---|---|
| Managed service (RDS, Cloud SQL) | Default for production with a small team. Backups and failover are done for you |
| **Operator** (CloudNativePG, Strimzi) | You want it in the cluster, with failover and backups |
| Your own StatefulSet | Learning, dev, simple single-copy services |

## Common mistakes

- **One shared claim.** Some tutorials mount a normal PVC under `volumes` in a StatefulSet. Then all Pods use the **same** disk, and the main benefit is lost. Use `volumeClaimTemplates`.
- **`replicas: 3` on a plain `postgres` image.** You get three separate databases, not a cluster.
- Forgetting to create the headless Service, or a different name in `serviceName`. Then the Pod names don't resolve.
- Trying to change `volumeClaimTemplates`, `serviceName` or `selector` later. The API rejects it. To grow a disk, edit the PVCs, if the StorageClass allows expansion.
- No default StorageClass: Pods stay `Pending`. Check `kubectl get storageclass`.
- Thinking the retained claims are backups. They are the only copy.

## Clean up

Deleting the namespace deletes its claims too, and with them the data.

```bash
kubectl delete namespace adv-state
```

---

← [Probes](05-probes.md) | [Section overview](README.md) · [Quick view](notes.md) | [CPU and memory management](07-cpu-and-memory.md) →

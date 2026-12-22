# PersistentVolumes, claims and StorageClasses (my addition)

> Part of **Storage and security** (GeeksforGeeks Kubernetes tutorial, section 5). Notes are in my own words.

## The idea

A database needs storage that lives longer than any pod. But the developer should not need to know whether it is an AWS disk, an NFS share or a local SSD. So Kubernetes splits the job:

| Object | Who writes it | Meaning |
|---|---|---|
| **PersistentVolumeClaim (PVC)** | Developer | "I need 10 GiB, writable from one node" |
| **StorageClass** | Platform team or cloud | "This is how we make fast disks here" |
| **PersistentVolume (PV)** | Normally created **automatically** | One real disk |

```text
Pod --uses--> PVC --bound 1:1--> PV --is--> real disk
               |                  ^
               +--> StorageClass --+   (its provisioner creates the PV and the disk)
```

A PVC lives in a **namespace**. PVs and StorageClasses belong to the **whole cluster**.

- **Dynamic provisioning**: the claim names a class, and a driver creates the disk. This is the normal way.
- **Static provisioning**: an admin creates PVs by hand, and claims look for a match.

The drivers are **CSI** plugins (Container Storage Interface), for example the AWS EBS CSI driver.

## Which classes do I have?

```bash
kubectl get storageclass
```

Output looks like this (example, kind):

```text
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  5m
```

A claim without `storageClassName` uses the class marked **(default)**. Local clusters such as kind, minikube and k3s have one. On some clouds you must install the driver or make a class first.

## Example: Postgres that keeps its data

```bash
kubectl create namespace pv-demo
kubectl create secret generic db -n pv-demo --from-literal=password="$(openssl rand -hex 16)"
```

```yaml
# file: postgres.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
  namespace: pv-demo
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
  # storageClassName: fast     # leave out = default class
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db
  namespace: pv-demo
spec:
  replicas: 1
  strategy:
    type: Recreate             # stop the old pod before starting the new one
  selector:
    matchLabels: {app: db}
  template:
    metadata:
      labels: {app: db}
    spec:
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: db-data
      containers:
        - name: postgres
          image: postgres:17-alpine
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: {name: db, key: password}
            - name: PGDATA      # a sub-folder: some disks have a lost+found in the root
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - {name: data, mountPath: /var/lib/postgresql/data}
          readinessProbe:
            exec: {command: ["pg_isready", "-U", "postgres", "-h", "127.0.0.1"]}
            periodSeconds: 3
          resources:
            requests: {cpu: 100m, memory: 128Mi}
            limits: {memory: 512Mi}
```

```bash
kubectl apply -f postgres.yaml
kubectl rollout status deployment/db -n pv-demo --timeout=240s
kubectl get pvc,pv -n pv-demo
```

Output looks like this (example, shortened):

```text
NAME                            STATUS   VOLUME        CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/db-data   Bound    pvc-6b1f…     1Gi        RWO            standard
```

Write a row, **delete the pod**, and read the row from the new pod:

```bash
kubectl exec -n pv-demo deploy/db -- psql -U postgres -c "create table note(t text); insert into note values ('still here');"
kubectl delete pod -n pv-demo -l app=db
kubectl rollout status deployment/db -n pv-demo --timeout=120s
kubectl exec -n pv-demo deploy/db -- psql -U postgres -tc "select t from note;"
```

The new pod mounts the same claim and finds the data.

For real databases, use a **StatefulSet** (it gives each replica its own claim, see [Advanced Kubernetes](../08-advanced/README.md)), or a managed database such as RDS.

## Access modes

| Mode | Short | Meaning |
|---|---|---|
| `ReadWriteOnce` | RWO | Read-write from **one node**. Several pods on that node can share it |
| `ReadWriteOncePod` | RWOP | Read-write from **one pod** in the whole cluster (CSI only) |
| `ReadOnlyMany` | ROX | Read-only from many nodes |
| `ReadWriteMany` | RWX | Read-write from many nodes |

RWO says **node**, not pod. That is a favourite interview trap.

What is possible depends on the storage. **Block disks** (AWS EBS, Azure Disk) are normally RWO. For RWX you need a **shared file system**, such as NFS, AWS EFS or Azure Files. For user uploads, object storage (S3) is often better than any volume.

## Reclaim policy: what happens when I delete the claim?

| Policy | After the PVC is deleted | Default for |
|---|---|---|
| **Delete** | The PV **and the real disk are deleted** | Dynamic volumes |
| **Retain** | The PV stays in phase `Released`, and the data is kept | PVs written by hand |

(`Recycle` is deprecated.)

So on most clusters `kubectl delete pvc` **destroys the data**. Protect an important volume:

```bash
PV=$(kubectl get pvc db-data -n pv-demo -o jsonpath='{.spec.volumeName}')
kubectl patch pv "$PV" -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
kubectl get pv "$PV"
kubectl patch pv "$PV" -p '{"spec":{"persistentVolumeReclaimPolicy":"Delete"}}'
```

(The last line puts it back, so that the clean-up leaves nothing behind.)

A claim that a pod still uses is not removed at once. It stays in `Terminating` until the pod is gone.

## StorageClass

```yaml
# file: fast-class.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-keep
provisioner: ebs.csi.aws.com            # the CSI driver; this one is for AWS
parameters:                             # each driver has its own parameters
  type: gp3
  encrypted: "true"
reclaimPolicy: Retain                   # default: Delete
allowVolumeExpansion: true              # lets you grow claims later
volumeBindingMode: WaitForFirstConsumer # default: Immediate
```

```bash
# no-run  (needs AWS and the EBS CSI driver)
kubectl apply -f fast-class.yaml
kubectl annotate storageclass fast-keep storageclass.kubernetes.io/is-default-class=true
```

**Why `WaitForFirstConsumer`?** A cloud disk lives in **one zone**. With `Immediate`, the disk may be created in zone A while the pod can only run in zone B, and the pod never starts. With `WaitForFirstConsumer`, Kubernetes waits for the pod, and makes the disk where the pod will run. So a claim that is `Pending` with no pod is **normal** in this mode.

## Growing a claim

If the class has `allowVolumeExpansion: true`, edit the size in the PVC:

```bash
# no-run  (many local clusters can't expand volumes)
kubectl patch pvc db-data -n pv-demo -p '{"spec":{"resources":{"requests":{"storage":"5Gi"}}}}'
```

You can grow, but **not make it smaller** than it is. Change the PVC, never the PV.

## Static provisioning

Here an admin offers a volume, and the claim finds it by class, size and access mode.

```yaml
# file: static.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-demo-manual             # no namespace: cluster-wide
spec:
  storageClassName: manual         # only a label here; no such class is needed
  capacity: {storage: 1Gi}
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  hostPath:                        # for one-node test clusters only
    path: /tmp/pv-demo-manual
    type: DirectoryOrCreate
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: manual
  namespace: pv-demo
spec:
  storageClassName: manual
  accessModes: [ReadWriteOnce]
  resources: {requests: {storage: 500Mi}}
```

```bash
kubectl apply -f static.yaml
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/manual -n pv-demo --timeout=60s
kubectl get pvc manual -n pv-demo
kubectl delete pvc manual -n pv-demo
kubectl wait --for=jsonpath='{.status.phase}'=Released pv/pv-demo-manual --timeout=60s
kubectl get pv pv-demo-manual
```

- The claim asked for 500 Mi and got the whole 1 Gi volume. Binding is always **one to one**.
- After the claim is deleted, the PV is `Released`, **not** `Available`. A new claim can't take it, because it still holds the old data. An admin must clean it up first.
- `storageClassName: ""` in a claim means "no dynamic provisioning, only PVs without a class". It is not the same as leaving the field out.

## Phases

| PV phase | Meaning |
|---|---|
| `Available` | Free |
| `Bound` | Taken by a claim |
| `Released` | The claim is gone; waiting for an admin |
| `Failed` | Automatic clean-up failed |

## My PVC is Pending

```bash
kubectl describe pvc db-data -n pv-demo
kubectl get events -n pv-demo --sort-by=.lastTimestamp | tail -5
```

| Reason | Fix |
|---|---|
| `WaitForFirstConsumer` and no pod yet | Nothing. Create the pod |
| No default StorageClass | Set `storageClassName`, or mark a class as default |
| The CSI driver is missing or has no cloud permissions | Install it, check its logs and its IAM role |
| Access mode not supported (RWX on a block disk) | Use other storage |

## Common mistakes

- A `RollingUpdate` Deployment with an RWO disk. The new pod waits for the disk of the old pod, and the rollout hangs. Use `Recreate` or a StatefulSet.
- `replicas: 3` of a database on **one** claim. They would corrupt each other's files.
- Deleting a namespace and losing every database in it (with `Delete`).
- Thinking a PV is a **backup**. It is one disk. Take snapshots or dumps.
- Using `hostPath` PVs on a cluster with several nodes.

## Clean up

```bash
kubectl delete namespace pv-demo
kubectl delete pv pv-demo-manual
```

---

← [Volumes](01-volumes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Secrets](03-secrets.md) →

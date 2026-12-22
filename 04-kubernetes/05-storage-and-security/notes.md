# Storage and security — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Volumes](01-volumes.md) | A directory of the pod; `emptyDir` survives a crash, not the pod |
| 2 | [PV, PVC, StorageClass](02-persistent-volumes-and-storage-classes.md) | You claim storage, a driver creates the disk, the data outlives the pod |
| 3 | [Secrets](03-secrets.md) | For sensitive values; base64 is not encryption |
| 4 | [Working with Secrets](04-working-with-secrets.md) | Env or files, rotation, private images |
| 5 | [RBAC and ServiceAccounts](05-rbac-and-service-accounts.md) | Who may do what; pods have an identity too |
| 6 | [Pod security](06-pod-security.md) | Run as non-root, and let the namespace refuse unsafe pods |

## Cheat sheet

```bash
# no-run  (templates)
kubectl get storageclass
kubectl get pvc,pv
kubectl describe pvc NAME                                   # why is it Pending?
kubectl patch pv NAME -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'

kubectl create secret generic db --from-literal=password=VALUE
kubectl create secret generic db --from-file=password=./pw.txt --dry-run=client -o yaml | kubectl apply -f -
kubectl create secret tls web-tls --cert=tls.crt --key=tls.key
kubectl create secret docker-registry regcred --docker-server=HOST --docker-username=U --docker-password=TOKEN
kubectl get secret db -o jsonpath='{.data.password}' | base64 -d
kubectl rollout restart deployment/app                      # after a change, for env variables

kubectl create role reader --verb=get,list,watch --resource=pods
kubectl create rolebinding rb --role=reader --serviceaccount=NS:SA
kubectl auth can-i list pods --as=system:serviceaccount:NS:SA -n NS
kubectl create token SA --duration=10m

kubectl label ns NS pod-security.kubernetes.io/enforce=restricted --dry-run=server --overwrite
```

## Which storage when

| Need | Use |
|---|---|
| Scratch space, share between containers | `emptyDir` |
| Config and passwords as files | `configMap`, `secret`, `projected` |
| Database disk | PVC, RWO, in a StatefulSet |
| Same files on many nodes | PVC, RWX (NFS, EFS, Azure Files) |
| User uploads | Often object storage (S3) instead |
| Node agent reads node files | `hostPath`, read-only |

## Access modes and reclaim

| | Meaning |
|---|---|
| RWO | Read-write from one **node** |
| RWOP | Read-write from one **pod** |
| ROX / RWX | Many nodes, read-only / read-write |
| `Delete` (default for dynamic) | PVC deleted = **disk deleted** |
| `Retain` | Disk is kept; the PV becomes `Released` |

## When does a changed Secret arrive?

| Used as | Updated? |
|---|---|
| Env variable | Only after a restart |
| File in a volume | By itself, after a short delay |
| File with `subPath` | Only after a restart |

## RBAC in one table

| | Namespace | Cluster |
|---|---|---|
| Rights | Role | ClusterRole |
| Give them | RoleBinding (to a Role **or** a ClusterRole) | ClusterRoleBinding |

## Minimal hardened container

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile: {type: RuntimeDefault}
  containers:
    - name: app
      image: registry.example.com/app:1.0.0
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: {drop: ["ALL"]}
```

## Old and new

| Old tutorials | Today |
|---|---|
| `awsElasticBlockStore` in the pod | CSI driver + StorageClass + PVC |
| `gitRepo` volume | Init container + `emptyDir` |
| PodSecurityPolicy | Pod Security Admission (labels) |
| Token Secret for each ServiceAccount | Short-lived tokens; `kubectl create token` |

## Traps to remember

- `kubectl delete pvc` or deleting the namespace usually **destroys the disk**.
- `Pending` + `WaitForFirstConsumer` + no pod is normal.
- RWO + `RollingUpdate` can hang. Use `Recreate` or a StatefulSet.
- Secrets are **not encrypted** in etcd by default.
- `list` on secrets returns the **values**; whoever can create pods can read them too.
- `echo` adds a newline to the password. Use `printf '%s'`.
- Changing the Secret does not change the password in the database.
- The core API group is `""`; Deployments are in `apps`.
- PSA `enforce` checks pods, not Deployments: `0/1` and no pod means "look at the events".

### One line to remember

**Keep data in claims, passwords out of Git, tokens out of pods, and root out of containers.**

## Practice questions

**1. A container crashes and restarts. Which files survive?**

<details><summary>Answer</summary>

Files in volumes, including `emptyDir`. Files in the container's own file system are lost, because a new container is created from the image. If the **pod** is replaced, `emptyDir` is lost too, and only persistent storage remains.

</details>

**2. Explain PV, PVC and StorageClass.**

<details><summary>Answer</summary>

A PVC is a developer's request (size, access mode, class). A StorageClass says how to create storage and with which driver. A PV is one real disk. With dynamic provisioning, the driver creates the PV when a claim asks for it, and they are bound one to one.

</details>

**3. Can two pods use the same `ReadWriteOnce` volume?**

<details><summary>Answer</summary>

Yes, if they run on the **same node**. RWO limits nodes, not pods. For exactly one pod, use `ReadWriteOncePod`.

</details>

**4. Is a Secret safe because it is base64 encoded?**

<details><summary>Answer</summary>

No. base64 has no key, and anyone can decode it. Protection comes from RBAC, encryption at rest (best with KMS), separate namespaces, and an external secret manager.

</details>

**5. You updated a Secret, but the app still uses the old password. Why?**

<details><summary>Answer</summary>

It is used as an environment variable (fixed at start) or mounted with `subPath`. Restart with `kubectl rollout restart`. If it is a normal volume, wait a minute or two, and check that the app reads the file again.

</details>

**6. What is the result of a RoleBinding that points to a ClusterRole?**

<details><summary>Answer</summary>

The subject gets the rights of the ClusterRole, but only in the namespace of the RoleBinding. It lets you define a role once and use it in many namespaces.

</details>

**7. Why is "may create pods" a strong right?**

<details><summary>Answer</summary>

The person can create a pod that mounts any Secret of the namespace or runs as any ServiceAccount there. Without Pod Security, the pod could even mount the node's file system.

</details>

**8. A Deployment shows `0/1`, and `kubectl get pods` is empty. The namespace has `enforce: restricted`. What do you do?**

<details><summary>Answer</summary>

Read the events (`FailedCreate`) of the ReplicaSet. They list the missing settings. Add `runAsNonRoot`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]` and the seccomp profile to the pod template.

</details>

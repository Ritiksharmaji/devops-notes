# Secrets

> Part of **Storage and security** (GeeksforGeeks Kubernetes tutorial, section 5). Notes are in my own words.

## What it is and why it exists

A **Secret** holds a small piece of sensitive data: a password, a token, a private key. It keeps that data **out of** the image, the Git repo and the pod's YAML. The pod only says "give me the key `password` of the Secret `db`".

It works almost like a [ConfigMap](../07-load-balancing-and-configuration/README.md). The differences:

| | ConfigMap | Secret |
|---|---|---|
| For | Normal settings | Sensitive values |
| In the YAML | Plain text | **base64** text |
| On the node | Normal files | Files in memory (tmpfs), not on disk |
| `kubectl describe` | Shows values | Shows only sizes |
| RBAC | Often readable | The built-in `view` role can **not** read them |
| Size limit | 1 MiB | 1 MiB |

## base64 is not encryption

This is the most important line of the topic. **base64 is only another way of writing bytes**, so that binary data fits into YAML. There is no key. Everybody can turn it back.

```bash
kubectl create namespace secret-demo
kubectl create secret generic db -n secret-demo \
  --from-literal=username=shop --from-literal=password=demo-only-123
kubectl get secret db -n secret-demo -o jsonpath='{.data.password}{"\n"}'
kubectl get secret db -n secret-demo -o jsonpath='{.data.password}' | base64 -d; echo
```

Output looks like this (example):

```text
ZGVtby1vbmx5LTEyMw==
demo-only-123
```

So a Secret manifest in Git is a **password in Git**.

## Creating a Secret

### From the command line

| Flag | Result |
|---|---|
| `--from-literal=key=value` | One key. The value lands in your shell history |
| `--from-file=path` | Key = file name, value = file content |
| `--from-file=key=path` | You choose the key |
| `--from-env-file=.env` | One key per line of the file |

```bash
printf '%s' "$(openssl rand -hex 16)" > api-token.txt
kubectl create secret generic api -n secret-demo --from-file=token=api-token.txt
rm api-token.txt
kubectl describe secret api -n secret-demo
```

`describe` prints only `token:  32 bytes`.

**Newline trap:** `echo secret > file` adds a line break, and it becomes part of the password. Then the login fails, and both values look the same on the screen. Use `printf '%s'` or `echo -n`.

### From YAML

| Field | You write |
|---|---|
| `data` | base64 text |
| `stringData` | Plain text. Kubernetes converts it into `data`. Write-only: you never see it when you read the Secret |

```yaml
# file: mail-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: mail
  namespace: secret-demo
type: Opaque
stringData:                     # easier and safer than base64 by hand
  SMTP_USER: mailer
  SMTP_PASSWORD: demo-only-456  # example value; never commit a real one
```

```bash
kubectl apply -f mail-secret.yaml
kubectl get secret mail -n secret-demo -o yaml
```

Look closely at the last output. `kubectl apply` also saves your manifest in the annotation `last-applied-configuration`, so the **plain text** is stored there too. It is one more reason not to manage real secrets with plain YAML files.

## Types

| `type` | Keys it must have | Create it with |
|---|---|---|
| `Opaque` (default) | Anything | `create secret generic` |
| `kubernetes.io/tls` | `tls.crt`, `tls.key` | `create secret tls` |
| `kubernetes.io/dockerconfigjson` | `.dockerconfigjson` | `create secret docker-registry` |
| `kubernetes.io/basic-auth` | `username` or `password` | YAML |
| `kubernetes.io/ssh-auth` | `ssh-privatekey` | YAML |
| `kubernetes.io/service-account-token` | Filled in by Kubernetes | Legacy, avoid |

The type only checks that the right keys are there. It gives no extra protection.

**What changed:** old clusters made a token Secret for every ServiceAccount, and it never expired. Since v1.24 this is not done any more. Pods get short-lived tokens that rotate by themselves (see [RBAC and ServiceAccounts](05-rbac-and-service-accounts.md)).

## Who can read my Secret?

More people than you think:

1. Anyone with RBAC permission `get`, `list` or `watch` on secrets. **`list` alone already returns the values.**
2. Anyone who may **create pods** in the namespace. They mount the Secret in their own pod and read it, even without any permission on secrets.
3. Anyone who can read **etcd** or a backup of it, because by default it is stored there **without encryption**.
4. Root on a node that runs a pod using it.

## Protection step 1: encryption at rest

You tell the API server to encrypt Secrets before it writes them to etcd.

```yaml
# file: encryption-config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources: [secrets]
    providers:
      - secretbox:                # the FIRST provider is used for writing
          keys:
            - name: key1
              secret: REPLACE_WITH_BASE64_OF_32_RANDOM_BYTES
      - identity: {}              # lets it still read old, unencrypted data
```

```bash
# no-run  (on the control plane node of a self-managed cluster)
head -c 32 /dev/urandom | base64                     # make a key
# add to the kube-apiserver flags, and mount the file into its static pod:
#   --encryption-provider-config=/etc/kubernetes/enc/encryption-config.yaml
# then write every old Secret again, so that it gets encrypted:
kubectl get secrets --all-namespaces -o json | kubectl replace -f -
```

| Provider | Note |
|---|---|
| `identity` | **No encryption**. The default |
| `secretbox` | Strong, simple; the key is in a file on the control plane |
| `aescbc`, `aesgcm` | Not recommended in the docs for normal use |
| `kms` v2 | **Best**: the main key stays in an outside key service such as AWS KMS |

If the key is in a file on the same machine as etcd, you are protected against a stolen etcd backup, but not against someone who controls that machine. KMS fixes this.

On a managed cluster (EKS, GKE, AKS) you can't edit API server flags. Look for the provider's own setting for KMS encryption of Secrets.

Encryption at rest changes nothing for people with API access: `kubectl get secret` still shows the value.

## Protection step 2: limit access

- Give `get` on **one named** Secret, not `list` on all of them (`resourceNames`).
- Use a **separate namespace** for each team or app. Who can create pods there can read all its Secrets.
- Mount the Secret only in the container that needs it.
- Never print the environment in logs or error pages.

## Protection step 3: external secret managers

The real value lives in AWS Secrets Manager, HashiCorp Vault, Azure Key Vault or Google Secret Manager. There you get audit logs, rotation and one place for all systems. Two common ways to bring it into the cluster:

| | **External Secrets Operator** | **Secrets Store CSI Driver** |
|---|---|---|
| How | Copies the value into a normal Kubernetes Secret and keeps it in sync | Mounts the value straight into the pod as a file |
| Kubernetes Secret created | Yes | No (optional sync) |
| Env variables work | Yes | Only with the sync |
| Good when | You want simple, standard pods | The value must not be stored in etcd |

```yaml
# file: external-secret.yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: db
  namespace: shop
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: aws                     # how to log in to the outside store
  target:
    name: db                      # the Kubernetes Secret to create
  data:
    - secretKey: password         # key in the Kubernetes Secret
      remoteRef:
        key: prod/shop/db         # name in the outside store
        property: password
```

This file has **no secret in it**, so you can commit it to Git.

Another way for GitOps is to commit an **encrypted** file: **Sealed Secrets** (only the cluster can decrypt it) or **SOPS**.

## Common mistakes

- Thinking that base64 protects anything.
- Committing `secret.yaml`. If it happened, **change the password**. Deleting the file does not remove it from the Git history.
- A trailing newline in the value.
- Putting plain text in `data:`. You get an "illegal base64" error, or worse, wrong bytes if the text happens to be valid base64.
- Giving `list` on secrets "because it is only read access".
- Storing a big file. The limit is 1 MiB.

## Clean up

```bash
kubectl delete namespace secret-demo
```

---

← [PersistentVolumes, claims and StorageClasses](02-persistent-volumes-and-storage-classes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Working with Secrets](04-working-with-secrets.md) →

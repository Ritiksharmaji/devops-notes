# Images in Kubernetes

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## What it is and why it matters

An **image** is the read-only package a container starts from. You build it once and push it to a **registry**. Then every node that must run it **pulls** its own copy.

```text
docker build  ->  push  ->  registry  <-  pull  -  node 1
                                      <-  pull  -  node 2
```

Kubernetes never builds images, and it can't see the images on your laptop. This surprises most beginners.

## Reading an image name

```text
registry.example.com/team/api:1.4.0@sha256:9f2c...
\__________________/ \______/ \___/ \____________/
      registry         path     tag     digest
```

| You write | Kubernetes reads |
|---|---|
| `nginx` | `docker.io/library/nginx:latest` |
| `nginx:1.29-alpine` | `docker.io/library/nginx:1.29-alpine` |
| `ghcr.io/me/api:2.0` | Exactly that |
| `api@sha256:…` | The image with this exact content |
| `api:2.0@sha256:…` | The digest wins; the tag is only for people |

- A **tag** can be moved to other content. A **digest** can't, because it is a hash of the content.
- Kubernetes' own images live on **`registry.k8s.io`**. The older `k8s.gcr.io` in many tutorials is frozen, so change it.

## Pull policy: does the node download again?

`imagePullPolicy` is set per container.

| Policy | What the node does |
|---|---|
| **IfNotPresent** | Pulls only if the image is not on the node yet |
| **Always** | Asks the registry for the digest **every time a container starts**, and downloads only missing layers |
| **Never** | Never pulls. Fails if the image isn't already there |

If you leave it out, the default depends on the tag:

| Image | Default policy |
|---|---|
| No tag, or `:latest` | `Always` |
| Any other tag | `IfNotPresent` |
| A digest | `IfNotPresent` |

A **server dry run** shows the defaults without creating anything:

```bash
kubectl create namespace obj-images
kubectl wait --for=create serviceaccount/default -n obj-images --timeout=30s

for image in nginx nginx:latest nginx:1.29-alpine; do
  policy=$(kubectl run test --image="$image" -n obj-images --dry-run=server \
    -o jsonpath='{.spec.containers[0].imagePullPolicy}')
  echo "$image -> $policy"
done
```

Output looks like this (example):

```text
nginx -> Always
nginx:latest -> Always
nginx:1.29-alpine -> IfNotPresent
```

The default is chosen **once, when the object is created**. If you later change the tag to `:latest`, the policy stays `IfNotPresent`.

## Why `latest` is a bad idea

- You can't tell which version runs.
- Two nodes may run different code under the same tag.
- A rollback to "the previous image" has nothing to go back to.
- If you push again to the same tag, the Pod template does not change, so **no rollout starts**.

Use a new tag for each build (`1.4.0`, or the git commit), and a digest when it must be exact. To see the digest that really runs:

```bash
kubectl run web --image=nginx:1.29-alpine -n obj-images
kubectl wait --for=condition=Ready pod/web -n obj-images --timeout=80s
kubectl get pod web -n obj-images -o jsonpath='{.status.containerStatuses[0].imageID}{"\n"}'
```

## Using an image you built on your laptop

A local cluster has its own image store. Either push to a registry, or copy the image in:

```bash
# no-run  (needs Docker and a kind or minikube cluster)
docker build -t shop-api:dev1 .
kind load docker-image shop-api:dev1          # kind
minikube image load shop-api:dev1             # minikube
```

Use a tag other than `latest`. Otherwise the policy is `Always`, the node asks Docker Hub, and the pull fails.

## Private registries

The node needs a login. Kubernetes keeps it in a Secret of type `kubernetes.io/dockerconfigjson`.

```bash
# these are placeholder values
kubectl create secret docker-registry regcred -n obj-images \
  --docker-server=registry.example.com \
  --docker-username=ci-reader \
  --docker-password=not-a-real-password
kubectl get secret regcred -n obj-images
```

**Way 1: name it in the Pod.**

```yaml
# file: private.yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-api
spec:
  imagePullSecrets:
    - name: regcred             # must be in the same namespace
  containers:
    - name: api
      image: registry.example.com/team/api:1.4.0
```

```bash
kubectl apply -f private.yaml -n obj-images --dry-run=server
```

**Way 2: attach it to the ServiceAccount.** New Pods in the namespace that use this account then get it automatically.

```bash
kubectl patch serviceaccount default -n obj-images \
  -p '{"imagePullSecrets": [{"name": "regcred"}]}'
kubectl run auto --image=nginx:1.29-alpine -n obj-images --dry-run=server \
  -o jsonpath='{.spec.imagePullSecrets}{"\n"}'
```

The patch replaces the whole list, so include entries that are already there.

| Way | Good for |
|---|---|
| `imagePullSecrets` in the Pod | One app |
| `imagePullSecrets` on the ServiceAccount | A whole namespace |
| **Kubelet credential provider** (a plugin on the node) | Cloud registries with short-lived logins. Managed clusters often set it up for their own registry |
| Images already on the node | Offline clusters |

Give the cluster a **read-only** token, never your own password.

Since v1.35 the kubelet also checks by default that a Pod is allowed to use a private image that **another** Pod already pulled to the node. Before, any Pod on that node could reuse it with `IfNotPresent`.

## When the pull fails

| Status | Meaning |
|---|---|
| `ErrImagePull` | The pull just failed |
| `ImagePullBackOff` | It failed, and Kubernetes waits before the next try. The wait grows up to 5 minutes |
| `ErrImageNeverPull` | Policy is `Never`, and the image is not on the node |
| `InvalidImageName` | The name is not written correctly (for example, capital letters) |

Make one on purpose:

```bash
kubectl run typo --image=nginx:no-such-tag -n obj-images
kubectl wait --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=ImagePullBackOff \
  pod/typo -n obj-images --timeout=80s
kubectl describe pod typo -n obj-images | tail -8      # the Events explain why
```

Repair it. The image is one of the few fields you can change on an existing Pod:

```bash
kubectl set image pod/typo typo=nginx:1.29-alpine -n obj-images
kubectl wait --for=condition=Ready pod/typo -n obj-images --timeout=80s
```

Checklist, in this order:

1. Is the name and **tag** spelled correctly, and was it pushed?
2. Is it private? Is the pull secret in the **same namespace**?
3. Was it built for the right CPU? An image built on an Apple Silicon Mac is `arm64`; many servers are `amd64`. Build with `docker buildx build --platform linux/amd64,linux/arm64`.
4. Can the node reach the registry (proxy, firewall)?
5. Is it Docker Hub's rate limit? Log in, or use a mirror.

## Common mistakes

- Pushing new code to the same tag and expecting the Pods to change.
- Creating the pull secret in `default` while the app runs in `prod`.
- Thinking `Always` downloads the full image each time. It downloads only what changed.
- Storing the registry password in git inside a Secret manifest. Base64 is not encryption.
- Huge images: every new node must pull them before the Pod starts.

## Clean up

```bash
kubectl delete namespace obj-images
```

---

← [Containers in Kubernetes](01-containers-in-kubernetes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Pods](03-pods.md) →

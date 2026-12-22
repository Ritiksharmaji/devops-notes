# kubectl create vs kubectl apply

> Part of **kubectl** (GeeksforGeeks Kubernetes tutorial, section 6). Notes are in my own words.

Both send objects to the cluster. The difference is what you say:

- **`create`** (imperative): "**make** this object". Error if it is already there.
- **`apply`** (declarative): "make the cluster **look like this file**". Creates or updates. Run it as often as you like.

| | `create` | `apply` |
|---|---|---|
| Object does not exist | Created | Created |
| Object exists | Error `AlreadyExists` | Updated with the differences |
| Needs a file | No, flags are enough | Yes (`-f`, `-k`) |
| Safe to repeat | No | Yes |
| Good for | Quick tests, **writing YAML for you**, Secrets | Everything real: Git, CI/CD |
| Style | Imperative | Declarative |

Other verbs: `replace` overwrites the whole object, `edit` opens it in an editor, `patch` changes some fields.

## Try it

```bash
kubectl create namespace cva
kubectl create deployment web -n cva --image=nginx:1.29-alpine
kubectl create deployment web -n cva --image=nginx:1.29-alpine || true
```

The second one fails, as expected. Output looks like this (example):

```text
error: failed to create deployment: deployments.apps "web" already exists
```

## Let `create` write the YAML

Nobody remembers all the YAML. With `--dry-run=client -o yaml`, nothing is sent; you only get the text:

```bash
kubectl delete deployment web -n cva
kubectl create deployment web --image=nginx:1.29-alpine --replicas=2 --port=80 \
  --dry-run=client -o yaml > web.yaml
echo '---' >> web.yaml
kubectl create service clusterip web --tcp=80:80 --dry-run=client -o yaml >> web.yaml
cat web.yaml
```

Clean the file (remove `status`, add resources and probes) and put it in Git. This is also a big time saver in the CKA and CKAD exams.

## Now use `apply`

```bash
kubectl apply -n cva -f web.yaml
kubectl apply -n cva -f web.yaml
kubectl rollout status -n cva deployment/web --timeout=120s
```

The second time it says `unchanged`. Now change the file and see the difference **before** you send it:

```bash
sed 's/replicas: 2/replicas: 3/' web.yaml > new.yaml && mv new.yaml web.yaml
kubectl diff -n cva -f web.yaml || true
kubectl apply -n cva -f web.yaml
kubectl get deployment web -n cva
```

`kubectl diff` compares your file with the live object. Its exit code is **1 when there is a difference**, so `|| true` stops the script from failing.

## Three kinds of dry run and checks

| Command | Who checks | Finds |
|---|---|---|
| `--dry-run=client` | Only kubectl | Bad YAML |
| `--dry-run=server` | The API server, but nothing is saved | Also wrong values, quotas, admission rules |
| `kubectl diff` | The API server | What would change |

```bash
kubectl apply -n cva -f web.yaml --dry-run=server
```

## How does `apply` know what to remove?

You delete a line from the file. Should that field go away in the cluster, or did someone else set it? Classic (client-side) apply compares **three** things:

```text
1. your file now
2. the last file you applied   (saved in an annotation on the object)
3. the live object

in 2 but not in 1        -> you removed it      -> delete the field
in 3 but not in 1 and 2  -> somebody else's     -> leave it alone
in 1                     -> set it to your value
```

```bash
kubectl apply view-last-applied deployment/web -n cva | head -20
```

The annotation is `kubectl.kubernetes.io/last-applied-configuration`. An object made with `create` does not have it. The first `apply` on it prints a warning and adds it. It works, but fields that you left out of the file stay as they are. Start with `apply`, or use `create --save-config`.

## Server-side apply

A newer way: the **API server** does the merge, and it records **who owns which field** (`managedFields`). If two writers want different values for one field, the second gets a **conflict** instead of overwriting in silence.

```yaml
# file: team-a.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: shared
data:
  color: blue
  size: large
```

```yaml
# file: team-b.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: shared
data:
  color: green
```

```bash
kubectl apply -n cva --server-side --field-manager=team-a -f team-a.yaml
kubectl apply -n cva --server-side --field-manager=team-b -f team-b.yaml || true
```

The second command fails. Output looks like this (example, shortened):

```text
error: Apply failed with 1 conflict: conflict with "team-a": .data.color
```

Team B has three choices: use the same value, stop sending that field, or take it over on purpose:

```bash
kubectl apply -n cva --server-side --field-manager=team-b --force-conflicts -f team-b.yaml
kubectl get configmap shared -n cva -o jsonpath='{.data}{"\n"}'
kubectl get configmap shared -n cva -o yaml --show-managed-fields | grep 'manager:'
```

`color` is now `green`, and `size: large` is still there, because team B never spoke about it.

| | Client-side apply (default in kubectl) | Server-side apply (`--server-side`) |
|---|---|---|
| Merge done by | kubectl | API server |
| Remembers through | An annotation | `managedFields` |
| Two writers | Last one wins, in silence | Conflict error |
| Very large objects (big CRDs) | Can fail, because the annotation has a size limit | Works |

## The replicas trap

If a **HorizontalPodAutoscaler** changes `replicas`, don't keep `replicas` in your file. Otherwise each `apply` sets the old number again, and the app jumps between two sizes.

## Which one when

- Real environments: files in Git, `kubectl diff`, then `kubectl apply`. Or a GitOps tool (Argo CD, Flux) that applies for you.
- A quick test Pod: `kubectl run` or `kubectl create`.
- A Secret from a local value, repeatable in a script:

```bash
printf 'demo-only' > token.txt
kubectl create secret generic api-token -n cva --from-file=token=token.txt \
  --dry-run=client -o yaml | kubectl apply -n cva -f -
rm token.txt
```

This pattern (`create … --dry-run=client -o yaml | kubectl apply -f -`) gives you the easy flags of `create` and the safe repeat of `apply`.

## Common mistakes

- Mixing `apply` with `edit`, `scale` or `set image`. The cluster and Git no longer agree, and the next `apply` brings back the old values.
- Expecting `apply` to delete objects whose **file** you removed. It does not. Delete them yourself, or let a GitOps tool do it. `--prune` exists but is still alpha.
- `kubectl replace --force`. It deletes and creates again, so there is downtime.
- Trying to change an immutable field, such as a Deployment's `selector`. `apply` gives an error; you must delete and create again.

## Clean up

```bash
kubectl delete namespace cva
```

---

← [kubectl delete](03-kubectl-delete.md) | [Section overview](README.md) · [Quick view](notes.md)

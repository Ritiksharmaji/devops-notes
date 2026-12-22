# kubectl — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [What is kubectl?](01-what-is-kubectl.md) | A client for the API server; the context decides which cluster |
| 2 | [Commands guide](02-kubectl-commands.md) | get → describe → logs → exec / debug → change |
| 3 | [kubectl delete](03-kubectl-delete.md) | Delete the owner; know grace period, cascade and finalizers |
| 4 | [create vs apply](04-create-vs-apply.md) | `create` makes once, `apply` keeps the cluster like the file |

## Cheat sheet

```bash
# no-run  (templates)
# where am I?
kubectl config get-contexts
kubectl config use-context NAME
kubectl config set-context --current --namespace=shop

# look
kubectl get pods -A -o wide
kubectl get pods -l app=web -w
kubectl describe pod POD
kubectl events --types=Warning
kubectl logs POD --previous
kubectl logs -f deploy/web -c app
kubectl top pods --sort-by=memory
kubectl explain pod.spec.containers.resources

# go inside
kubectl exec -it deploy/web -- sh
kubectl port-forward svc/web 8080:80
kubectl debug POD -it --image=busybox:1.37 --target=app
kubectl cp POD:/path/file ./file

# change
kubectl diff -f app.yaml
kubectl apply -f app.yaml
kubectl scale deploy/web --replicas=5
kubectl set image deploy/web app=my-app:1.1
kubectl rollout status deploy/web
kubectl rollout undo deploy/web
kubectl rollout restart deploy/web

# write YAML for me
kubectl create deploy web --image=nginx:1.29-alpine --dry-run=client -o yaml > web.yaml

# exact values
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}'
kubectl get secret db -o jsonpath='{.data.password}' | base64 -d

# scripts
kubectl wait --for=condition=Available deploy/web --timeout=120s
kubectl auth can-i create pods -n shop

# delete
kubectl delete -f app.yaml
kubectl delete pod POD --now
```

## Which command when

| Question | Command |
|---|---|
| Is it running? | `get` |
| Why does it not start? | `describe`, `events` |
| Why did it crash? | `logs --previous` |
| What is in the container? | `exec`, or `debug` if there is no shell |
| Can I reach it from my laptop? | `port-forward` |
| What does this field mean? | `explain` |
| What will my change do? | `diff`, `--dry-run=server` |

## create, apply, replace, patch, edit

| Command | Object exists? | Use it for |
|---|---|---|
| `create` | Error | Quick test, writing YAML |
| `apply` | Updates the differences | Normal work, CI |
| `apply --server-side` | Updates, reports conflicts | Several writers, large objects |
| `replace` | Overwrites everything | Rare |
| `patch` | Changes some fields | Scripts |
| `edit` | Opens an editor | Emergency only |

## Delete: the three words

| Word | Meaning |
|---|---|
| **Grace period** | Time between SIGTERM and SIGKILL. Default 30 s |
| **Cascade** | What happens to the children: `background` (default), `foreground`, `orphan` |
| **Finalizer** | "Wait until this clean-up is done". The usual reason for *Terminating* forever |

## Traps to remember

- Check the **context** before every delete.
- `kubectl get all` does not show ConfigMaps, Secrets, Ingresses or PVCs.
- `logs deploy/x` reads one Pod. Use `-l` for all.
- `localhost:8080 was refused` means: no kubeconfig found.
- `kubectl diff` returns exit code 1 when something differs. That is not an error.
- `--force` removes the object, not always the process.
- `apply` does not delete objects whose file you removed.
- Don't keep `replicas` in the file when an HPA controls it.

### One line to remember

**Look with `get`, ask why with `describe`, hear the app with `logs`, and change only through files and `apply`.**

## Practice questions

**1. What are the three parts of a kubeconfig, and what is a context?**

<details><summary>Answer</summary>

Clusters (address and CA), users (how to log in) and contexts. A context joins one cluster, one user and a default namespace under a name. `current-context` is the one in use.

</details>

**2. A Pod has 6 restarts, and `kubectl logs` shows only two normal lines. What do you do?**

<details><summary>Answer</summary>

Run `kubectl logs POD --previous` to read the container that crashed. Then `kubectl describe pod POD` and look at "Last State": the reason and exit code (for example OOMKilled, 137).

</details>

**3. The image has no shell. How do you test the network from inside the Pod?**

<details><summary>Answer</summary>

`kubectl debug POD -it --image=busybox:1.37 --target=app`. The ephemeral container shares the Pod's network, so `localhost` and DNS are the same as for the app.

</details>

**4. You run `kubectl delete pod web-abc` and it comes back. Why?**

<details><summary>Answer</summary>

It belongs to a ReplicaSet of a Deployment, which keeps the number of replicas. Delete the Deployment or scale it to 0.

</details>

**5. A namespace is `Terminating` for an hour. What are your steps?**

<details><summary>Answer</summary>

Read the conditions in its status; they say what is left. List the remaining objects and their finalizers. Find out which controller should remove the finalizer and repair it (often an operator was uninstalled too early). Only as a last step remove the finalizer by hand, after cleaning up the outside resources.

</details>

**6. Explain the three-way merge of `kubectl apply`.**

<details><summary>Answer</summary>

It compares the new file, the last applied file (stored in an annotation) and the live object. A field that was in the last file but is not in the new one is deleted. A field that only the live object has belongs to someone else and stays.

</details>

**7. What does server-side apply add?**

<details><summary>Answer</summary>

The API server merges and tracks the owner of each field in `managedFields`. When another manager owns a field with another value, you get a conflict instead of a silent overwrite. `--force-conflicts` takes the field over.

</details>

**8. How do you create a Secret in a script that may run many times?**

<details><summary>Answer</summary>

`kubectl create secret generic … --dry-run=client -o yaml | kubectl apply -f -`. `create` builds the YAML, `apply` creates or updates it.

</details>

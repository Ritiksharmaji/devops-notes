# Load balancing and configuration — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [LoadBalancer Service](01-loadbalancer-service.md) | A public address for one Service; a controller must create it |
| 2 | [ConfigMaps](02-configmaps.md) | Settings outside the image, as keys and text values |
| 3 | [Creating ConfigMaps](03-creating-configmaps.md) | From literals, files, folders, env files or YAML |
| 4 | [As environment variables](04-configmap-as-environment-variables.md) | Simple, but fixed until the pod restarts |
| 5 | [As files](05-configmap-as-files.md) | One file per key; updated by itself, except with `subPath` |
| 6 | [Resource model and YAML](06-resource-model-and-yaml.md) | apiVersion, kind, metadata, spec, status; and Kustomize |

## Cheat sheet

```bash
# no-run  (templates)
kubectl expose deployment web --type=LoadBalancer --port=80
kubectl get svc web -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
kubectl describe svc web                                       # events: why pending?

kubectl create configmap c --from-literal=KEY=value
kubectl create configmap c --from-file=nginx.conf              # key = file name
kubectl create configmap c --from-file=other-name=nginx.conf
kubectl create configmap c --from-file=conf/                   # all files of the folder
kubectl create configmap c --from-env-file=app.env             # one key per line
kubectl create configmap c --from-file=conf/ --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart deployment/app

kubectl explain deployment.spec
kubectl api-resources
kubectl create deployment web --image=nginx:1.29-alpine --dry-run=client -o yaml
kubectl apply --dry-run=server -f app.yaml
kubectl diff -f app.yaml
kubectl kustomize overlays/prod
kubectl apply -k overlays/prod
```

## LoadBalancer or Ingress / Gateway

| | LoadBalancer Service | Ingress / Gateway |
|---|---|---|
| Layer | TCP/UDP | HTTP: host, path, TLS |
| Entry points | One per Service, one bill each | One for many apps |
| Use it for | Non-HTTP, or the entry of the gateway itself | Websites and APIs |

## Who creates the load balancer?

| Cluster | Answer |
|---|---|
| Cloud | The provider's controller |
| k3s | Built-in ServiceLB |
| minikube | `minikube tunnel` |
| kind | cloud-provider-kind |
| Own servers | MetalLB |

## Env or files

| | Env | File in a volume | `subPath` file |
|---|---|---|---|
| New value without restart | No | **Yes**, after a delay | No |
| Hides the image's folder | – | **Yes** | No |
| Best for | Short values | Config files | One file among others |

## Anatomy of an object

```yaml
apiVersion: v1             # group/version
kind: Service              # type
metadata:                  # name, namespace, labels, annotations
  name: web
spec:                      # what you WANT (you write it)
  selector: {app: web}
  ports: [{port: 80}]
# status:                  # what IS (the system writes it)
```

## Traps to remember

- `EXTERNAL-IP <pending>` = no controller answers.
- `externalTrafficPolicy: Local` keeps the client IP; `Cluster` hides it.
- Delete LoadBalancer Services **before** the cluster, or you may keep paying.
- `--from-file=app.env` gives **one** key; `--from-env-file=app.env` gives one per line, and keeps quotes.
- `--from-file=DIR/` ignores sub-folders.
- ConfigMap values are text: `"50"`, `"true"`.
- The env variable `"false"` is truthy in JavaScript.
- A changed ConfigMap does not restart pods. Kustomize's hash names do.
- `immutable: true` can't be undone.
- `memory: 512m` is not `512Mi`.
- `kubectl create` fails if the object exists; `apply` doesn't.

### One line to remember

**Same image everywhere, settings from outside, all YAML in Git, and one public door for many apps.**

## Practice questions

**1. A LoadBalancer Service stays `<pending>` on your local cluster. Why? How do you still test the app?**

<details><summary>Answer</summary>

Kubernetes has no load balancer of its own, and no controller is there to create one. Use `minikube tunnel`, cloud-provider-kind or MetalLB. For a quick test, use the node port or `kubectl port-forward`.

</details>

**2. You have 12 HTTP services. Why not 12 LoadBalancers?**

<details><summary>Answer</summary>

Each one is usually a separate, paid load balancer with its own address, and it can't route by host or path or share certificates. Use ClusterIP Services behind one Ingress or Gateway.

</details>

**3. What does the app see as client IP with `Cluster` and with `Local`?**

<details><summary>Answer</summary>

With `Cluster` (default), the address of a node, because the source is rewritten. With `Local`, the real client IP, because traffic goes only to pods on the node that received it. The price is a less even load. (A load balancer in proxy mode can still hide the client.)

</details>

**4. You changed a ConfigMap. Which pods see the change?**

<details><summary>Answer</summary>

Pods that mount it as a normal volume get the new files after a short delay, but the app must read them again. Env variables and `subPath` mounts need a pod restart.

</details>

**5. How do you make every config change start a rollout?**

<details><summary>Answer</summary>

Give each version a new name, for example with Kustomize's `configMapGenerator`, which adds a content hash. Or put a checksum of the config into an annotation of the pod template (common in Helm).

</details>

**6. You mounted a ConfigMap on `/etc/nginx` and nginx does not start. What happened?**

<details><summary>Answer</summary>

The volume hides all files of the image in that folder, including `mime.types` and `nginx.conf`. Mount on `/etc/nginx/conf.d`, or mount one file with `subPath`.

</details>

**7. What is the difference between `spec` and `status`?**

<details><summary>Answer</summary>

`spec` is the state you want, and you write it. `status` is the state that was observed, and the system writes it. Controllers work until both agree.

</details>

**8. How do you find YAML mistakes before they reach the cluster?**

<details><summary>Answer</summary>

`kubectl apply --dry-run=server` checks fields, types and admission rules without saving. `kubectl diff` shows the changes. In CI without a cluster, check against the schema, for example with kubeconform.

</details>

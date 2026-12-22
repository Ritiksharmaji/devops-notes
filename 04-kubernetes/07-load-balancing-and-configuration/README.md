# Load balancing and configuration

GeeksforGeeks Kubernetes tutorial — section 07. Notes are in my own words.

This section starts with the LoadBalancer Service, the simplest way to give one app a public address. Then it covers ConfigMaps: how to create them, how to give them to pods as variables or files, and what happens when they change. It ends with the common shape of all Kubernetes objects, typical YAML mistakes, and Kustomize for several environments.

## Topics

- [x] LoadBalancer Service → [`01-loadbalancer-service.md`](01-loadbalancer-service.md)
- [x] ConfigMaps → [`02-configmaps.md`](02-configmaps.md)
- [x] Creating ConfigMaps from files, YAML and directories → [`03-creating-configmaps.md`](03-creating-configmaps.md)
- [x] Injecting a ConfigMap as environment variables → [`04-configmap-as-environment-variables.md`](04-configmap-as-environment-variables.md)
- [x] Injecting a ConfigMap as files → [`05-configmap-as-files.md`](05-configmap-as-files.md)
- [x] Kubernetes resource model and YAML → [`06-resource-model-and-yaml.md`](06-resource-model-and-yaml.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

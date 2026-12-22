# Kubernetes interview questions (my addition)

> Part of **Projects and practice** (GeeksforGeeks Kubernetes tutorial, section 9). Notes are in my own words.

35 questions over all nine sections. Say your answer aloud first, then open it. A good answer has three parts: **the definition, the reason, and one example from your own work.**

## Basics and architecture

<details><summary>1. What is Kubernetes, and which problem does it solve?</summary>

It is a container orchestrator. You describe the desired state ("3 copies of this image behind one name"), and it keeps a group of machines in that state: it chooses nodes, restarts and replaces containers, scales, updates without downtime and gives stable names. Docker alone does this only for one host and mostly by hand.
</details>

<details><summary>2. Name the control plane components and their jobs.</summary>

**kube-apiserver**: the only entry point; checks and stores objects. **etcd**: the database with all state. **kube-scheduler**: chooses a node for new Pods. **kube-controller-manager**: runs the control loops. In a cloud also the **cloud-controller-manager**, for load balancers and nodes.
</details>

<details><summary>3. What runs on every node?</summary>

The **kubelet** (starts Pods, runs probes, reports), a **container runtime** (containerd or CRI-O), usually **kube-proxy** (Service rules), and a **CNI** plugin for Pod networking.
</details>

<details><summary>4. What happens after `kubectl apply` of a Deployment?</summary>

kubectl sends it to the API server, which does authentication, authorization and admission, and saves it in etcd. The Deployment controller creates a ReplicaSet, which creates Pods. The scheduler writes a node into each Pod. The kubelet there mounts volumes, sets up the network, pulls the image, and starts the containers through the runtime. When the readiness probe passes, the Pod is added to the EndpointSlice and gets traffic.
</details>

<details><summary>5. Did Kubernetes drop Docker?</summary>

It removed **dockershim**, the built-in support for Docker Engine as a runtime, in v1.24. Nodes use containerd or CRI-O. Images built with Docker still run, because they follow the OCI standard.
</details>

<details><summary>6. When would you not use Kubernetes?</summary>

For one or a few small services, or a team without time for operations. Compose, a PaaS, or a managed container service (ECS, Cloud Run) costs less effort. I would move when there are many services, several teams, or real scaling needs.
</details>

## Objects

<details><summary>7. What is a Pod, and why not just a container?</summary>

A Pod is the smallest unit: one or more containers on the same node that share an IP, `localhost` and volumes. It allows helper containers next to the app (a sidecar for logs or a proxy). Pods are disposable: a replaced Pod is a new one with a new IP.
</details>

<details><summary>8. Pod, ReplicaSet, Deployment: how do they relate?</summary>

A ReplicaSet keeps N equal Pods. A Deployment manages ReplicaSets: each new version gets a new ReplicaSet, which grows while the old one shrinks. That gives rolling updates and rollback. You work only with the Deployment. (The older ReplicationController is legacy.)
</details>

<details><summary>9. Deployment, StatefulSet, DaemonSet, Job: which one when?</summary>

**Deployment**: stateless apps. **StatefulSet**: each Pod needs a fixed name and its own disk (databases, Kafka). **DaemonSet**: one Pod on every node (log collector, network agent). **Job / CronJob**: work that ends, once or on a schedule.
</details>

<details><summary>10. Labels, selectors and annotations?</summary>

Labels are key-value pairs for **choosing** objects. Services, Deployments and NetworkPolicies find Pods with label selectors. Annotations hold extra information for tools and people, and can't be used in selectors.
</details>

<details><summary>11. Init container or sidecar?</summary>

An init container runs **before** the app and must finish, for example a migration or waiting for something. A sidecar runs **beside** the app. A native sidecar is an init container with `restartPolicy: Always`: it starts before the app and stops after it. It is stable since v1.33.
</details>

<details><summary>12. What is a namespace? Is it a security border?</summary>

It groups objects: names are unique per namespace, and RBAC, quotas and network policies can be set for it. By itself it is **not** a strong border: without a NetworkPolicy, Pods in different namespaces can talk to each other, and they share the nodes.
</details>

## Scheduling

<details><summary>13. How does the scheduler choose a node?</summary>

First **filter**: nodes without enough free requests, with taints the Pod does not tolerate, or that don't match affinity are removed. Then **score** the rest, and take the best. It uses **requests**, not real use.
</details>

<details><summary>14. Taints and tolerations against node affinity?</summary>

A **taint** on a node pushes Pods away, except those with a matching **toleration**. **Affinity** on a Pod pulls it to certain nodes. A toleration only allows; it does not attract. For nodes reserved for one team or for GPUs you need both.
</details>

<details><summary>15. Requests and limits: what is the difference?</summary>

A **request** is reserved and used for scheduling. A **limit** is the maximum. Over the memory limit the container is OOM-killed; over the CPU limit it is slowed down. Together they also decide the QoS class (Guaranteed, Burstable, BestEffort), which matters for who is evicted first.
</details>

## Services and networking

<details><summary>16. Why do we need a Service?</summary>

Pod IPs change with every replacement. A Service gives a stable name and virtual IP and spreads the connections over all Ready Pods that match its selector.
</details>

<details><summary>17. ClusterIP, NodePort, LoadBalancer, headless?</summary>

**ClusterIP** (default): inside the cluster only. **NodePort**: also a port (30000–32767) on every node. **LoadBalancer**: also an external load balancer from the cloud. **Headless** (`clusterIP: None`): no virtual IP, DNS returns the Pod IPs; used with StatefulSets.
</details>

<details><summary>18. How does Service DNS work?</summary>

CoreDNS answers `service.namespace.svc.cluster.local`. In the same namespace the short name `api` is enough; from another one use `api.shop`.
</details>

<details><summary>19. What is Ingress, and what is Gateway API?</summary>

Both route HTTP from outside to Services by host and path, usually with TLS, and both need a **controller**. Ingress is stable but frozen. **Gateway API** is the recommended successor: it splits roles (platform team owns the `Gateway`, app teams own `HTTPRoute`) and can do more, such as traffic weights. The popular controller ingress-nginx was retired in March 2026.
</details>

<details><summary>20. What does a NetworkPolicy do?</summary>

By default all Pods can talk to all Pods. When a policy selects a Pod, only the listed traffic is allowed in the given direction. It works only if the network plugin enforces it (Calico and Cilium do). A common start is "deny all", then allow what is needed, and don't forget DNS for outgoing traffic.
</details>

## Storage, configuration, security

<details><summary>21. PV, PVC and StorageClass?</summary>

A **PVC** is a request: "10 GB, read-write once". A **PV** is the real storage. A **StorageClass** tells how to create PVs automatically. The app only knows the PVC, so the same YAML works on different clouds.
</details>

<details><summary>22. What does ReadWriteOnce mean exactly?</summary>

One **node** can mount the volume for writing, so several Pods on that node could use it. For one single Pod there is `ReadWriteOncePod`. For many nodes you need `ReadWriteMany` and storage that supports it, such as NFS or EFS.
</details>

<details><summary>23. ConfigMap against Secret. Are Secrets encrypted?</summary>

Both hold key-value data. Secrets are for sensitive values. They are only **base64 encoded**, and by default stored **unencrypted** in etcd. So: turn on encryption at rest, limit access with RBAC, keep them out of Git, or use an external store (Vault, AWS Secrets Manager).
</details>

<details><summary>24. You changed a ConfigMap, but the app shows the old value. Why?</summary>

Environment variables are read only at container start, and `subPath` mounts are never updated. Normal volume mounts are updated after a short time, but the app must read the file again. Usual fix: `kubectl rollout restart`, or a hash of the config in the Pod template, so that each change starts a rollout.
</details>

<details><summary>25. Explain RBAC and ServiceAccounts.</summary>

A **ServiceAccount** is the identity of a Pod. A **Role** lists allowed verbs on resources in a namespace (**ClusterRole**: cluster-wide), and a **RoleBinding** gives it to a user or ServiceAccount. Tokens are now short-lived and mounted automatically; since v1.24 no permanent token Secret is created. Give each app its own account with the smallest rights.
</details>

<details><summary>26. How do you make a Pod more secure?</summary>

`runAsNonRoot`, `allowPrivilegeEscalation: false`, drop all capabilities, read-only root filesystem, seccomp `RuntimeDefault`. Enforce it with **Pod Security Admission** labels on the namespace (`baseline` or `restricted`). PodSecurityPolicy, its old form, was removed in v1.25. Also: scan images, and add NetworkPolicies.
</details>

## Running applications

<details><summary>27. Liveness, readiness and startup probe?</summary>

**Readiness** fails: no traffic, no restart. **Liveness** fails: the container is restarted. **Startup** holds the other two back until a slow app is up. Don't check the database in the liveness probe, or one database problem restarts everything.
</details>

<details><summary>28. How does a rolling update work, and how do you get zero downtime?</summary>

New Pods are added and old ones removed step by step, controlled by `maxSurge` and `maxUnavailable` (25 % each by default). For zero downtime: at least 2 replicas, a real readiness probe, `maxUnavailable: 0`, handling of SIGTERM, and a short `preStop` sleep so that the Pod leaves the Service before it stops.
</details>

<details><summary>29. Rolling, recreate, blue-green, canary?</summary>

**Rolling**: default, gradual. **Recreate**: stop all, then start; has downtime, but never two versions together. **Blue-green**: two full environments, switch the Service; fast rollback, double cost. **Canary**: a small part of the users gets the new version first; needs traffic weights (Gateway API, service mesh) or tools such as Argo Rollouts.
</details>

<details><summary>30. How does the HorizontalPodAutoscaler work?</summary>

It reads metrics about every 15 seconds and calculates `desired = ceil(current replicas × current value / target value)`. For CPU it needs metrics-server and CPU **requests**. Scaling down waits 5 minutes by default, to avoid jumping. When no node has space, a node autoscaler (Cluster Autoscaler, Karpenter) must add nodes.
</details>

<details><summary>31. What is Helm, and what is Kustomize?</summary>

**Helm** is a package manager: charts with templates, values, versions, and upgrade or rollback of a release. **Kustomize** (built into kubectl, `-k`) has no templates: a base and patches per environment. Helm for third-party software, Kustomize for simple differences of your own apps; many teams use both.
</details>

## kubectl and troubleshooting

<details><summary>32. `kubectl create` or `kubectl apply`?</summary>

`create` makes an object once and fails if it exists. `apply` makes the cluster match a file and can be repeated, so it fits Git and CI. Server-side apply also tracks who owns each field and reports conflicts.
</details>

<details><summary>33. A Pod is in CrashLoopBackOff. What do you do?</summary>

`kubectl describe pod` for the last state and exit code, then `kubectl logs --previous`. Exit 1: app or config error. 137 with OOMKilled: memory limit or leak. "Liveness probe failed": probe too strict, or slow start. If there are no logs, start a copy with a shell through `kubectl debug --copy-to`.
</details>

<details><summary>34. The app runs, but users get 502 or 503 errors. How do you find it?</summary>

From inside to outside: does the app answer on `localhost` in the Pod? Is the Pod Ready? Does the EndpointSlice have addresses (selector, labels)? Is `targetPort` right? Does a NetworkPolicy block? Then the Ingress or Gateway: host, class, backend port, controller logs. If errors come only during deploys, look at the readiness probe and at graceful shutdown.
</details>

<details><summary>35. A node goes down at night. What happens, and what should you have prepared?</summary>

The kubelet stops reporting and the node becomes NotReady. Its Pods are taken out of the Services, and after about 5 minutes they are evicted, and controllers create new ones elsewhere. Prepare: several replicas, spread over nodes and zones (`topologySpreadConstraints`), enough free capacity or a node autoscaler, and PodDisruptionBudgets for planned work. A bare Pod would simply be gone.
</details>

---

← [Troubleshooting guide](04-troubleshooting-guide.md) | [Section overview](README.md) · [Quick view](notes.md)

# Kubernetes

Full Kubernetes notes in my own words, in the order of the [GeeksforGeeks Kubernetes tutorial](https://www.geeksforgeeks.org/devops/kubernetes-tutorial/), written for Kubernetes v1.38.

> **How far these are tested:** every manifest for a built-in Kubernetes object was checked against the official v1.38 API schema, and shell blocks for syntax. The commands have **not** been run on a real cluster yet, so outputs are examples.

Short on time? Read [`notes.md`](notes.md), the whole of Kubernetes on one page.

| # | Section | What you learn | Quick view |
|---|---|---|---|
| 01 | [Kubernetes basics](01-basics/README.md) | What Kubernetes is, its parts, and how to get a cluster | [notes](01-basics/notes.md) |
| 02 | [Kubernetes objects](02-objects/README.md) | Pods, Deployments, Jobs and the other objects | [notes](02-objects/notes.md) |
| 03 | [Scheduling](03-scheduling/README.md) | Decide which node a Pod runs on | [notes](03-scheduling/notes.md) |
| 04 | [Services and networking](04-services-and-networking/README.md) | Give Pods a stable name and open them to the outside | [notes](04-services-and-networking/notes.md) |
| 05 | [Storage and security](05-storage-and-security/README.md) | Keep data, protect passwords, limit rights | [notes](05-storage-and-security/notes.md) |
| 06 | [kubectl](06-kubectl/README.md) | Work with a cluster from the terminal | [notes](06-kubectl/notes.md) |
| 07 | [Load balancing and configuration](07-load-balancing-and-configuration/README.md) | Public addresses, ConfigMaps and writing YAML | [notes](07-load-balancing-and-configuration/notes.md) |
| 08 | [Advanced Kubernetes](08-advanced/README.md) | Probes, StatefulSets, autoscaling, release strategies, Helm | [notes](08-advanced/notes.md) |
| 09 | [Projects and practice](09-projects-and-practice/README.md) | Full projects, troubleshooting and 35 interview questions | [notes](09-projects-and-practice/notes.md) |

## All topics

### 01. Kubernetes basics

- [Introduction to Kubernetes and container orchestration](01-basics/01-introduction-to-kubernetes.md)
- [Physical servers vs virtual machines vs containers](01-basics/02-servers-vms-containers.md)
- [Architecture](01-basics/03-kubernetes-architecture.md)
- [Installation methods](01-basics/04-installation-methods.md)
- [Local cluster with minikube and kind](01-basics/05-local-cluster-minikube-kind.md)
- [Installation on Ubuntu with kubeadm](01-basics/06-install-on-ubuntu-kubeadm.md)

### 02. Kubernetes objects

- [Containers in Kubernetes](02-objects/01-containers-in-kubernetes.md)
- [Images](02-objects/02-images.md)
- [Pods](02-objects/03-pods.md)
- [Running a command in a Pod's containers](02-objects/04-run-a-command.md)
- [Multiple containers in a Pod](02-objects/05-multiple-containers-in-a-pod.md)
- [Namespaces](02-objects/06-namespaces.md)
- [Nodes](02-objects/07-nodes.md)
- [Labels and selectors](02-objects/08-labels-and-selectors.md)
- [ReplicaSet](02-objects/09-replicaset.md)
- [ReplicationController (legacy) and how it differs from ReplicaSet](02-objects/10-replicationcontroller.md)
- [Deployments](02-objects/11-deployments.md)
- [Jobs and CronJobs](02-objects/12-jobs-and-cronjobs.md)
- [DaemonSets (my addition)](02-objects/13-daemonsets.md)

### 03. Scheduling

- [The scheduler and manual scheduling](03-scheduling/01-manual-scheduling.md)
- [Taints and tolerations](03-scheduling/02-taints-and-tolerations.md)
- [Node affinity](03-scheduling/03-node-affinity.md)
- [Pod affinity and anti-affinity (my addition)](03-scheduling/04-pod-affinity.md)
- [Topology spread constraints (my addition)](03-scheduling/05-topology-spread.md)
- [Priority classes and preemption (my addition)](03-scheduling/06-priority-classes.md)

### 04. Services and networking

- [Services](04-services-and-networking/01-services.md)
- [NodePort Service](04-services-and-networking/02-nodeport-service.md)
- [ClusterIP vs NodePort](04-services-and-networking/03-clusterip-vs-nodeport.md)
- [Service DNS](04-services-and-networking/04-service-dns.md)
- [Network policies](04-services-and-networking/05-network-policies.md)
- [Ingress and Gateway API (my addition)](04-services-and-networking/06-ingress-and-gateway-api.md)

### 05. Storage and security

- [Volumes](05-storage-and-security/01-volumes.md)
- [PersistentVolumes, claims and StorageClasses (my addition)](05-storage-and-security/02-persistent-volumes-and-storage-classes.md)
- [Secrets](05-storage-and-security/03-secrets.md)
- [Working with Secrets](05-storage-and-security/04-working-with-secrets.md)
- [RBAC and ServiceAccounts (my addition)](05-storage-and-security/05-rbac-and-service-accounts.md)
- [Pod security (my addition)](05-storage-and-security/06-pod-security.md)

### 06. kubectl

- [What is kubectl?](06-kubectl/01-what-is-kubectl.md)
- [kubectl commands guide](06-kubectl/02-kubectl-commands.md)
- [kubectl delete](06-kubectl/03-kubectl-delete.md)
- [kubectl create and kubectl apply](06-kubectl/04-create-vs-apply.md)

### 07. Load balancing and configuration

- [LoadBalancer Service](07-load-balancing-and-configuration/01-loadbalancer-service.md)
- [ConfigMaps](07-load-balancing-and-configuration/02-configmaps.md)
- [Creating ConfigMaps from files, YAML and directories](07-load-balancing-and-configuration/03-creating-configmaps.md)
- [Injecting a ConfigMap as environment variables](07-load-balancing-and-configuration/04-configmap-as-environment-variables.md)
- [Injecting a ConfigMap as files](07-load-balancing-and-configuration/05-configmap-as-files.md)
- [Kubernetes resource model and YAML](07-load-balancing-and-configuration/06-resource-model-and-yaml.md)

### 08. Advanced Kubernetes

- [The Kubernetes API](08-advanced/01-kubernetes-api.md)
- [Deployment strategies](08-advanced/02-deployment-strategies.md)
- [Static Pods](08-advanced/03-static-pods.md)
- [Container patterns](08-advanced/04-container-patterns.md)
- [Probes: startup, liveness, readiness](08-advanced/05-probes.md)
- [StatefulSets](08-advanced/06-statefulsets.md)
- [CPU and memory management](08-advanced/07-cpu-and-memory.md)
- [Autoscaling (my addition)](08-advanced/08-autoscaling.md)
- [Graceful shutdown and PodDisruptionBudgets (my addition)](08-advanced/09-graceful-shutdown-and-pdb.md)
- [Helm basics (my addition)](08-advanced/10-helm-basics.md)

### 09. Projects and practice

- [Deploying an application, full project](09-projects-and-practice/01-full-project.md)
- [Private Git server with Gitea (local and AKS)](09-projects-and-practice/02-gitea-private-git-server.md)
- [Remote debugging a Java application](09-projects-and-practice/03-remote-debug-java.md)
- [Troubleshooting guide (my addition)](09-projects-and-practice/04-troubleshooting-guide.md)
- [Interview questions (my addition)](09-projects-and-practice/05-interview-questions.md)

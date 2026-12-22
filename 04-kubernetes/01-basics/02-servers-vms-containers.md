# Physical servers vs virtual machines vs containers

> Part of **Kubernetes basics** (GeeksforGeeks Kubernetes tutorial, section 1). Notes are in my own words.

Three ways to run software. Each one fixed a problem of the one before. Kubernetes comes after the third.

```text
 physical server          virtual machines              containers
+----------------+   +--------+ +--------+   +-----+ +-----+ +-----+ +-----+
| app  app  app  |   | app    | | app    |   | app | | app | | app | | app |
| libraries      |   | libs   | | libs   |   | libs| | libs| | libs| | libs|
|                |   | OS     | | OS     |   +-----+ +-----+ +-----+ +-----+
| OS + kernel    |   | kernel | | kernel |   | container runtime            |
+----------------+   +--------+ +--------+   +------------------------------+
| hardware       |   | hypervisor        |   | one OS + kernel              |
+----------------+   +-------------------+   +------------------------------+
                     | hardware          |   | hardware, or a VM            |
                     +-------------------+   +------------------------------+
```

## 1. Physical servers

The apps run directly on the machine's operating system.

- **Good:** full speed, direct access to hardware.
- **Bad:** apps fight for memory and CPU. They need different versions of the same library. Buying a server takes days or weeks. If you give each app its own server, most of the hardware does nothing.

## 2. Virtual machines

A **hypervisor** (KVM, Hyper-V, VMware) splits one machine into several virtual ones. Each VM has **its own kernel and operating system**.

- **Good:** strong isolation, different operating systems on one machine, a new server in minutes. Cloud servers such as EC2 are normally VMs.
- **Bad:** every VM carries a full OS. It costs gigabytes of disk, memory, boot time, and patching.

## 3. Containers

A container is **a normal process** on the host, with its own view of files, network and processes. The kernel is **shared**. Linux namespaces give the separate view, and cgroups set the limits.

- **Good:** small, starts fast, the same image on the laptop and in production, many per machine.
- **Bad:** weaker isolation, because a kernel bug affects all containers. Linux containers need a Linux kernel (Docker Desktop runs a hidden VM for that).

## Comparison

| | Physical | VM | Container |
|---|---|---|---|
| Isolation | None between apps | Strong (own kernel) | Process level (shared kernel) |
| Start time | Minutes | Usually tens of seconds or more | Usually about a second, plus the app's own start |
| Size | – | Gigabytes | Often tens to hundreds of MB |
| Apps per machine | Few | Some | Many |
| Different OS per app | No | Yes | No, only a different Linux distribution |
| Unit of delivery | Install guide | VM image | Container image |
| Typical manager | A person | Cloud provider, VMware | **Kubernetes**, ECS, Compose |

## They work together

It is not "containers instead of VMs". A normal cloud setup is:

```text
physical server  ->  VM (EC2 instance = Kubernetes node)  ->  Pod  ->  container
     cloud's job          you or the managed service           Kubernetes
```

VMs separate **customers and nodes**; containers separate **apps**.

## Why this leads to Kubernetes

Containers made it cheap to run hundreds of small processes. Then new questions appear: on which machine should each run, who restarts it, how do they find each other? That is orchestration.

## See the shared kernel

Containers in different Pods, with different distributions, show the same kernel when they run on the same node:

```bash
kubectl create namespace kernel
kubectl run alpine -n kernel --image=alpine:3.22 --restart=Never --command -- uname -r
kubectl run debian -n kernel --image=debian:13-slim --restart=Never --command -- uname -r
kubectl wait -n kernel --for=jsonpath='{.status.phase}'=Succeeded pod/alpine pod/debian --timeout=120s
kubectl logs -n kernel alpine
kubectl logs -n kernel debian
kubectl get nodes -o custom-columns=NODE:.metadata.name,KERNEL:.status.nodeInfo.kernelVersion
```

On a one-node cluster all three lines show the same kernel version. Two VMs could show two different ones.

## When you need more isolation

Running code you don't trust (for example, code from customers) in normal containers is risky. Options: separate VMs or nodes, or a sandboxed runtime such as **gVisor** or **Kata Containers** (each Pod gets its own small VM). Kubernetes selects such a runtime with a `RuntimeClass`.

## Common mistakes

- Treating a container like a small VM: logging in, installing packages, keeping data inside. When the Pod is replaced, all of it is gone.
- Thinking a container is a security border as strong as a VM.
- Running containers without memory limits. One leak can then hurt every app on the node.

## Clean up

```bash
kubectl delete namespace kernel
```

---

← [Introduction to Kubernetes](01-introduction-to-kubernetes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Kubernetes architecture](03-kubernetes-architecture.md) →

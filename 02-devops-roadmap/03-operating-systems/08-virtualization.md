# Virtualization

> Part of **Operating systems** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What it is

**Virtualization** puts a software layer between a resource and its users. One physical thing can look like many, or many can look like one. The whole cloud is built on it: an EC2 instance is a piece of a big server.

Before it, each application had its own server, mostly idle. With it you get better use of hardware, separation, new machines in a minute, snapshots, and an API for all of this.

## Server virtualization

A **hypervisor** shares the hardware between **virtual machines** (VMs). Each VM has virtual hardware and a **full OS with its own kernel**.

| | Type 1 (bare metal) | Type 2 (hosted) |
|---|---|---|
| Runs on | The hardware directly | A normal OS, as a program |
| Examples | VMware ESXi, Microsoft Hyper-V, Xen, KVM | VirtualBox, VMware Workstation, Parallels |
| Speed | Close to the real hardware | A bit less |
| Used for | Data centres, clouds | Laptops, tests |

**KVM** is part of the Linux kernel: it turns Linux itself into a hypervisor. That is why some books call it type 1 and others type 2. AWS Nitro uses KVM technology.

CPUs help with special instructions (Intel VT-x, AMD-V). Without them virtualization is slow.

Older words:

- **Full virtualization**: the guest OS does not know that it is virtual.
- **Paravirtualization**: the guest uses special drivers (**virtio**) and talks to the hypervisor directly. Faster for disk and network, and normal today.
- **Live migration**: move a running VM to another host.

Where am I?

```bash
systemd-detect-virt || true
```

```text
docker
```

This ran in a container. On a VM it prints `kvm`, `amazon`, `microsoft` or similar, and `none` on real hardware.

## VMs and containers

A **container** is not a small VM. It is a normal process that the **host kernel** isolates with:

- **namespaces**: what it can *see* (own processes, network, files, host name);
- **cgroups**: how much it can *use* (CPU, memory);
- its own files, from the image.

```text
     VMs                              containers
 app   | app                         app | app | app
 libs  | libs                        libs| libs| libs
 kernel| kernel                      -----------------
 --------------                      container runtime
 hypervisor                          one host kernel
 hardware                            hardware (or a VM)
```

You can make a namespace without Docker, on any Linux server. This gives a shell its own host name and its own process list:

```bash
# no-run  (creating namespaces is blocked inside my test container)
sudo unshare --uts --pid --fork --mount-proc bash
hostname tiny-box     # changes the name only in here
ps -e                 # shows only bash and ps
exit
hostname              # the old name
```

The same with files, limits and a network on top is what Docker does for you; see [Docker](../../03-docker/README.md).

| | VM | Container |
|---|---|---|
| Kernel | Own | Shared with the host |
| Start | Tens of seconds | Under a second to a few seconds |
| Size | GB | MB |
| Isolation | **Strong** | Good, but one kernel for all |
| Other OS | Yes, Windows on Linux | No: Linux containers need a Linux kernel |
| Good for | Different systems, customers that must not touch each other | Many copies of your own services |

In practice you use **both**: containers on VMs. Docker Desktop on a Mac runs a small Linux VM. **MicroVMs** (Firecracker, used by AWS Lambda and Fargate) sit in between: a very small VM with its own kernel, for each function or task.

## Network virtualization

Networks made by software on top of the real cables.

| Example | What it does |
|---|---|
| **VLAN** | Splits one switch into separate networks |
| **VPC** in a cloud | Your private network, with subnets, routes and firewalls, made by an API |
| **Overlay (VXLAN)** | Puts packets in packets, so containers on different hosts look like one network. Docker Swarm and many Kubernetes networks use it |
| **Virtual bridge, veth pair** | The switch and cable between containers on one host |
| **VPN** | A private network through the internet |

Two words for interviews: **SDN** (software-defined networking) separates the *decision* where packets go from the devices that move them. **NFV** (network functions virtualization) runs routers, firewalls and load balancers as software instead of special boxes.

## Storage virtualization

Many disks look like one pool, and you cut volumes from it.

| Level | Example |
|---|---|
| In one server | **RAID** (disks work together, some levels survive a broken disk), **LVM** |
| Block over the network | SAN, AWS **EBS**: looks like a local disk |
| Files over the network | NAS, NFS, AWS **EFS** |
| Objects | AWS **S3**: not a disk, but an API with keys |

```bash
# no-run  (LVM: two disks become one pool, needs real disks)
sudo pvcreate /dev/sdb /dev/sdc
sudo vgcreate pool /dev/sdb /dev/sdc
sudo lvcreate -n data -L 100G pool
sudo mkfs.ext4 /dev/pool/data
sudo lvextend -r -L +20G /dev/pool/data      # grow it later, with the file system
```

RAID is **not a backup**. A deleted file is deleted on all disks.

## Desktop virtualization

The desktop runs in a data centre; the person sees only a picture of it.

- **VDI**: each user gets a VM with a desktop.
- **Remote desktop / session host**: many users share one server.
- Products: Amazon WorkSpaces, Azure Virtual Desktop, Citrix.
- Good for: company data that must not be on laptops, many equal workplaces, contractors.

## Application virtualization

The app does not install itself into the OS in the normal way. It runs in its own bubble or is streamed from a server. Examples: Citrix Virtual Apps, Microsoft App-V (old), and on Linux **Flatpak** and **Snap**. The gain: two versions of an app next to each other, clean removal. The **Java virtual machine** is a related idea: one `.jar`, many systems.

## Data virtualization

One layer to **query data in many places without copying it first**. The user writes SQL; the layer collects from a database, files and an API. Examples: Trino, Amazon Athena federated queries, Denodo, PostgreSQL foreign data wrappers. Good for reports over many sources. Not good if you need speed on big data: then copy it to a data warehouse.

## All six in one table

| Type | What is made virtual | Cloud example |
|---|---|---|
| Server | A computer | EC2 |
| Network | Switches, routers, firewalls | VPC |
| Storage | Disks | EBS, S3 |
| Desktop | A workplace | WorkSpaces |
| Application | An installed program | WorkSpaces Applications (old name: AppStream 2.0) |
| Data | Access to many sources | Athena federated query |

**Virtualization is a technique; the cloud is a service** built with it: on demand, by API, paid by use.

## Problems to know

- **Noisy neighbour**: another VM on the host takes the CPU. You see `st` (steal) in `top`.
- **Overcommit**: the host promised more RAM or CPU than it has.
- **VM sprawl**: hundreds of forgotten VMs that cost money and get no updates.
- **One host fails**, all its VMs fail. Spread copies over hosts and zones.

## Common mistakes

- Treating a container like a VM: SSH into it, install by hand, keep data in it.
- Relying on containers alone to separate customers who don't trust each other. Use VMs or microVMs.
- Calling snapshots on the same storage a backup.

---
← [File systems, disks and disk scheduling](07-file-systems-and-disks.md) | [Section overview](README.md) · [Quick view](notes.md)

---
← [File systems, disks and disk scheduling](07-file-systems-and-disks.md) | [Section overview](README.md) · [Quick view](notes.md)

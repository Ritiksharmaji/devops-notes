# Operating system basics

> Part of **Operating systems** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What an operating system does

Your Node or Java app never touches the disk, the network card or the memory chips. It asks the **operating system** (OS), and the OS does it.

| Job of the OS | What you see on a server |
|---|---|
| Share the **CPU** between programs | `top`, load average |
| Give each program its own **memory** | `free`, the OOM killer |
| Turn disk blocks into **files** | `df`, `ls`, permissions |
| Talk to **devices** through drivers | `/dev`, `dmesg` |
| Connect programs to the **network** | `ip`, `ss` |
| Keep users and programs **apart** | users, `sudo`, containers |

Nearly all cloud servers and all Linux containers use the **Linux kernel**, so these notes use Linux.

## Kernel and distribution

- The **kernel** is the core program. It starts first and controls the hardware.
- A **distribution** (distro) is the kernel plus tools: a shell, a package manager, libraries, a service manager. Ubuntu, Debian, Red Hat Enterprise Linux (RHEL), Amazon Linux and Alpine are distros.

```bash
uname -sr                               # kernel name and version
grep PRETTY_NAME /etc/os-release        # distribution
uname -m                                # CPU type: x86_64 (Intel/AMD) or aarch64 (ARM)
```

```text
Linux 6.8.0-117-generic
PRETTY_NAME="Ubuntu 24.04.5 LTS"
aarch64
```

This ran in an Ubuntu **container**, so the file says Ubuntu, but the kernel belongs to the **host**. A container brings its own distro files and borrows the kernel. That is the main difference from a virtual machine; see [Virtualization](08-virtualization.md).

The CPU type matters in daily work: an image built on an ARM laptop does not run on an x86 server unless you build for both.

## User space and kernel space

The CPU has at least two modes:

```text
 user space     bash   node   nginx   postgres      (limited rights)
 ------------------------ system calls -------------------------
 kernel space   scheduler | memory | file systems | network | drivers   (all rights)
 ----------------------------------------------------------------
 hardware       CPU   RAM   disk   network card
```

- **User space**: normal programs. They can't touch hardware or the memory of other programs. A crash kills only that program.
- **Kernel space**: the kernel. A crash here stops the whole machine (**kernel panic**).

Even a program run by `root` is in user space. Root has more permissions, but it still has to ask the kernel.

## System calls

A **system call** (syscall) is the way to ask the kernel for something. `fs.readFile()` in Node and `Files.readString()` in Java end in the same few calls:

| Syscall | Asks the kernel to |
|---|---|
| `openat`, `read`, `write`, `close` | Work with files |
| `clone`, `execve`, `wait4` | Start programs and wait for them |
| `mmap`, `brk` | Give memory |
| `socket`, `connect`, `accept4` | Use the network |
| `kill` | Send a signal |

`strace` shows them. It is a great last step when an app fails and its log says nothing useful:

```bash
echo "hello" > note.txt
strace -e trace=openat,read,write cat note.txt 2>&1 >/dev/null | grep -A3 note.txt
```

```text
openat(AT_FDCWD, "note.txt", O_RDONLY)  = 3
read(3, "hello\n", 131072)              = 6
write(1, "hello\n", 6)                  = 6
read(3, "", 131072)                     = 0
```

Read it as: open the file, get number 3, read 6 bytes from 3, write 6 bytes to 1. These numbers are **file descriptors**: 0 = input, 1 = output, 2 = errors, 3 and up = files and sockets the program opened.

A typical use: an app says only "config error". `strace` shows which path it really looked for.

```bash
strace -e trace=openat cat /etc/myapp/config.yml 2>&1 | grep myapp || true
```

```text
openat(AT_FDCWD, "/etc/myapp/config.yml", O_RDONLY) = -1 ENOENT (No such file or directory)
cat: /etc/myapp/config.yml: No such file or directory
```

`ENOENT` = no such file, `EACCES` = permission denied, `EMFILE` = too many open files. The same names appear in Node errors, because they come from the kernel. `strace` makes a program much slower, so use it for a short time only in production.

## Everything looks like a file

Linux shows many things as files, also things that are not on a disk:

| Path | What it is |
|---|---|
| `/proc` | Live data about processes and the kernel |
| `/sys` | Devices and kernel settings, and **cgroups** (limits for containers) |
| `/dev` | Devices: `/dev/null`, `/dev/nvme0n1` |

```bash
cat /proc/loadavg                       # what uptime reads
grep -E 'MemTotal|MemAvailable' /proc/meminfo
cat /proc/sys/net/core/somaxconn        # a kernel setting
```

```text
0.17 0.14 0.09 7/206 55
MemTotal:        3999364 kB
MemAvailable:    3557864 kB
4096
```

Kernel settings under `/proc/sys` are changed with `sysctl`, and stay after a restart only if you put them in a file:

```bash
# no-run  (changes the machine)
sudo sysctl -w vm.swappiness=10
echo 'vm.swappiness = 10' | sudo tee /etc/sysctl.d/90-swappiness.conf
sudo sysctl --system
```

## What happens at boot

```text
power on -> firmware (UEFI) -> boot loader (GRUB) -> kernel -> systemd (process 1) -> services (ssh, nginx, your app)
```

If a server "does not come back" after a restart, find the step where it stopped. In a cloud, look at the **serial console** or system log of the instance: a wrong line in `/etc/fstab` is a common cause.

## Common mistakes

- Reading `/etc/os-release` in a container and thinking it shows the server's system. It shows the image.
- Building an ARM image on a Mac and getting `exec format error` on an x86 server.
- Changing a kernel setting with `sysctl -w` only. It is gone after the next restart.
- Thinking "Linux" means one system. `apt` exists on Ubuntu, `dnf` on RHEL, `apk` on Alpine.

---
[Section overview](README.md) · [Quick view](notes.md) | [Processes and threads](02-processes-and-threads.md) →

---
[Section overview](README.md) · [Quick view](notes.md) | [Processes and threads](02-processes-and-threads.md) →

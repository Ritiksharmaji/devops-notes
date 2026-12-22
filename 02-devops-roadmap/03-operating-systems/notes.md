# Operating systems — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [OS basics](01-os-basics.md) | Programs ask the kernel through system calls; `strace` shows them |
| 2 | [Processes and threads](02-processes-and-threads.md) | Process = own memory, thread = shared memory; stop with SIGTERM, then SIGKILL |
| 3 | [CPU scheduling](03-cpu-scheduling.md) | Compare the load average with the number of CPUs; it also counts disk waiting |
| 4 | [Synchronization](04-process-synchronization.md) | Two writers without a lock lose data; use `flock` or an atomic rename |
| 5 | [Deadlock](05-deadlock.md) | A waits for B, B waits for A; take locks always in the same order |
| 6 | [Memory](06-memory-management.md) | Look at `available`, not `free`; exit code 137 = think of OOM |
| 7 | [File systems and disks](07-file-systems-and-disks.md) | Space **and** inodes can run out; deleted open files still use space |
| 8 | [Virtualization](08-virtualization.md) | VM = own kernel, container = isolated process on the host kernel |

## Cheat sheet

```bash
# no-run  (templates)
uname -sr; cat /etc/os-release; nproc            # kernel, distro, CPUs
strace -f -e trace=openat,connect ./app          # which files and hosts does it want?

ps aux --sort=-%cpu | head                       # or -rss for memory
pgrep -a node; kill PID; kill -9 PID             # find; ask; force
ls /proc/PID/fd | wc -l                          # open files
nice -n 15 ./backup.sh; renice -n 10 -p PID

uptime; vmstat 1 5; cat /proc/pressure/cpu       # CPU
free -m; swapon --show; sudo dmesg -T | grep -i 'killed process'

df -h; df -i; sudo du -xh --max-depth=1 / | sort -rh | head
sudo lsof +L1                                    # deleted, still open
lsblk -f; findmnt; sudo findmnt --verify         # disks, mounts, fstab check
flock -n /tmp/job.lock ./job.sh                  # never two at once
```

## Which number means what

| You see | It means |
|---|---|
| Load much higher than CPUs, `us` high | CPU too small or busy code |
| Load high, `wa` high, processes in `D` | Disk is slow |
| `st` high | The hypervisor gives you less CPU |
| `si`/`so` above 0 all the time | Too little RAM |
| `available` low | Memory problem. (`free` low alone is fine) |
| Exit code 137 / 143 / 139 | SIGKILL (often OOM) / SIGTERM / segmentation fault |
| `ENOENT` / `EACCES` / `EMFILE` / `ENOSPC` | No file / no permission / too many open files / disk or inodes full |

## Comparisons

| | Process | Thread |
|---|---|---|
| Memory | Own | Shared |
| Crash | Alone | Takes all down |

| | VM | Container |
|---|---|---|
| Kernel | Own | Host's |
| Start | Tens of seconds | Seconds or less |
| Isolation | Strong | Weaker |

| Scheduling | Rule |
|---|---|
| FCFS / SJF / Round robin | First come / shortest / time slices |
| Linux today | EEVDF since 6.6 (before: CFS): fair share |

| Virtualization | Example |
|---|---|
| Server / network / storage | EC2 / VPC / EBS |
| Desktop / application / data | WorkSpaces / streamed apps / Athena federated query |

**Deadlock needs all four:** mutual exclusion, hold and wait, no preemption, circular wait.

## Traps to remember

- A container shows its own `/etc/os-release` but the **host's** kernel, and `free` shows the host's memory.
- `kill -9` gives the app no chance to clean up.
- You can't kill a zombie. Fix its parent.
- OOM kills leave **no line in the app log**. Look in the kernel log.
- "No space left on device" with free space = no inodes left.
- A wrong `/etc/fstab` stops the boot. Use the UUID, `nofail`, and check with `findmnt --verify`.
- "Check, then create" is a race. Use `flock` or `mkdir`.
- RAID and snapshots on the same storage are no backup.

### One line to remember

**Every server problem is one of four: CPU, memory, disk or waiting for somebody else. Find out which one first.**

## Practice questions

**1. The load is 9 on a server with 4 CPUs, but the CPU is 85% idle. How is that possible?**

<details><summary>Answer</summary>

On Linux the load also counts processes in uninterruptible sleep (`D`). They wait for the disk or network storage. Check `wa` and `b` in `vmstat`, and `iostat -xz 1`.

</details>

**2. A container stops again and again with exit code 137 and an empty log. What is your first idea and how do you prove it?**

<details><summary>Answer</summary>

It passed its memory limit and got SIGKILL from the OOM killer. Prove it with `docker inspect -f '{{.State.OOMKilled}}'`, `kubectl describe pod` or `dmesg`.

</details>

**3. `free -m` shows 150 MB free of 8 GB. Do you need more RAM?**

<details><summary>Answer</summary>

Not because of this number. Linux uses empty RAM for the file cache. Look at `available`, and at `si`/`so` in `vmstat`.

</details>

**4. You delete a 20 GB log, but `df` still says 100%. Why, and what do you do?**

<details><summary>Answer</summary>

A process has the file open, so its data stays. Find it with `sudo lsof +L1` and restart it. Next time `truncate -s 0 file` or logrotate.

</details>

**5. What happens at `docker stop`, and why should an app handle SIGTERM?**

<details><summary>Answer</summary>

Docker sends SIGTERM, waits 10 seconds, then sends SIGKILL. An app that handles SIGTERM finishes its requests and closes connections. Without it, users see errors at each deploy.

</details>

**6. Two services update tables `orders` and `stock`, and sometimes one gets "deadlock detected". What do you change?**

<details><summary>Answer</summary>

Both must lock the tables or rows in the same order, transactions should be short, and the app should try the cancelled transaction again.

</details>

**7. When do you choose a VM and not a container?**

<details><summary>Answer</summary>

When you need another kernel or OS, or strong isolation between customers who don't trust each other. Often you run containers inside VMs.

</details>

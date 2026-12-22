# Memory management

> Part of **Operating systems** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The memory pyramid

| Level | Typical size | Speed (rough order) | Lost at power off? |
|---|---|---|---|
| CPU registers | Bytes | Under 1 ns | Yes |
| CPU cache (L1, L2, L3) | KB to MB | 1 to tens of ns | Yes |
| **RAM** | GB | About 100 ns | Yes |
| SSD (NVMe) | GB to TB | About 100 µs | No |
| Hard disk | TB | About 10 ms | No |

Going to the disk instead of RAM is about a **thousand times** slower. That is why databases want RAM and why swapping hurts.

Other words from exams: **RAM** is SRAM (fast, for cache) or DRAM (normal memory); **ROM** and flash keep the firmware.

Units: 1 KB is often 1000 bytes and **1 KiB is always 1024**. Kubernetes `512M` and `512Mi` are not the same.

## Virtual memory

A process never sees the real RAM addresses. It gets its own **virtual** address space. The kernel keeps a table that maps small blocks (**pages**, usually 4 KiB) to real memory.

```text
process A  page 1 ---> RAM frame 70
process B  page 1 ---> RAM frame 12        same address, other memory
process A  page 2 ---> not in RAM yet  --> page fault --> kernel brings it in
```

This gives:

- **Protection**: A can't read the memory of B.
- **Sharing**: a library used by 50 processes is in RAM once.
- **Lazy memory**: the kernel gives real RAM only when the page is **used**. A process may ask for 2 GB and use 50 MB.

A **page fault** is normal: the page is not mapped yet and the kernel fixes that. Only a fault that has to read from **disk** (a major fault) is slow. A forbidden address gives **segmentation fault** (exit code 139 = 128 + 11).

So a process has two sizes:

```bash
python3 - <<'PY'
import mmap
def show(text):
    for line in open("/proc/self/status"):
        if line.startswith(("VmSize", "VmRSS")):
            name, kb = line.split()[:2]
            print(f"  {name:8} {int(kb)//1024:4} MB", end="")
    print("  ", text)

show("start")
m = mmap.mmap(-1, 200 * 1024 * 1024)          # ask for 200 MB
show("asked for 200 MB")
for i in range(0, len(m), 4096): m[i] = 1     # touch every page
show("used 200 MB")
PY
```

```text
  VmSize:    14 MB  VmRSS:      8 MB   start
  VmSize:   214 MB  VmRSS:      8 MB   asked for 200 MB
  VmSize:   214 MB  VmRSS:    208 MB   used 200 MB
```

- `VSZ` / `VIRT` / `VmSize`: everything it asked for. **Ignore it** for most questions.
- `RSS` / `RES`: what is really in RAM. Watch this one. (Shared pages count in every process, so the sum of all RSS is too high.)

## Read free correctly

```bash
free -m
```

```text
               total        used        free      shared  buff/cache   available
Mem:            3905         423         427           0        3238        3481
Swap:              0           0           0
```

| Column | Meaning |
|---|---|
| `total` | All RAM (here of the host: `free` does not know container limits) |
| `free` | Not used for anything. Low is **normal** |
| `buff/cache` | Copies of files, to make reading fast. Given back when needed |
| `available` | **The number that matters**: what new programs can get without swapping |

Linux uses empty RAM as file cache. "Only 200 MB free!" with 5 GB available is a healthy server.

## Swap

**Swap** is disk space used as a slow extension of RAM. The kernel moves pages there that nobody has used for a long time.

| | |
|---|---|
| Good for | Small servers: a short peak makes the server slow instead of killing your app |
| Bad for | Constant use. The server then spends its time moving pages (**thrashing**) |
| Setting | `vm.swappiness` (default 60): how much the kernel likes to swap |

Many cloud images have **no swap**. To add 1 GB on a small server:

```bash
# no-run  (needs a real server)
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab     # after a restart too
swapon --show
```

Used swap alone is not a problem. **Moving** pages is: look at `si` and `so` in `vmstat 1`. Above 0 all the time = too little RAM.

## The OOM killer

When RAM (and swap) is full, the kernel must kill something: the **OOM killer** (out of memory). It takes the process with the highest score, mostly the biggest one. That is often your database or your Java app, even if another program caused the problem.

A container or systemd service with a memory limit has its own small OOM killer: only processes inside that limit are killed. Let us see it. This test container has a limit of 512 MB:

```bash
cat /sys/fs/cgroup/memory.max
code=0
{ python3 -c '
data = []
while True: data.append(bytearray(20_000_000))'; } 2>/dev/null || code=$?
echo "exit code $code"
grep -w oom_kill /sys/fs/cgroup/memory.events
```

```text
536870912
exit code 137
oom_kill 1
```

Exit code **137** = 128 + 9 = SIGKILL. The app can't catch it and writes **nothing** in its log. So "the app stopped without any message" should make you think of OOM.

How to prove it:

```bash
# no-run  (needs a real server or a stopped container)
sudo dmesg -T | grep -i 'killed process'
journalctl -k | grep -i oom
docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' my-api
kubectl describe pod my-api | grep -A3 'Last State'          # Reason: OOMKilled
```

Protect or offer a process with `oom_score_adj` (-1000 = never, 1000 = first). In systemd: `OOMScoreAdjust=-500`.

**What to do after an OOM kill**

1. Find who grew: monitoring, or `ps aux --sort=-rss | head`.
2. A **leak** grows until every restart (saw-tooth line in the graph). Fix the code; more RAM only makes it later.
3. Not a leak: more RAM, a lower number of workers, or a smaller cache.
4. Set limits that fit together: Java takes about a quarter of the container's memory for its heap by default (`-XX:MaxRAMPercentage`), Node has `--max-old-space-size`. The heap must be **smaller** than the container limit, because the process needs more than the heap.

## Old words: paging, segmentation, fragmentation

| Word | Meaning |
|---|---|
| **Paging** | Memory in equal small pages. What systems use today |
| **Segmentation** | Memory in parts of different size (code, data, stack). Mostly history |
| **External fragmentation** | Enough free memory, but in small pieces. Paging solves it |
| **Internal fragmentation** | The last page is only partly used |
| **Page replacement** (FIFO, LRU, optimal) | Which page to throw out. Linux uses a form of LRU (least recently used) |

## Common mistakes

- Reading `free` instead of `available`.
- `echo 3 > /proc/sys/vm/drop_caches` to "free memory". It only throws away the useful file cache.
- No memory limit on containers: one leak can take down the whole server.
- Looking at the app log for an OOM kill. Look in the **kernel** log.

---
← [Deadlock](05-deadlock.md) | [Section overview](README.md) · [Quick view](notes.md) | [File systems, disks and disk scheduling](07-file-systems-and-disks.md) →

---
← [Deadlock](05-deadlock.md) | [Section overview](README.md) · [Quick view](notes.md) | [File systems, disks and disk scheduling](07-file-systems-and-disks.md) →

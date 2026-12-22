# CPU scheduling and load average

> Part of **Operating systems** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Why there is a scheduler

A server has a few CPU cores and hundreds of threads. The **scheduler** in the kernel decides which thread runs on which core, and for how long. It changes so fast that all seem to run at the same time.

Two kinds of work:

| | CPU-bound | I/O-bound |
|---|---|---|
| Spends its time | Calculating | Waiting for disk, network, database |
| Examples | Image resizing, builds, encryption | Most web APIs |
| Helps | More or faster cores | Faster disk or queries, more connections |

## The classic algorithms

Books and interviews use these. A **burst** is the CPU time a job needs.

| Algorithm | Rule | Problem |
|---|---|---|
| **FCFS** | First come, first served | A long job makes all others wait (**convoy effect**) |
| **SJF** | Shortest job first | You rarely know the length; long jobs may never run |
| **SRTF** | SJF that can interrupt (shortest **remaining** time) | The same |
| **Round robin** | Each gets a small time slice in turn | Slice too small = many context switches |
| **Priority** | Most important first | **Starvation** of the others. Fix: raise the priority with waiting time (**aging**) |
| **Multilevel queue** | Several queues with different rules | More complex |

**Preemptive** means the kernel can take the CPU away. Linux, Windows and macOS do this. **Non-preemptive** means a job runs until it stops by itself.

Two formulas:

- **Turnaround time** = finish time − arrival time
- **Waiting time** = turnaround time − burst time

Let us compare three jobs which all arrive at time 0:

```bash
cat > sched.py <<'PY'
jobs = {"backup": 10, "api": 2, "email": 1}

def in_order(order):
    now, waits = 0, []
    for name in order:
        waits.append(now)
        now += jobs[name]
    return sum(waits) / len(waits)

def round_robin(slice_):
    left, now, finish = dict(jobs), 0, {}
    while left:
        for name in list(left):
            run = min(slice_, left[name])
            now += run
            left[name] -= run
            if left[name] == 0:
                finish[name] = now
                del left[name]
    return sum(finish[n] - jobs[n] for n in jobs) / len(jobs)

print(f"FCFS         average wait {in_order(jobs):.2f}")
print(f"SJF          average wait {in_order(sorted(jobs, key=jobs.get)):.2f}")
print(f"Round robin  average wait {round_robin(1):.2f}")
PY
python3 sched.py
```

```text
FCFS         average wait 7.33
SJF          average wait 1.33
Round robin  average wait 2.67
```

One long backup in front makes FCFS bad. SJF is best on paper; round robin is close and needs no knowledge of the future.

## What Linux really does

Since kernel **6.6** normal threads use the **EEVDF** scheduler. It took the place of **CFS** (Completely Fair Scheduler), which many tutorials still describe. The idea for you is the same: every thread gets a **fair share**, `nice` makes the share bigger or smaller, and a thread that mostly waits gets the CPU quickly when it wakes up.

## Load average

```bash
uptime
nproc                       # number of CPUs this process may use
```

```text
12:27:35 up 9 min,  0 user,  load average: 0.17, 0.14, 0.09
3
```

The three numbers are averages over **1, 5 and 15 minutes**. On Linux they count threads that

1. run or wait for a CPU (state `R`), **and**
2. are in uninterruptible sleep (state `D`), mostly waiting for the disk.

So a high load is not always a busy CPU.

**Always compare the load with the number of CPUs:**

| Load on 4 CPUs | Meaning |
|---|---|
| 1.0 | About a quarter busy |
| 4.0 | Full, nobody waits long |
| 12.0 | About 8 threads wait all the time |

And compare the three numbers with each other: `12 6 2` = the problem is new and grows; `2 6 12` = it is getting better.

Make some load and watch it:

```bash
for i in 1 2 3 4 5 6; do timeout 12 sh -c 'while :; do :; done' & done
sleep 8
cat /proc/loadavg
vmstat 1 3
wait || true
```

```text
1.85 0.50 0.21 7/208 52
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 8  0      0 535080  96980 3065964    0    0   709  5767 1821   10  4  2 94  0  0  0
 9  0      0 559424  97160 3054312    0    0    44  6408 7644 15792 95  5  0  0  0  0
 6  0      0 566864  97216 3054268    0    0    72  2040 4929 6364 99  1  0  0  0  0
```

The fourth number in `/proc/loadavg` is *running threads / all threads*, the last one is the newest PID.

## Read vmstat and top

The first line of `vmstat` is the average since boot. Read the later lines.

| Column | Meaning | Bad sign |
|---|---|---|
| `r` | Threads that run or wait for a CPU | Much higher than the number of CPUs |
| `b` | Threads blocked on I/O | Above 0 for a long time |
| `si`, `so` | Swap in and out | Above 0 for a long time |
| `us` | CPU time in programs | High = your code |
| `sy` | CPU time in the kernel | High = many syscalls or context switches |
| `id` | Idle | |
| `wa` | Idle while waiting for disk | High = slow disk |
| `st` | **Steal**: the hypervisor gave the CPU to another VM | High = cloud neighbour or no CPU credits left |

| Load | CPU | Likely cause |
|---|---|---|
| High | `us` high | Busy code, too much traffic |
| High | `id` and `wa` high | Slow disk or network storage |
| High | `st` high | Burstable instance (such as AWS `t` types) that used its credits |
| Low | Low, but slow app | The app waits for something else: database, other API, a lock |

## Pressure: a better number

Newer kernels also give **PSI** (pressure stall information): the share of time in which work had to wait.

```bash
cat /proc/pressure/cpu
```

```text
some avg10=55.26 avg60=14.08 avg300=3.62 total=18015475
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

`some avg10=5.00` means: in the last 10 seconds, at least one task waited for a CPU 5% of the time. `memory` and `io` have the same file. It is easier to judge than the load, because you don't need the number of CPUs.

## CPU limits in containers

A container with `--cpus 0.5` may use 50 ms of CPU in every 100 ms. When it has used them, the kernel **stops it until the next period** (**throttling**). The app looks slow while the server looks idle.

```bash
# no-run  (on the server that runs the container, cgroup v2)
docker exec my-api cat /sys/fs/cgroup/cpu.max      # e.g. "50000 100000"
docker exec my-api cat /sys/fs/cgroup/cpu.stat     # look at nr_throttled
```

If `nr_throttled` grows, raise the limit. The same happens with CPU limits in Kubernetes.

## Common mistakes

- "Load 8 is terrible." On 16 CPUs it is fine.
- Buying more CPU when `wa` is the high number.
- Looking only at the average CPU over all cores. Node runs your JavaScript in **one** thread: on 4 cores a stuck Node app shows only about 25%.
- Running backups and builds at normal priority on a production server.

---
← [Processes and threads](02-processes-and-threads.md) | [Section overview](README.md) · [Quick view](notes.md) | [Process synchronization](04-process-synchronization.md) →

---
← [Processes and threads](02-processes-and-threads.md) | [Section overview](README.md) · [Quick view](notes.md) | [Process synchronization](04-process-synchronization.md) →

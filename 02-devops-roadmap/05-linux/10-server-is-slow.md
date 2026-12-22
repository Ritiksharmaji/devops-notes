# "The server is slow": a troubleshooting checklist (my addition)

> Part of **Linux** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

This topic is not in the roadmap. It joins the notes on processes, CPU, memory, disk and network into one routine.

## Before you type anything

1. **What exactly is slow?** One page, all pages, only for one customer, only SSH?
2. **Since when?** Look at the graph.
3. **What changed?** Deploy, config, traffic, a new cron job, an update. Most problems start with a change.
4. Is it really the server? Test from the server itself: `curl -w '%{time_total}\n' localhost/health`. Fast here, slow outside = network, DNS or CDN.

If customers can't work, **first make it work** (roll back, restart, add a server), but save the evidence in the same minute.

## The idea: USE

For each resource (CPU, memory, disk, network) ask three questions:

- **U**tilization: how busy is it?
- **S**aturation: does work **wait** for it?
- **E**rrors: are there any?

## The first minute

```bash
# no-run  (all together; the parts are tested below. iostat needs the package sysstat)
uptime                       # load: rising or falling?
sudo dmesg -T | tail -20     # OOM kills, disk errors
vmstat 1 5                   # r, b, si/so, us/sy/wa/st
free -m                      # "available"
df -h; df -i                 # full disk, full inodes
iostat -xz 1 3               # slow disk
ss -s                        # number of connections
systemctl --failed
top                          # then P = by CPU, M = by memory, 1 = each core
```

Let us practise. I start a "guilty" program and look for it as if I did not know:

```bash
cat > report-job.py <<'PY'
import time
end = time.time() + 40
junk = bytearray(150_000_000)      # takes memory
while time.time() < end: pass      # and one CPU core
PY
python3 report-job.py &
sleep 5
vmstat 1 2 | tail -1 | awk '{print "waiting for CPU (r):", $1, " swap in/out:", $7"/"$8, " user%:", $13, " io wait%:", $16}'
ps -eo pid,comm,%cpu,rss,etimes --sort=-%cpu | head -3
```

```text
waiting for CPU (r): 1  swap in/out: 0/0  user%: 33  io wait%: 0
    PID COMMAND         %CPU   RSS ELAPSED
     22 python3         99.8 154864      6
      1 docker-init      0.0   564       6
```

One process takes a whole core. Who started it, from where, and what is it doing?

```bash
P=$(pgrep -f report-job.py | head -1)
tr '\0' ' ' < /proc/$P/cmdline; echo
readlink /proc/$P/cwd
ps -o ppid=,user=,lstart= -p $P | awk '{print "parent", $1, "user", $2}'
renice -n 19 -p $P              # softer than kill: let others go first
kill $P
```

```text
python3 report-job.py 
/home/asha/work
parent 1 user asha
22 (process ID) old priority 0, new priority 19
```

Look inside a running program for a few seconds:

```bash
# no-run  (attaching to a process is blocked in my test container)
sudo timeout 5 strace -f -c -p PID     # table of its system calls; nearly none = pure calculation
```

## Which way to go

```text
uptime: load high?
 |-- yes -> vmstat
 |     |-- us/sy high -> CPU          -> top, profiler
 |     |-- wa high, b > 0 -> disk     -> iostat, iotop
 |     |-- si/so > 0 -> memory        -> free, biggest process
 |     '-- st high -> hypervisor      -> CPU credits, other instance type
 '-- no  -> the app WAITS for something -> database, other API, locks, pool, DNS
```

The last line is the most common one for web apps: **the server is bored and the app is slow.**

## CPU

| You see | Likely | Do |
|---|---|---|
| One process at 100% | Endless loop, heavy job; Node: blocked event loop | Profile: `node --cpu-prof`, `jstack`, `perf top` |
| All cores busy in your app | More traffic or a slow deploy | Scale out, roll back |
| `sy` high | Many syscalls, connections or context switches | `strace -c -p`, `vmstat` column `cs` |
| `st` high | No CPU credits (AWS `t` types) | Bigger or other type, unlimited mode |
| CPU low, but the container is slow | CPU limit | `nr_throttled` in `cpu.stat` |

## Memory

| You see | Do |
|---|---|
| `available` near 0 | `ps aux --sort=-rss \| head`; restart the leaking service, then fix it |
| `si`/`so` above 0 all the time | Too little RAM: everything is slow. Fewer workers or more RAM |
| "Killed process" in `dmesg` | OOM; see [Operating systems](../03-operating-systems/README.md) |
| Java: long pauses | Garbage collection: heap too small or a leak |

## Disk

| You see | Do |
|---|---|
| `df -h` 100% | `sudo du -xh --max-depth=1 / \| sort -rh`; old logs, Docker images |
| `df -i` 100% | Millions of small files |
| `df` full, `du` not | Deleted file still open: `sudo lsof +L1` |
| `w_await` high | Limit of the cloud disk, backup running, missing index |
| "Read-only file system" | The kernel found an error: `dmesg`, snapshot, `fsck` |

## Network and other services

| You see | Do |
|---|---|
| Many `TIME-WAIT` | A new connection for each request: use keep-alive or a pool |
| Many `CLOSE-WAIT` | The app does not close connections: a bug |
| Many `ESTAB` to port 5432 | Connection pool, slow queries |
| Slow only at the first call | DNS or TLS: use the `curl -w` times |

**Database** (most often the real cause):

```sql
-- PostgreSQL: what runs now, longest first?
SELECT pid, now() - query_start AS runtime, state, wait_event_type, left(query, 80) AS query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY runtime DESC;
```

`wait_event_type = Lock` = it waits for another transaction. A long `active` = look at the query with `EXPLAIN`.

## The app's own log

Find the time when it began, and the slowest paths. With an access log that has the response time in the last column:

```bash
printf '%s\n' '/home 0.02' '/search 3.10' '/home 0.03' '/search 2.90' '/cart 0.20' > times.log
awk '{n[$1]++; s[$1]+=$2} END {for (p in n) printf "%-8s %d requests, average %.2f s\n", p, n[p], s[p]/n[p]}' times.log | sort -k5 -rn
```

```text
/search  2 requests, average 3.00 s
/cart    1 requests, average 0.20 s
/home    2 requests, average 0.03 s

```

One slow path = code or query. All paths slow = a resource or something shared.

## Fast help, and its price

| Step | Helps | Price |
|---|---|---|
| **Roll back** | If it began with a deploy | Best first choice |
| Restart the service | Leaks, stuck connections | The evidence is gone: save `ps`, `ss`, logs and a thread dump first |
| Add servers | Too much traffic | Does not help if the database is the limit. More servers = more connections |
| Switch off a feature or a cron job | Quick relief | |
| Restart the whole server | Rarely | Last choice. Will everything start by itself? |

## Afterwards

- Write down: times, what you saw, the cause, what helped.
- Add the alarm that would have told you earlier. Alarm on what **users** feel: response time (p95) and error rate, not only CPU.
- Fix the cause, not only the sign.
- No blame: ask why the system let it happen.

## Common mistakes

- Restarting first and looking later.
- Changing three things at once. You will not know which one helped.
- Looking at averages. 99 fast requests hide one that takes 30 seconds. Use p95 and p99.
- Believing the first idea. Ask: "what would I see if this were true?" and check it.

---
← [Security basics for a Linux server](09-security-basics.md) | [Section overview](README.md) · [Quick view](notes.md)

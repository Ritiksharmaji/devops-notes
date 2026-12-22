# Deadlock

> Part of **Operating systems** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What it is

In a **deadlock**, two or more workers wait for each other, and nobody can go on.

```text
A holds the orders lock  -> wants the stock lock
B holds the stock lock   -> wants the orders lock
```

The signs: the app hangs, CPU is near 0%, there is no error in the log, and a restart "fixes" it for a while.

## See one

Two scripts take the same two locks in a different order. `-w 2` gives up after 2 seconds, so the demo ends.

```bash
cat > job.sh <<'SCRIPT'
#!/usr/bin/env bash
# job.sh NAME FIRST SECOND
exec 8> "$2.lock" 9> "$3.lock"
flock 8;      echo "$1: has $2, wants $3"
sleep 1
if flock -w 2 9; then echo "$1: has both, work done"
else echo "$1: gave up waiting for $3"; fi
SCRIPT
bash job.sh A orders stock &
sleep 0.2
bash job.sh B stock orders &
wait
```

```text
A: has orders, wants stock
B: has stock, wants orders
A: gave up waiting for stock
B: has both, work done
```

A gave up first. That released its lock, so B could go on just before its own time was over. Without the time limit both would wait forever.

## The fix: always the same order

```bash
bash job.sh A orders stock &
sleep 0.2
bash job.sh B orders stock &
wait
```

```text
A: has orders, wants stock
A: has both, work done
B: has orders, wants stock
B: has both, work done
```

B waits a moment for `orders`, then does its work.

## The four conditions

A deadlock needs **all four** at the same time (the Coffman conditions). Break one and it can't happen.

| Condition | Meaning | How to break it |
|---|---|---|
| **Mutual exclusion** | Only one can use the resource | Use copies or read-only data |
| **Hold and wait** | Keep one, wait for the next | Take all locks at once, or none |
| **No preemption** | Nobody can take a lock away | Time limits; the database ends one side |
| **Circular wait** | A waits for B, B waits for A | **Same order everywhere** (the usual fix) |

## Four ways to handle it

| Way | Idea | Used by |
|---|---|---|
| **Prevention** | Make one condition impossible | Your code: lock order |
| **Avoidance** | Say yes only if the state stays safe (**Banker's algorithm**) | Theory and exams, rarely real systems |
| **Detection and recovery** | Find the circle, end one side | PostgreSQL, MySQL |
| **Ignore** | Restart if it happens | General operating systems, for user programs |

## Deadlocks you meet at work

**Databases.** PostgreSQL finds the circle (after `deadlock_timeout`, by default 1 second), cancels one transaction and says `deadlock detected`. This is normal in a busy system. What to do:

- update rows in the same order, for example sorted by id;
- keep transactions short;
- **try the cancelled transaction again** in the app.

**Connection pools.** Each request holds one connection and asks for a second one. With a pool of 10 and 10 requests at once, all wait. Use one connection per request.

**Java.** `jstack <pid>` or `kill -3 <pid>` prints all threads and says "Found one Java-level deadlock".

**Infrastructure.** Service A does not start before B is healthy, and B waits for A. The same circle appears between two Terraform resources ("Cycle" error) or two CloudFormation stacks.

## Deadlock, livelock, starvation

| | What happens | CPU |
|---|---|---|
| **Deadlock** | All wait, nobody moves | Low |
| **Livelock** | All react to each other and try again, no progress | High |
| **Starvation** | Some work gets done, but one is never served | Any |

Many clients that retry at the same second make something like a livelock. The answer is **backoff with jitter**: wait longer each time, plus a random part.

## Find what a stuck process waits for

```bash
exec 7> demo.lock; flock 7
flock demo.lock true 7>&- &
P=$!
sleep 0.5
ps -o pid,stat,wchan:20,cmd -p $P
exec 7>&-                       # release the lock
wait $P && echo "went on"
```

```text
    PID STAT WCHAN                CMD
     55 S    locks_lock_inode_wai flock demo.lock true
went on
```

`STAT` is `S` (it sleeps) and `WCHAN` names the kernel function it waits in, if the kernel shows it. On a real server use `lslocks` for file locks and `strace -p <pid>` to see the call it hangs in.

## Common mistakes

- Locks without a time limit.
- Restarting and forgetting. First save the evidence: `jstack`, the database log, `pg_stat_activity`.
- Treating a database deadlock error as a crash instead of trying again.

---
← [Process synchronization](04-process-synchronization.md) | [Section overview](README.md) · [Quick view](notes.md) | [Memory management](06-memory-management.md) →

---
← [Process synchronization](04-process-synchronization.md) | [Section overview](README.md) · [Quick view](notes.md) | [Memory management](06-memory-management.md) →

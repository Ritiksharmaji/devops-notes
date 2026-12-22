# Process synchronization

> Part of **Operating systems** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The problem: a race condition

Two workers do the same steps with the same data at the same time:

```text
worker A: read 100 ............ write 101
worker B: ....... read 100 ............ write 101     <- one update is lost
```

The result depends on who is faster. That is a **race condition**. The part of the code that must not run twice at the same time is the **critical section**.

See it: four processes each add 1 to a file 200 times. The right answer is 800.

```bash
cat > add.sh <<'SCRIPT'
#!/usr/bin/env bash
for _ in $(seq 200); do
  n=$(cat counter)
  echo $((n + 1)) > counter
done
SCRIPT
echo 0 > counter
for w in 1 2 3 4; do bash add.sh 2>/dev/null & done
wait
if [ "$(cat counter)" = 800 ]; then echo "800, lucky"; else echo "wrong: updates were lost"; fi
```

```text
wrong: updates were lost
```

It may be a different wrong number every time. This makes races hard to find: on your laptop it works, under load it does not.

## The fix: a lock

`flock` gives a lock on a file. Only one process can hold it; the others wait.

```bash
cat > add-safe.sh <<'SCRIPT'
#!/usr/bin/env bash
for _ in $(seq 200); do
  (
    flock 9                       # wait until the lock is free
    n=$(cat counter)
    echo $((n + 1)) > counter
  ) 9> counter.lock               # lock is released when the ( ) ends
done
SCRIPT
echo 0 > counter
for w in 1 2 3 4; do bash add-safe.sh & done
wait
cat counter
```

```text
800
```

A good solution has three properties:

1. **Mutual exclusion**: only one in the critical section.
2. **Progress**: if it is free, somebody can enter.
3. **Bounded waiting**: nobody waits forever.

## The tools

| Tool | What it is | Where you meet it |
|---|---|---|
| **Mutex** | A lock with one owner | Java `synchronized`, `ReentrantLock`; Go `sync.Mutex` |
| **Semaphore** | A counter: at most N at the same time | A database connection pool |
| **Monitor / condition** | A lock plus "wake me when it changed" | Java `wait()` / `notify()` |
| **Atomic operation** | One step that can't be cut in two | `AtomicInteger`, Redis `INCR` |
| **File lock** | A lock between processes on one server | `flock`, `apt`, PID files |
| **Database lock** | A lock between servers | `SELECT … FOR UPDATE`, Terraform state lock |

Node runs your JavaScript in one thread, so `x = x + 1` is safe. But a race is still possible when there is an `await` between reading and writing, or when you run two instances.

## Where DevOps engineers meet it

**1. A cron job that starts again before the last run has ended.** With `flock -n` the second run gives up at once:

```bash
flock -n backup.lock sleep 3 &
sleep 0.5
flock -n backup.lock echo "backup starts" || echo "a backup is already running, skip"
wait
```

```text
a backup is already running, skip
```

In a crontab:

```bash
# no-run  (a line for crontab -e)
*/5 * * * * flock -n /tmp/sync.lock /opt/app/sync.sh
```

**2. `apt` says "Could not get lock /var/lib/dpkg/lock-frontend".** Another `apt` runs, often the automatic updates. **Wait.** Don't delete the lock file; two installers at once can break the package database.

**3. Two deployments at the same time.** Use a concurrency setting in the pipeline (for example `concurrency:` in GitHub Actions) so that only one deploy per environment runs.

**4. Database migrations when three containers start together.** Run them once as a separate step, or use a tool that takes a lock in the database.

**5. A half-written file.** A reader may see a file that is only half there. Write to a temporary file, then rename. A rename in the same file system is **atomic**: readers see the old or the new file, never a half one.

```bash
echo '{"version": 2}' > config.json.tmp
mv config.json.tmp config.json
cat config.json
```

```text
{"version": 2}
```

## How processes talk to each other

This is **inter-process communication** (IPC):

| Way | Example |
|---|---|
| Pipe | `cat log \| grep error` |
| Signal | `kill -HUP` to read the config again |
| Unix socket (a file) | `/var/run/docker.sock`, PHP-FPM behind nginx |
| TCP socket | App to database, also between servers |
| Shared memory | PostgreSQL's cache, used by all its processes |

## Common mistakes

- "Check, then act" in two steps: `if [ ! -f lock ]; then touch lock; …`. Two scripts can both pass the check. Use `flock` or `mkdir` (which fails if the folder exists).
- A file lock on one server, but the job runs on three servers. You need a lock in a shared place, such as the database.
- Holding a lock during slow work such as a network call. All the others wait.

---
← [CPU scheduling and load average](03-cpu-scheduling.md) | [Section overview](README.md) · [Quick view](notes.md) | [Deadlock](05-deadlock.md) →

---
← [CPU scheduling and load average](03-cpu-scheduling.md) | [Section overview](README.md) · [Quick view](notes.md) | [Deadlock](05-deadlock.md) →

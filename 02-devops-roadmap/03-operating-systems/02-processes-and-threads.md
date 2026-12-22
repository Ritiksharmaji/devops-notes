# Processes and threads

> Part of **Operating systems** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The words

- **Program**: a file on the disk, for example `/usr/bin/node`.
- **Process**: a running program, with its own memory, open files, user and a number (**PID**).
- **Thread**: a line of work inside a process. Threads of one process share its memory.

| | Process | Thread |
|---|---|---|
| Memory | Own, protected | Shared with the other threads |
| Cost to start | Higher | Lower |
| If one crashes | Others go on | Usually the whole process dies |
| Talk to each other | Pipes, sockets, files | Shared variables (needs locks) |
| You know it from | Node `cluster`, `child_process`; PostgreSQL has one process per connection | Java `Thread`; Node worker threads |

## Look at processes

```bash
sleep 300 &
APP=$!                                       # PID of the last background program
ps -o pid,ppid,user,stat,nlwp,rss,etime,cmd -p $APP
```

```text
    PID    PPID USER     STAT NLWP   RSS     ELAPSED CMD
     19      14 asha     S       1  1284       00:00 sleep 300
```

| Column | Meaning |
|---|---|
| `PID`, `PPID` | Its number and the number of its **parent** |
| `STAT` | State, see below |
| `NLWP` | Number of threads |
| `RSS` | Real memory in KB |
| `ELAPSED` | How long it runs. Good to check "did it restart?" |

Everything `ps` knows comes from `/proc/<pid>/`. You can read it yourself:

```bash
grep -E '^(Name|State|Threads|VmRSS)' /proc/$APP/status
tr '\0' ' ' < /proc/$APP/cmdline; echo       # full command
readlink /proc/$APP/cwd                      # its folder
ls /proc/$APP/fd | wc -l                     # number of open files and sockets
```

```text
Name:	sleep
State:	S (sleeping)
VmRSS:	    1284 kB
Threads:	1
sleep 300 
/home/asha/work
3
```

`/proc/<pid>/environ` holds the environment variables at start. So a password in an environment variable can be read by root and by the same user.

Daily commands:

```bash
ps -eo pid,user,rss,comm --sort=-rss | head -4   # who uses the most memory
pgrep -a sleep                               # find by name
```

```text
    PID USER       RSS COMMAND
     42 asha      3600 ps
     36 asha      3028 bash
     21 asha      1284 sleep
7 sleep 1500
21 sleep 300
```

## How a process starts

A process is made by another process. The parent makes a copy of itself (**fork**) and the copy loads the new program (**exec**). So there is a tree, and PID 1 is at the top. On a normal server PID 1 is `systemd`; in a container it is your app or a small init program.

```text
systemd(1) -- sshd -- bash -- node server.js
```

## States

| STAT | State | Meaning |
|---|---|---|
| `R` | Running | On a CPU, or ready and waiting for one |
| `S` | Sleeping | Waits for something, such as a request. **Normal** for servers |
| `D` | Uninterruptible sleep | Waits for the disk or network storage. Can't even be killed at that moment |
| `T` | Stopped | Paused, for example with Ctrl+Z |
| `Z` | Zombie | Finished, but the parent has not read its exit code |

Many processes in `D` = look at the **disk**, not at the CPU.

When the CPU changes from one process to another, the kernel saves the state of the first and loads the second: a **context switch**. It costs a little time, so thousands of busy threads are slower than a few.

## Signals: how to stop a process

| Signal | Number | Meaning | Can the app react? |
|---|---|---|---|
| `SIGTERM` | 15 | "Please stop." The default of `kill` | Yes: finish requests, close the database |
| `SIGKILL` | 9 | Kernel removes it at once | **No** |
| `SIGINT` | 2 | Ctrl+C | Yes |
| `SIGHUP` | 1 | Terminal closed; for many servers "read your config again" | Yes |

Always try `kill` first and `kill -9` only when nothing else works. `kill -9` can leave half-written files and lock files.

```bash
cat > worker.sh <<'SCRIPT'
#!/usr/bin/env bash
trap 'echo "got SIGTERM: closing connections"; exit 0' TERM
echo "worker started"
while true; do sleep 0.2; done
SCRIPT
bash worker.sh > worker.log 2>&1 &
W=$!
sleep 1
kill $W                    # SIGTERM
wait $W && echo "exit code $?"
cat worker.log
```

```text
exit code 0
worker started
got SIGTERM: closing connections
```

This is a **graceful shutdown**. systemd, Docker and Kubernetes all do the same: SIGTERM, wait (Docker 10 s and Kubernetes 30 s by default), then SIGKILL.

A process ended by a signal has the exit code **128 + number**:

```bash
sleep 300 &
S=$!
kill -9 $S
code=0; wait $S 2>/dev/null || code=$?
echo "exit code $code"
```

```text
exit code 137
```

**137** = 128 + 9: something sent SIGKILL. In containers, first think of the memory limit. **143** = 128 + 15: a normal stop.

## Zombies and orphans

- **Zombie**: the child has ended, the parent did not collect its exit code. It uses no memory or CPU, only a line in the process table. You can't kill it (it is dead). Fix or restart the **parent**.
- **Orphan**: the parent has ended, the child still runs. It gets a new parent, usually PID 1.

```bash
python3 -c '
import os, time
if os.fork() == 0: os._exit(0)      # the child ends at once
time.sleep(3)                       # the parent does not call wait()
' &
sleep 1
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'
```

```text
     75      73 Z    [python3] <defunct>
```

In containers PID 1 must collect dead children. If your app starts many child processes, use `docker run --init`, which adds a small init program.

## Priority

`nice` runs from -20 (gets more CPU) to 19 (gives way to others). Only root can go below 0. Use it for backups and builds on a server that also serves users:

```bash
nice -n 15 bash -c 'ps -o pid,ni,cmd -p $$'
```

```text
    PID  NI CMD
     85  15 ps -o pid,ni,cmd -p 85
```

## Limits

Each process may open only a limited number of files, and sockets count as files. The usual soft limit is 1024:

```bash
ulimit -n
```

```text
1024
```

A busy server that passes it logs `EMFILE: too many open files`. For a systemd service set `LimitNOFILE=65535` in the unit file; `ulimit` in your shell does not change a running service.

## Common mistakes

- `kill -9` as a habit. The app can't finish its work.
- Starting a server with `node app.js &` over SSH. Nothing restarts it after a crash or reboot. Use a systemd service or a container; see [Linux](../05-linux/README.md).
- In a Dockerfile, `CMD npm start` in shell form: the shell gets SIGTERM, not your app, and each stop takes 10 seconds. Use `CMD ["node", "server.js"]`.
- Trying to kill a zombie.

---
← [Operating system basics](01-os-basics.md) | [Section overview](README.md) · [Quick view](notes.md) | [CPU scheduling and load average](03-cpu-scheduling.md) →

---
← [Operating system basics](01-os-basics.md) | [Section overview](README.md) · [Quick view](notes.md) | [CPU scheduling and load average](03-cpu-scheduling.md) →

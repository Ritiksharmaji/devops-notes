# Project 1: a server check that runs by itself

> Part of **Practice** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

**Size:** one weekend · **Cost:** nothing · **Needs:** [Linux](../05-linux/README.md), [Git](../../01-git/README.md)

## How the five projects fit together

| # | Project | Adds | Notes needed |
|---|---|---|---|
| 1 | Server check (this page) | Bash, cron, exit codes, tests | Linux, Git |
| 2 | [A tested image by CI](02-project-container-ci.md) | Docker, GitHub Actions, registry | Docker, CI/CD |
| 3 | [A server from code](03-project-infrastructure.md) | Terraform, Ansible | AWS, IaC |
| 4 | [Kubernetes with GitOps](04-project-kubernetes-gitops.md) | Probes, rollout, Argo CD, monitoring | Kubernetes, Monitoring |
| 5 | [Complete platform on AWS](05-project-complete-platform.md) | Everything, plus a failure exercise | All |

Projects 2, 4 and 5 use the **same small app**, so each one builds on the last. Three finished projects with good READMEs are worth more than ten half ones.

## Goal

A script checks disk, memory, load and a web service on a Linux server, every five minutes. It writes one line to a log, and shouts only when something is wrong.

## Architecture

```text
cron (every 5 min) --> server-check.sh --+--> disk, memory, load, HTTP
                                         |
                          all fine: one OK line in the log, exit 0
                          problem:  one FAIL line per problem, exit 1 --> alert command
```

## Steps

### 1. The script

```bash
# file: server-check.sh
#!/usr/bin/env bash
# Check this server. Limits can be changed with environment variables.
# Exit code: 0 = fine, 1 = at least one problem
set -uo pipefail                 # no -e: one failed check must not stop the others

DISK_MAX=${DISK_MAX:-85}         # percent
MEM_MAX=${MEM_MAX:-90}           # percent
LOAD_MAX=${LOAD_MAX:-2}          # load per CPU
URL=${URL:-}                     # optional
problems=()

while read -r used mount; do
  used=${used%\%}
  (( used > DISK_MAX )) && problems+=("disk $mount at ${used}% (limit ${DISK_MAX}%)")
done < <(df -P -x tmpfs -x devtmpfs 2>/dev/null | awk 'NR > 1 {print $5, $6}')

mem=$(awk '/^MemTotal/ {t=$2} /^MemAvailable/ {a=$2} END {printf "%d", (t - a) * 100 / t}' /proc/meminfo)
(( mem > MEM_MAX )) && problems+=("memory at ${mem}% (limit ${MEM_MAX}%)")

load=$(cut -d' ' -f1 /proc/loadavg)
awk -v l="$load" -v c="$(nproc)" -v m="$LOAD_MAX" 'BEGIN { exit !(l / c > m) }' &&
  problems+=("load $load on $(nproc) CPUs (limit $LOAD_MAX per CPU)")

if [[ -n $URL ]]; then
  code=$(curl -s -o /dev/null -m 5 -w '%{http_code}' "$URL")
  [[ $code == 200 ]] || problems+=("$URL answered $code")
fi

now=$(date -u +%FT%TZ)
if (( ${#problems[@]} == 0 )); then
  echo "$now OK"
  exit 0
fi
printf "$now FAIL %s\n" "${problems[@]}"
exit 1
```

Memory uses **`MemAvailable`**, not "free": Linux fills free memory with cache, so "free" is always small on a healthy server.

### 2. Try it, and force a failure

You can't wait until a disk is full. Make the limits changeable, and test the bad case at once.

```bash
chmod +x server-check.sh
(python3 -m http.server 8088 >/dev/null 2>&1 &)
curl -s --retry 10 --retry-connrefused --retry-delay 1 -o /dev/null localhost:8088
DISK_MAX=100 MEM_MAX=100 LOAD_MAX=999 URL=http://localhost:8088/ ./server-check.sh | cut -d' ' -f2-
DISK_MAX=100 MEM_MAX=100 LOAD_MAX=999 URL=http://localhost:8088/nope ./server-check.sh | cut -d' ' -f2- || true
```

```text
OK
FAIL http://localhost:8088/nope answered 404
```

### 3. A test script

```bash
# file: test.sh
#!/usr/bin/env bash
set -u
failed=0
expect() {                       # expect NAME WANTED_CODE VAR=value...
  local name=$1 want=$2; shift 2
  env DISK_MAX=100 MEM_MAX=100 LOAD_MAX=999 "$@" ./server-check.sh >/dev/null
  local got=$?
  if [[ $got == "$want" ]]; then echo "pass: $name"; else echo "FAIL: $name (code $got)"; failed=1; fi
}
expect "all limits high"      0 X=1
expect "memory over limit"    1 MEM_MAX=0
expect "service not running"  1 URL=http://localhost:1/
exit $failed
```

```bash
bash test.sh
```

```text
pass: all limits high
pass: memory over limit
pass: service not running
```

### 4. Install it with cron

```bash
sudo install -m 755 server-check.sh /usr/local/bin/server-check
line='*/5 * * * * /usr/local/bin/server-check >> "$HOME/server-check.log" 2>&1 || logger -t server-check "problem found"'
( crontab -l 2>/dev/null | grep -v server-check || true; echo "$line" ) | crontab -
crontab -l
```

```text
*/5 * * * * /usr/local/bin/server-check >> "$HOME/server-check.log" 2>&1 || logger -t server-check "problem found"
```

Because the old line is removed first, you can run the installation twice and still have one entry. Such a step is called **idempotent**, and it is the main idea behind Ansible and Terraform.

Replace `logger` with a call to your chat webhook. Keep the webhook URL in a file with mode `600`, not in the repo.

### 5. Put it in Git

```bash
git config --global user.name "Asha"; git config --global user.email "asha@example.com"
git init -q -b main .
printf '*.log\n.env\n' > .gitignore
git add . && git commit -qm "Server check with tests"
git ls-files
```

```text
.gitignore
server-check.sh
test.sh
```

Then add a GitHub Actions workflow that runs `shellcheck server-check.sh` and the tests on every push ([CI/CD](../07-ci-cd/README.md)).

## Make it better

- Rotate the log with `logrotate`.
- Alert only when the state **changes**, not every five minutes.
- Use a **systemd timer** instead of cron: you get logs in `journalctl` and no overlapping runs.
- Later, replace the whole thing by node-exporter and Prometheus, and write in the README what became better.

## What it proves

- You can write Bash that survives errors and has real exit codes.
- You know what the numbers mean (available memory, load per CPU).
- You test operations code.

**For the interview:** "My first version sent an alert every five minutes all night. I changed it to alert only on a change." A mistake with its repair is a better story than a perfect project.

---

[Section overview](README.md) · [Quick view](notes.md) | [Project 2: a tested image by CI](02-project-container-ci.md) →

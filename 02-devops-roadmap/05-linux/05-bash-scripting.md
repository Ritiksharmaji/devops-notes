# Bash scripting, the next level

> Part of **Linux** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

The basics (first lines, quotes, conditions, loops, functions, a report script) are in the notes for [AWS monitoring](../../05-aws/13-monitoring/README.md), on the page "Bash scripting for operations". This page goes on from there: **input, `case`, arrays, options, retries, locks and tests**.

## Exit codes are the interface

Other programs see only a number: **0 = good, 1–255 = bad**. CI, cron, systemd and Docker health checks all work with it.

| Code | Usual meaning |
|---|---|
| 0 | Success |
| 1 | General error |
| 2 | Wrong use, bad options |
| 126 / 127 | Not executable / command not found |
| 128 + n | Ended by signal n (137 = killed, 143 = terminated) |

```bash
check() { grep -q "$1" /etc/passwd; }          # the last command gives the exit code
if check root; then echo "root exists"; fi
check nobody-here || echo "exit code was $?"
```

```text
root exists
exit code was 1
```

## case

Better than a long `if … elif`:

```bash
action() {
  case "${1:-}" in
    start|up)   echo "starting" ;;
    stop|down)  echo "stopping" ;;
    v[0-9]*)    echo "deploying version $1" ;;
    "")         echo "no action given"; return 2 ;;
    *)          echo "unknown: $1"; return 2 ;;
  esac
}
action up
action v1.4.2
action fly || echo "code $?"
```

```text
starting
deploying version v1.4.2
unknown: fly
code 2
```

## Input

```bash
printf 'staging\nyes\n' > answers.txt
{
  read -r -p "Environment: " env
  read -r -p "Sure (yes/no)? " sure
} < answers.txt
echo "$env / $sure"

while IFS=, read -r name port; do             # read a CSV line by line
  echo "$name listens on $port"
done <<'CSV'
web,80
api,3000
CSV
```

```text
staging / yes
web listens on 80
api listens on 3000
```

`read -s` hides a password while typing. But a script for CI must **never ask**: use options or environment variables.

## Arrays

Use an array for lists and for options of a command. Then values with spaces stay whole.

```bash
servers=(web-1 web-2 "db main")
servers+=(cache)
echo "count: ${#servers[@]}, first: ${servers[0]}"
for s in "${servers[@]}"; do echo "- $s"; done

declare -A port=([web]=80 [api]=3000)         # like a Map (Bash 4 or newer)
for k in "${!port[@]}"; do echo "$k=${port[$k]}"; done | sort

args=(--retry 3 --max-time 5)
[[ "${DEBUG:-0}" == 1 ]] && args+=(--verbose)
echo curl "${args[@]}" https://example.com
```

```text
count: 4, first: web-1
- web-1
- web-2
- db main
- cache
api=3000
web=80
curl --retry 3 --max-time 5 https://example.com
```

## Work with text without other programs

```bash
f=/var/log/shop/app-2026-12-22.log.gz
echo "${f##*/}"          # file name       (cut the longest */ from the front)
echo "${f%/*}"           # folder          (cut the shortest /* from the end)
echo "${f%.gz}"          # without .gz
v=v1.4.2
echo "${v#v}" "${v^^}" "${v/1.4/1.5}" "${#v}"
```

```text
app-2026-12-22.log.gz
/var/log/shop
/var/log/shop/app-2026-12-22.log
1.4.2 V1.4.2 v1.5.2 6
```

Memory help: `#` is on the left of `$` on the keyboard and cuts at the **front**; `%` is on the right and cuts at the **end**.

## A complete script

A deploy script that shows the parts together: options, checks, a lock, a dry run, retries, clean-up and **atomic** switch with a link.

```bash
# file: deploy.sh
#!/usr/bin/env bash
set -euo pipefail

usage() {
  cat <<'TXT'
Usage: deploy.sh -v VERSION [-d DIR] [-n]
  -v  version to deploy, for example 1.4.2
  -d  target folder (default ./srv)
  -n  dry run: only show what would happen
TXT
}
log() { printf '%s [%s] %s\n' "$(date +%T)" "$1" "${*:2}" >&2; }
die() { log ERROR "$*"; exit 1; }
run() { if (( dry )); then log DRY "$*"; else "$@"; fi; }

retry() {                                   # retry COUNT COMMAND...
  local max=$1 n=1; shift
  until "$@"; do
    (( n >= max )) && return 1
    log WARN "try $n of $max failed: $*"
    sleep $(( n * n * ${RETRY_SLEEP:-1} ))
    n=$(( n + 1 ))
  done
}

version="" dir=./srv dry=0
while getopts ':v:d:nh' opt; do
  case "$opt" in
    v) version=$OPTARG ;;
    d) dir=$OPTARG ;;
    n) dry=1 ;;
    h) usage; exit 0 ;;
    *) usage >&2; exit 2 ;;
  esac
done
[[ "$version" =~ ^[0-9]+\.[0-9]+\.[0-9]+$ ]] || { usage >&2; exit 2; }

mkdir -p "$dir/releases"
exec 9> "$dir/.lock"
flock -n 9 || die "another deploy is running"

tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT

new="releases/$version"
[[ -e "$dir/$new" ]] && die "$version is already there"

echo "app $version" > "$tmp/app.txt"        # real life: download and check the build
run cp -r "$tmp" "$dir/$new"
run ln -sfn "$new" "$dir/current.new"
run mv -T "$dir/current.new" "$dir/current" # rename = switch in one step

health() { [[ -r "$dir/current/app.txt" ]]; }
if (( dry )); then log INFO "dry run finished"; exit 0; fi
retry 3 health || die "health check failed"
log INFO "$version is live"
```

```bash
chmod +x deploy.sh
./deploy.sh 2>&1 || echo "exit code $?"
echo; ./deploy.sh -v 1.4.2 -n 2>&1 | sed -E 's/^[0-9:]+ //; s#/tmp/tmp\.[A-Za-z0-9]+#/tmp/tmp.…#'
echo; ./deploy.sh -v 1.4.2 2>/dev/null; ./deploy.sh -v 1.5.0 2>/dev/null
readlink srv/current; cat srv/current/app.txt
./deploy.sh -v 1.5.0 2>&1 | cut -d' ' -f2- || true
```

```text
Usage: deploy.sh -v VERSION [-d DIR] [-n]
  -v  version to deploy, for example 1.4.2
  -d  target folder (default ./srv)
  -n  dry run: only show what would happen
exit code 2

[DRY] cp -r /tmp/tmp.… ./srv/releases/1.4.2
[DRY] ln -sfn releases/1.4.2 ./srv/current.new
[DRY] mv -T ./srv/current.new ./srv/current
[INFO] dry run finished

releases/1.5.0
app 1.5.0
[ERROR] 1.5.0 is already there
```

Rollback is one command: point `current` to the old release again.

| Part | Why |
|---|---|
| `getopts` | Standard for short options. `:` after a letter = needs a value |
| `[[ … =~ regex ]]` | Never use input before you checked it |
| `flock` | Two deploys at once can't happen |
| `run` | One place for the dry run |
| `trap … EXIT` | Cleans up after errors and Ctrl+C too |
| `mv -T` | Users see the old or the new version, never nothing |

## Do several things at once

```bash
pids=()
for s in web api db; do
  ( sleep 0.3; [[ $s != db ]] ) &             # db "fails"
  pids+=("$!")
done
failed=0
for p in "${pids[@]}"; do wait "$p" || failed=$((failed + 1)); done
echo "failed: $failed"
```

```text
failed: 1
```

A simple `wait` without a PID gives 0 even if jobs failed. So wait for each one.

## Holes in set -e

```bash
cat > trap.sh <<'SCRIPT'
set -euo pipefail
f() { local x=$(false); echo "local hides the error"; }
f
g() { local x; x=$(false); echo "you never see this"; }
g
echo "nor this"
SCRIPT
bash trap.sh || echo "stopped with code $?"
```

```text
local hides the error
stopped with code 1
```

Also: `(( n++ ))` returns 1 when `n` was 0 and then stops the script. Write `n=$(( n + 1 ))`.

## Quality

- **ShellCheck** in the editor and in CI finds most mistakes.
- `bash -x script.sh` shows each step. `PS4='+ line $LINENO: '` adds line numbers.
- Tests: **bats** is a test tool for Bash.
- **Idempotent** scripts can run twice without harm: `mkdir -p`, `ln -sfn`, `grep -q … || echo … >>`.

| Use Bash | Use Python or Go |
|---|---|
| Start commands, move files, under ~100 lines | JSON with structure, APIs, much logic, tests |

See [Programming](../02-programming/README.md).

## Common mistakes

- `for f in $(ls)`: breaks with spaces. Write `for f in *.log`.
- Secrets as arguments: everybody sees them in `ps`. Use a file or environment variable.
- `sh script.sh` for a Bash script. On Ubuntu `sh` is **dash**: no arrays, no `[[ ]]`.
- A cron script that works by hand but not in cron: cron has a short `PATH` and does not read `.bashrc`.

---
← [Text processing: grep, sed, awk and pipes](04-text-processing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Package management](06-package-management.md) →

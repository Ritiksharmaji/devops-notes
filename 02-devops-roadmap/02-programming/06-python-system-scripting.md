# Python: system scripting

> Part of **Programming for DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

This is where Python replaces long Bash scripts: paths, processes, command-line options and HTTP.

## `os`, `pathlib` and `shutil`

```bash
mkdir -p logs/old
for n in 1 2 3; do head -c $((n * 1000)) /dev/zero > logs/app-$n.log; done
touch -d '10 days ago' logs/app-1.log
```

```python
# file: files.py
import os, shutil, time
from pathlib import Path

logs = Path("logs")
print(logs / "app-1.log", logs.resolve().is_absolute())      # / joins paths

for p in sorted(logs.glob("*.log")):                         # rglob: also sub-folders
    print(p.name, p.stem, p.suffix, p.stat().st_size)

week = 7 * 24 * 3600
for p in logs.glob("*.log"):
    if time.time() - p.stat().st_mtime > week:
        shutil.move(p, logs / "old" / p.name)
        print("moved", p.name)

disk = shutil.disk_usage("/")
print("disk numbers:", disk.total > disk.free, "| CPUs known:", os.cpu_count() is not None)
print("git installed:", shutil.which("git") is not None)
print("HOME is", os.environ["HOME"], "| process id known:", os.getpid() > 0)
```

```bash
python3 files.py
```

```text
logs/app-1.log True
app-1.log app-1 .log 1000
app-2.log app-2 .log 2000
app-3.log app-3 .log 3000
moved app-1.log
disk numbers: True | CPUs known: True
git installed: True
HOME is /home/asha | process id known: True
```

Old code uses `os.path.join(a, b)` and `os.listdir()`. They still work. In new code, `pathlib` reads better.

| Task | Python |
|---|---|
| Create folders | `Path("a/b").mkdir(parents=True, exist_ok=True)` |
| Copy a file / a folder | `shutil.copy2(a, b)` / `shutil.copytree(a, b)` |
| Delete a file / a folder with content | `p.unlink(missing_ok=True)` / `shutil.rmtree(p)` |
| Make an archive | `shutil.make_archive("backup", "gztar", "logs")` |
| Temporary folder that disappears | `with tempfile.TemporaryDirectory() as d:` |

## `subprocess`: run other programs

One function is enough for most work: **`subprocess.run`**.

```python
# file: commands.py
import subprocess

r = subprocess.run(["df", "-h", "/"], capture_output=True, text=True, check=True)
print("mount:", r.stdout.splitlines()[1].split()[-1])

r = subprocess.run(["ls", "/nope"], capture_output=True, text=True)
print("exit code", r.returncode, "|", r.stderr.strip())

try:
    subprocess.run(["false"], check=True)
except subprocess.CalledProcessError as e:
    print("failed:", e)

try:
    subprocess.run(["sleep", "10"], timeout=0.5)
except subprocess.TimeoutExpired as e:
    print("too slow:", e.cmd)
```

```bash
python3 commands.py
```

```text
mount: /
exit code 2 | ls: cannot access '/nope': No such file or directory
failed: Command '['false']' returned non-zero exit status 1.
too slow: ['sleep', '10']
```

| Option | Why |
|---|---|
| A **list** of words | No shell, so spaces and `;` in a value are harmless |
| `check=True` | A failed command raises an error. Without it, failure is **silent** |
| `capture_output=True, text=True` | Get the output as text |
| `timeout=30` | Never hang forever |
| `input="..."` | Text for standard input |
| `cwd=`, `env=` | Other folder, other environment |

### Never build a shell command from input

```bash
python3 - <<'EOF'
import subprocess
name = "report.txt; echo HACKED"              # comes from a user or a file name
subprocess.run(f"ls {name}", shell=True, stderr=subprocess.DEVNULL)      # bad
r = subprocess.run(["ls", name], capture_output=True, text=True)         # good
print(r.stderr.strip())
EOF
```

```text
HACKED
ls: cannot access 'report.txt; echo HACKED': No such file or directory
```

With `shell=True`, the `;` started a second command. This is **command injection**, the shell version of SQL injection.

And before calling a program, ask if Python can do it alone: `shutil.move` instead of `mv`, `pathlib` instead of `find`. Fewer processes, better errors.

## `argparse`: a real command-line tool

```python
# file: cleanup.py
"""Delete old log files."""
import argparse, sys, time
from pathlib import Path

def main():
    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument("folder", type=Path, help="folder to clean")
    p.add_argument("-d", "--days", type=int, default=7, help="keep this many days (default: %(default)s)")
    p.add_argument("--delete", action="store_true", help="really delete; without it, only show")
    args = p.parse_args()

    if not args.folder.is_dir():
        print(f"error: {args.folder} is not a folder", file=sys.stderr)
        return 2

    limit = time.time() - args.days * 86400
    old = [f for f in sorted(args.folder.rglob("*.log")) if f.stat().st_mtime < limit]
    for f in old:
        print("delete" if args.delete else "would delete", f)
        if args.delete:
            f.unlink()
    print(f"{len(old)} old file(s)")
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

```bash
python3 cleanup.py --help
python3 cleanup.py logs
python3 cleanup.py logs --days 5 --delete
python3 cleanup.py /nope || echo "exit code $?"
python3 cleanup.py logs --days many || echo "exit code $?"
```

```text
usage: cleanup.py [-h] [-d DAYS] [--delete] folder

Delete old log files.

positional arguments:
  folder                folder to clean

options:
  -h, --help            show this help message and exit
  -d DAYS, --days DAYS  keep this many days (default: 7)
  --delete              really delete; without it, only show
would delete logs/old/app-1.log
1 old file(s)
delete logs/old/app-1.log
1 old file(s)
error: /nope is not a folder
exit code 2
usage: cleanup.py [-h] [-d DAYS] [--delete] folder
cleanup.py: error: argument -d/--days: invalid int value: 'many'
exit code 2
```

Help text, type checks and error messages came for free. Copy these habits from this small tool:

- **Dangerous things are off by default.** Without `--delete` it is a *dry run*.
- **Errors go to standard error**, results to standard output, so pipes stay clean.
- **Exit code**: 0 means fine, anything else means a problem. Pipelines, cron and Kubernetes only look at this number.

## HTTP without extra packages

```bash
mkdir -p www && echo '{"status": "ok", "version": "1.4.2"}' > www/health.json
(python3 -m http.server 8090 --directory www >/dev/null 2>&1 &)
curl -s --retry 10 --retry-connrefused --retry-delay 1 -o /dev/null localhost:8090
```

```python
# file: api.py
import json
import urllib.error
import urllib.request

def get_json(url, timeout=5):
    req = urllib.request.Request(url, headers={"Accept": "application/json"})
    with urllib.request.urlopen(req, timeout=timeout) as r:
        return r.status, json.load(r)

print(get_json("http://localhost:8090/health.json"))

for url in ("http://localhost:8090/missing", "http://localhost:9999/"):
    try:
        get_json(url)
    except urllib.error.HTTPError as e:        # the server answered with 4xx or 5xx
        print("HTTP", e.code, e.reason)
    except urllib.error.URLError as e:         # no answer at all
        print("no answer:", e.reason)
```

```bash
python3 api.py
```

```text
(200, {'status': 'ok', 'version': '1.4.2'})
HTTP 404 File not found
no answer: [Errno 111] Connection refused
```

The order matters: `HTTPError` is a child of `URLError`, so it must come first.

A POST adds `data=json.dumps(body).encode()` and the header `Content-Type: application/json` to the `Request`. For bigger work, most teams install **`requests`** or **`httpx`**; the code is shorter:

```python
# needs: pip install requests
import requests

r = requests.post("https://api.example.com/deploys",
                  json={"version": "1.4.2"},
                  headers={"Authorization": "Bearer ..."},   # read it from the environment
                  timeout=10)
r.raise_for_status()          # requests does NOT raise for 404 or 500 by itself
print(r.json())
```

**Always set a timeout.** `requests` has none by default, and a script that waits forever looks like a script that works.

## `logging` instead of `print`

```bash
python3 - <<'EOF' 2>&1
import logging, os
logging.basicConfig(level=os.environ.get("LOG_LEVEL", "INFO"),
                    format="%(levelname)s %(name)s: %(message)s")
log = logging.getLogger("backup")
log.debug("not shown at level INFO")
log.info("start, %d files", 3)
try:
    1 / 0
except ZeroDivisionError:
    log.error("step failed", exc_info=False)      # True adds the full trace
EOF
```

```text
INFO backup: start, 3 files
ERROR backup: step failed
```

Levels can be changed without touching the code, and the messages go to standard error.

## Common mistakes

- **`subprocess.run(...)` without `check=True`** and without looking at `returncode`.
- **`os.system("...")`.** Old: it uses a shell, and you don't get the output.
- **Relative paths in cron jobs.** Cron starts in another folder. Use `Path(__file__).parent` or full paths.
- **Secrets as command-line arguments.** Everybody on the machine sees them in `ps`. Use environment variables or a secret store.
- **No timeout** on HTTP or on commands.

---

← [Files, regex, JSON and YAML](05-python-files-and-formats.md) | [Section overview](README.md) · [Quick view](notes.md) | [Tool 1: log analyser](07-tool-log-analyser.md) →

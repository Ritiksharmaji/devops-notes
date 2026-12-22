# Python: files, regex, JSON and YAML

> Part of **Programming for DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Reading and writing files

```bash
cat > app.log <<'EOF'
2026-03-02 10:00:01 INFO  start port=8080
2026-03-02 10:00:05 ERROR db timeout after 30s
2026-03-02 10:01:12 WARN  slow request 2300ms
2026-03-02 10:02:40 ERROR db timeout after 30s
EOF
```

```python
# file: read_log.py
errors = 0
with open("app.log", encoding="utf-8") as f:      # closed by itself at the end
    for line in f:                                # one line at a time
        if " ERROR " in line:
            errors += 1
print("errors:", errors)

with open("report.txt", "w", encoding="utf-8") as f:
    f.write(f"errors: {errors}\n")                # no newline is added for you
    print("second line", file=f)                  # print can write to a file

with open("report.txt", "a") as f:                # a = append
    f.write("done\n")

print(open("report.txt").read(), end="")
```

```bash
python3 read_log.py
```

```text
errors: 2
errors: 2
second line
done
```

| Mode | Meaning |
|---|---|
| `"r"` | Read (default); error if missing |
| `"w"` | Write; **empties an existing file at once** |
| `"a"` | Add to the end |
| `"x"` | Create; error if it exists |
| `"b"` added: `"rb"` | Bytes instead of text (images, archives) |

**Loop over the file, don't call `.read()`**, when it may be big. The loop keeps one line in memory; `.read()` on a 10 GB log takes 10 GB.

For small files, `pathlib` is the shortest:

```bash
python3 - <<'EOF'
from pathlib import Path
p = Path("note.txt")
p.write_text("hello\n")
print(p.read_text().strip(), p.stat().st_size, "bytes")
EOF
```

```text
hello 6 bytes
```

### Write a config file safely

If the program or machine dies in the middle of a write, the file is half empty. Write to a new file, then rename it. On the same disk, the rename happens completely or not at all.

```bash
python3 - <<'EOF'
import os
from pathlib import Path

def write_safely(path, text):
    tmp = Path(f"{path}.tmp")
    with open(tmp, "w") as f:
        f.write(text)
        f.flush()
        os.fsync(f.fileno())       # really on the disk
    os.replace(tmp, path)          # swap in one step

write_safely("app.conf", "workers=4\n")
print(Path("app.conf").read_text(), end="")
EOF
```

```text
workers=4
```

## Regular expressions

The patterns are nearly the same as in JavaScript and Java. The module is `re`. Write patterns as **raw strings**, `r"..."`, so `\d` needs no double backslash as in Java.

| Function | Does |
|---|---|
| `re.search(p, text)` | First match anywhere, or `None` |
| `re.match(p, text)` | Only at the **start** |
| `re.fullmatch(p, text)` | The whole text must fit |
| `re.findall(p, text)` | List of all matches |
| `re.finditer(p, text)` | All matches, with groups |
| `re.sub(p, new, text)` | Replace |

```python
# file: rx.py
import re

LINE = re.compile(r"(?P<date>\S+) (?P<time>\S+) (?P<level>[A-Z]+) +(?P<text>.*)")

with open("app.log") as f:
    for line in f:
        m = LINE.match(line)
        if m and m["level"] == "WARN":
            print(m["time"], "->", m["text"])
            print(m.groupdict())

text = "from 10.0.0.5 to 10.0.0.9, password=hunter2 user=asha"
print(re.findall(r"\d+\.\d+\.\d+\.\d+", text))
print(re.sub(r"(password=)\S+", r"\1***", text))        # hide secrets in logs
print(bool(re.fullmatch(r"v\d+\.\d+\.\d+", "v1.4.2-beta")))
```

```bash
python3 rx.py
```

```text
10:01:12 -> slow request 2300ms
{'date': '2026-03-02', 'time': '10:01:12', 'level': 'WARN', 'text': 'slow request 2300ms'}
['10.0.0.5', '10.0.0.9']
from 10.0.0.5 to 10.0.0.9, password=*** user=asha
False
```

**Named groups**, `(?P<name>...)`, are worth the extra typing: `m["level"]` still works after somebody adds a group in front. (JavaScript and Java write `(?<name>...)`.)

Use the simplest tool: for "contains", use `in`; for "split at spaces", use `.split()`; for JSON or HTML, never a regex.

## JSON

| Python | JavaScript |
|---|---|
| `json.loads(text)` | `JSON.parse(text)` |
| `json.dumps(obj)` | `JSON.stringify(obj)` |
| `json.load(file)`, `json.dump(obj, file)` | The same with a file |

Remember: the **s** is for **string**. Objects become dicts, arrays lists, `null` becomes `None`.

Almost every cloud and container command can print JSON. That is much safer to read than columns.

```bash
cat > pods.json <<'EOF'
{"items": [
  {"metadata": {"name": "web-7d9"}, "status": {"phase": "Running", "restarts": 0}},
  {"metadata": {"name": "api-5c1"}, "status": {"phase": "Running", "restarts": 14}},
  {"metadata": {"name": "job-x2k"}, "status": {"phase": "Failed"}}
]}
EOF
python3 - <<'EOF'
import json
with open("pods.json") as f:
    pods = json.load(f)["items"]

for p in pods:
    name, status = p["metadata"]["name"], p["status"]
    if status["phase"] != "Running" or status.get("restarts", 0) > 5:
        print("look at:", name, status)

print(json.dumps({"checked": len(pods), "ok": None}, indent=2))
EOF
```

```text
look at: api-5c1 {'phase': 'Running', 'restarts': 14}
look at: job-x2k {'phase': 'Failed'}
{
  "checked": 3,
  "ok": null
}
```

## YAML

Kubernetes, Compose, GitHub Actions and Ansible all use YAML. Python has no YAML module of its own; the common package is **PyYAML** (`pip install PyYAML`, imported as `yaml`).

```bash
sudo apt-get update -qq
sudo apt-get install -y -qq python3-yaml >/dev/null 2>&1
cat > deploy.yaml <<'EOF'
kind: Deployment
metadata: {name: web}
spec:
  replicas: 2
---
kind: Service
metadata: {name: web}
EOF
python3 - <<'EOF'
import yaml
with open("deploy.yaml") as f:
    docs = list(yaml.safe_load_all(f))        # several documents, split by ---

docs[0]["spec"]["replicas"] = 5
print([d["kind"] for d in docs])
print(yaml.safe_dump_all(docs, sort_keys=False), end="")
EOF
```

```text
['Deployment', 'Service']
kind: Deployment
metadata:
  name: web
spec:
  replicas: 5
---
kind: Service
metadata:
  name: web
```

Two things to know:

- Use **`safe_load`**, never `yaml.load` with an unsafe loader on a file you don't trust. YAML can describe Python objects, and an unsafe loader may run code.
- PyYAML follows the old YAML 1.1 rules, where some words are not text:

```bash
python3 - <<'EOF'
import yaml
print(yaml.safe_load("country: NO\nanswer: on\nversion: 3.10\ntime: 12:30\nfixed: 'NO'"))
EOF
```

```text
{'country': False, 'answer': True, 'version': 3.1, 'time': 750, 'fixed': 'NO'}
```

Norway became `False`, version 3.10 became `3.1`, and the time became a number. **Put quotes around text that looks like something else.** Comments are lost when you load and write a file; to edit files written by hand, use `yq` or the package `ruamel.yaml`.

## CSV and TOML, in short

```bash
python3 - <<'EOF'
import csv, tomllib, sys
rows = [{"host": "web-1", "note": "slow, check"}, {"host": "db-1", "note": ""}]
w = csv.DictWriter(sys.stdout, fieldnames=["host", "note"], lineterminator="\n")
w.writeheader()
w.writerows(rows)                             # the comma gets quotes for you
print(tomllib.loads('[tool]\nname = "ops"\nport = 80'))      # read only, 3.11+
EOF
```

```text
host,note
web-1,"slow, check"
db-1,
{'tool': {'name': 'ops', 'port': 80}}
```

## Common mistakes

- **`open(path, "w")` on a file you wanted to read.** It is empty now. Read first, or write to a new file.
- **Forgetting `"\n"`** in `f.write`.
- **`json.load("file.json")`.** It wants an open file, not a name.
- **`re.match` when you want `re.search`.** `match` looks only at the start.
- **Printing a dict and calling it JSON.** Python prints single quotes and `None`; other tools can't read that. Use `json.dumps`.

---

← [Classes and errors](04-python-classes-and-errors.md) | [Section overview](README.md) · [Quick view](notes.md) | [System scripting](06-python-system-scripting.md) →

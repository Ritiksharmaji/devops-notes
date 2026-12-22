# Python: functions, modules and virtual environments

> Part of **Programming for DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Functions

```python
# file: functions.py
def disk_level(used, warn=80, crit=90):
    """Return 'ok', 'warning' or 'critical' for a percentage."""
    if used >= crit:
        return "critical"
    if used >= warn:
        return "warning"
    return "ok"

print(disk_level(85))
print(disk_level(85, warn=95))           # name the argument: easy to read


def split_host(address, default_port=80):
    host, _, port = address.partition(":")
    return host, int(port or default_port)      # two values, as a tuple

host, port = split_host("db.internal:5432")
print(host, port, split_host("web.internal"))


def run(*command, **options):            # like ...args; options is a dict
    print(command, options)

run("systemctl", "restart", "nginx", timeout=5)
args = ["ls", "-l"]
run(*args)                               # spread
```

```bash
python3 functions.py
```

```text
warning
ok
db.internal 5432 ('web.internal', 80)
('systemctl', 'restart', 'nginx') {'timeout': 5}
('ls', '-l') {}
```

| | JavaScript | Java | Python |
|---|---|---|---|
| Default value | `(x = 1)` | Overloads | `x=1` |
| Named arguments | Pass an object | No | Built in: `f(x=1)` |
| Several results | Array or object | A class or record | Tuple |
| Rest / varargs | `...args` | `String... args` | `*args`, `**kwargs` |
| Short function | `x => x + 1` | `x -> x + 1` | `lambda x: x + 1` (one expression only) |
| Nothing returned | `undefined` | `void` | `None` |

### Type hints

Hints make scripts easier to read and let editors and tools such as `mypy` find mistakes. **Python ignores them at run time.** It is like TypeScript types: a help, not a guard.

```bash
python3 - <<'EOF'
def retry_delays(tries: int, base: float = 1.0) -> list[float]:
    return [base * 2 ** n for n in range(tries)]

def find(name: str, hosts: dict[str, str]) -> str | None:
    return hosts.get(name)

print(retry_delays(4), find("db", {"web": "10.0.0.1"}))
print(retry_delays(2, "ab"))              # wrong type, but no complaint
EOF
```

```text
[1.0, 2.0, 4.0, 8.0] None
['ab', 'abab']
```

### The default value trap

A default is created **once**, when the function is defined. A list as default is therefore shared by all calls:

```bash
python3 - <<'EOF'
def add_bad(host, hosts=[]):
    hosts.append(host)
    return hosts

def add_good(host, hosts=None):
    hosts = [] if hosts is None else hosts
    hosts.append(host)
    return hosts

add_bad("web-1");  print("bad: ", add_bad("web-2"))
add_good("web-1"); print("good:", add_good("web-2"))
EOF
```

```text
bad:  ['web-1', 'web-2']
good: ['web-2']
```

## Modules and packages

A **module** is one `.py` file. A **package** is a folder of modules. There is no `export`: everything at the top level can be imported. A name with `_` at the start means "private, please".

```python
# file: ops/checks.py
"""Small checks used by several scripts."""

LIMIT = 80

def too_full(used: int) -> bool:
    return used > LIMIT

if __name__ == "__main__":       # only when started directly, not on import
    print("self-test:", too_full(81), too_full(10))
```

```bash
touch ops/__init__.py            # marks the folder as a package
cat > main.py <<'EOF'
import json                                  # whole module
from pathlib import Path                     # one name
from ops import checks                       # my own package
from ops.checks import too_full as is_full   # with a new name

print(json.dumps({"full": is_full(91), "limit": checks.LIMIT}))
print(Path("main.py").exists())
EOF
python3 main.py
python3 -m ops.checks            # run a module that is inside a package
```

```text
{"full": true, "limit": 80}
True
self-test: True False
```

**`if __name__ == "__main__":`** is the line you see in every tool. It lets one file be both a program and a library, so tests can import it without starting it.

Useful standard modules for DevOps:

| Module | For |
|---|---|
| `os`, `sys`, `pathlib`, `shutil` | System, paths, copying |
| `subprocess` | Running other programs |
| `json`, `csv`, `tomllib`, `re` | Data and text |
| `argparse`, `logging` | Command-line tools |
| `datetime`, `time` | Dates, waiting |
| `urllib.request`, `http.server`, `socket` | Network |
| `concurrent.futures` | Doing many things at once |
| `unittest` | Tests |

## Virtual environments

Node puts packages in `node_modules` of the project. Python by default has **one place for the whole system**, which the operating system itself uses. Two projects with different versions would fight, and you could break system tools.

So modern Linux distributions refuse a global install:

```bash
sudo apt-get update -qq
```

```bash
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -qq --no-install-recommends python3-venv python3-pip >/dev/null 2>&1
pip3 install requests 2>&1 | head -1 || true
```

```text
error: externally-managed-environment
```

Don't answer this with `--break-system-packages` or `sudo pip`. Create a **virtual environment**: a folder with its own Python link and its own packages.

```bash
python3 -m venv .venv
.venv/bin/pip install -q "PyYAML==6.0.3"
.venv/bin/python -c 'import yaml; print(yaml.safe_load("replicas: 3"))'
.venv/bin/pip freeze | tee requirements.txt
```

```text
{'replicas': 3}
PyYAML==6.0.3
```

| Node | Python |
|---|---|
| `node_modules/` | `.venv/` (put both in `.gitignore`) |
| `package.json` | `pyproject.toml`, or a simple `requirements.txt` |
| `package-lock.json` | `requirements.txt` with exact versions, or `uv.lock` |
| `npm ci` | `pip install -r requirements.txt` |
| `npx tool` | `pipx run tool` |

`source .venv/bin/activate` puts the environment first in your `PATH`, so `python` and `pip` mean the ones inside; `deactivate` leaves. In scripts, cron jobs and Dockerfiles skip this and call `.venv/bin/python` directly. In a container you often need no venv, because the container is already separate.

Many teams now use **uv**, one fast tool for Python versions, environments and lock files:

```bash
# no-run  (uv is not installed in the test container)
uv init my-tool && cd my-tool
uv add pyyaml              # writes pyproject.toml and uv.lock
uv run main.py             # creates the environment if needed, then runs
uv sync                    # make the environment match the lock file
```

Learn `venv` first: it is always there, and you will meet it on servers.

## Common mistakes

- **Committing `.venv/`.** Commit the list of packages, not the packages.
- **No versions in `requirements.txt`.** The build works today and fails next month.
- **A list or dict as default value.** Use `None`.
- **Code at the top level of a module** that connects to something. It runs on import. Put it in `main()`.
- **Forgetting `return`.** The function then gives `None`.

---

← [Strings and collections](02-python-strings-and-collections.md) | [Section overview](README.md) · [Quick view](notes.md) | [Classes and errors](04-python-classes-and-errors.md) →

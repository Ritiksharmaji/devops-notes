# Python: classes and errors

> Part of **Programming for DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Do I need classes for scripts?

Often not. Functions and dicts are enough for 100 lines. Classes help when data and actions belong together (a server that can be checked), and you must be able to **read** them, because libraries use them everywhere.

## A class

```python
# file: server.py
class Server:
    default_port = 22                     # shared by all, like static

    def __init__(self, name, ip):         # the constructor
        self.name = name                  # fields are created here
        self.ip = ip
        self._up = True                   # _ means: please don't touch

    def stop(self):
        self._up = False

    @property
    def status(self):                     # used like a field: s.status
        return "up" if self._up else "down"

    @classmethod
    def from_line(cls, line):             # a second way to create one
        name, ip = line.split()
        return cls(name, ip)

    def __str__(self):                    # toString
        return f"{self.name} ({self.ip}) is {self.status}"


class Database(Server):                   # extends Server
    default_port = 5432

    def __init__(self, name, ip, engine):
        super().__init__(name, ip)
        self.engine = engine

    def __str__(self):
        return super().__str__() + f", {self.engine}"


web = Server.from_line("web-1 10.0.0.5")
db = Database("db-1", "10.0.0.9", "postgres")
web.stop()
for s in (web, db):
    print(s, "port", s.default_port)
print(isinstance(db, Server))
```

```bash
python3 server.py
```

```text
web-1 (10.0.0.5) is down port 22
db-1 (10.0.0.9) is up, postgres port 5432
True
```

| Idea | Java | Python |
|---|---|---|
| This object | `this`, hidden | **`self`**, written as first parameter |
| Create | `new Server(...)` | `Server(...)` |
| Constructor | `Server(...)` | `__init__` |
| Private | `private` | Only a habit: `_name` |
| Getter | `getStatus()` | `@property` |
| Interface | `interface` | Not needed: if it has the method, it works (**duck typing**); `Protocol` or `abc` if you want it checked |
| Overloading | Yes | No: default values instead |
| Parents | One class | Several are possible; avoid it |

**The four OOP words in one line each.** *Encapsulation*: hide the inside behind methods. *Inheritance*: `Database` gets everything `Server` has. *Polymorphism*: the loop calls `print(s)` and each class answers in its way. *Abstraction*: the user of `status` does not know how it is stored.

## Dataclasses: the form you will use most

For "a thing with some fields", `@dataclass` writes `__init__`, the text form and `==` for you. It is close to a Java `record`.

```bash
python3 - <<'EOF'
from dataclasses import dataclass, field, asdict

@dataclass(frozen=True)          # frozen: can't be changed afterwards
class Check:
    name: str
    url: str
    timeout: float = 5.0
    tags: list[str] = field(default_factory=list)    # a new list for each object

a = Check("shop", "https://shop.example/health")
print(a)
print(a == Check("shop", "https://shop.example/health"), asdict(a)["timeout"])
try:
    a.timeout = 1
except Exception as e:
    print(type(e).__name__, e)
EOF
```

```text
Check(name='shop', url='https://shop.example/health', timeout=5.0, tags=[])
True 5.0
FrozenInstanceError cannot assign to field 'timeout'
```

## Errors (exceptions)

Automation spends its life with things that fail: a file is missing, a host does not answer. The form is the known `try / catch / finally`, with other words and one extra part.

```python
# file: errors.py
import json

def load(path):
    try:
        with open(path) as f:
            data = json.load(f)
    except FileNotFoundError:
        print(f"{path}: missing, using defaults")
        data = {}
    except json.JSONDecodeError as e:
        print(f"{path}: bad JSON in line {e.lineno}")
        raise SystemExit(2)                 # end the program with exit code 2
    else:
        print(f"{path}: loaded")            # only if nothing failed
    finally:
        print("done with", path)            # always
    return data

load("missing.json")
load("good.json")
load("bad.json")
```

```bash
echo '{"port": 80}' > good.json
echo '{"port": }' > bad.json
python3 errors.py || echo "exit code $?"
```

```text
missing.json: missing, using defaults
done with missing.json
good.json: loaded
done with good.json
bad.json: bad JSON in line 1
done with bad.json
exit code 2
```

| JavaScript / Java | Python |
|---|---|
| `catch (e)` | `except SomeError as e` |
| `throw new Error("x")` | `raise ValueError("x")` |
| `throw e` (again) | `raise` alone |
| Checked exceptions (Java) | Don't exist |
| – | `else`: runs when nothing failed |

### Your own error, and keeping the cause

```bash
python3 - <<'EOF'
class DeployError(Exception):
    """Something went wrong during a deployment."""

def read_version(text):
    try:
        return int(text)
    except ValueError as e:
        raise DeployError(f"version must be a number, got {text!r}") from e

try:
    read_version("v12")
except DeployError as e:
    print("deploy failed:", e)
    print("cause:", repr(e.__cause__))
EOF
```

```text
deploy failed: version must be a number, got 'v12'
cause: ValueError("invalid literal for int() with base 10: 'v12'")
```

### `with`: clean up, whatever happens

`with open(...) as f:` closes the file even after an error. It is the same idea as Java's *try-with-resources*. You can write your own in a few lines:

```bash
python3 - <<'EOF'
from contextlib import contextmanager

@contextmanager
def maintenance(host):
    print("maintenance ON ", host)
    try:
        yield                              # the with-block runs here
    finally:
        print("maintenance OFF", host)     # also after an error

try:
    with maintenance("web-1"):
        raise RuntimeError("update failed")
except RuntimeError as e:
    print("error:", e)
EOF
```

```text
maintenance ON  web-1
maintenance OFF web-1
error: update failed
```

### Retry with growing pauses

Networks fail for a moment. A retry with **exponential backoff** is one of the most used patterns in DevOps code:

```bash
python3 - <<'EOF'
import random, time

def retry(action, tries=4, base=0.1):
    for n in range(1, tries + 1):
        try:
            return action()
        except ConnectionError as e:
            if n == tries:
                raise                                  # give up, keep the error
            pause = base * 2 ** (n - 1)
            print(f"try {n} failed ({e}), wait {pause:.1f}s")
            time.sleep(pause + random.uniform(0, base / 10))

answers = iter([False, False, True])
def flaky():
    if not next(answers):
        raise ConnectionError("no answer")
    return "connected"

print(retry(flaky))
EOF
```

```text
try 1 failed (no answer), wait 0.1s
try 2 failed (no answer), wait 0.2s
connected
```

The small random part (**jitter**) keeps 100 clients from all trying again in the same moment. Retry only actions that are safe to repeat: reading, yes; "charge the customer", no.

## Common mistakes

- **`except:` or `except Exception: pass`.** The script "works" and hides every bug. Catch the exact error you expect.
- **Printing an error and going on.** The pipeline sees exit code 0 and stays green. End with `sys.exit(1)`.
- **Forgetting `self`** in the parameters or before a field.
- **A big `try` around everything.** Put only the line that can fail inside.
- **A class where a function is enough.** If it has only `__init__` and one method, it is a function.

---

← [Functions, modules, virtual environments](03-python-functions-and-modules.md) | [Section overview](README.md) · [Quick view](notes.md) | [Files, regex, JSON and YAML](05-python-files-and-formats.md) →

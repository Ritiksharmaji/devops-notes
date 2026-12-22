# Python basics, for people who know JavaScript or Java

> Part of **Programming for DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Why Python in DevOps

- It is on almost every Linux server, or one command away.
- The **standard library** is large: files, JSON, HTTP, processes, all without installing anything.
- Ansible is written in it, AWS has an official library (`boto3`), and most monitoring tools have a client.
- A colleague can read your script. That matters at 3 in the morning.

**Bash or Python?** Use Bash to glue a few commands together. Move to Python when you need real data structures, JSON, error handling, tests, or more than about 50 lines.

Each Python version gets five years of fixes. In December 2026 the supported ones are 3.11 to 3.15. Ubuntu 24.04 has 3.12, and these examples run there.

```bash
python3 --version
python3 -c 'print("hello from one line")'
```

```text
Python 3.12.3
hello from one line
```

The command is `python3`. Plain `python` may not exist. Python 2 ended in 2020; if a tutorial writes `print "hi"`, close it.

## The differences at a glance

| | JavaScript | Java | Python |
|---|---|---|---|
| Blocks | `{ }` | `{ }` | **Indentation** (4 spaces), after a `:` |
| Variable | `let x = 1` | `int x = 1;` | `x = 1` |
| Constant | `const` | `final` | Only a habit: `MAX = 5` |
| Nothing | `null`, `undefined` | `null` | `None` |
| Booleans | `true`, `&&`, `||`, `!` | same | `True`, `and`, `or`, `not` |
| Equal value | `===` | `.equals()` | `==` |
| Same object | `===` on objects | `==` on objects | `is` |
| Text with values | `` `Hi ${n}` `` | `String.format` | `f"Hi {n}"` |
| `"5" + 5` | `"55"` | `"55"` | **TypeError** |
| Else if | `else if` | `else if` | `elif` |
| Comment | `//` | `//` | `#` |
| Entry point | top of file | `main` method | top of file |

Python is **dynamically** typed like JavaScript (a name can point to anything), but **strongly** typed like Java (it does not quietly convert text to numbers).

## Input, output and types

```python
# file: types.demo.py
name = "web-1"          # str
cpus = 4                # int, no size limit
load = 3.2              # float
healthy = True          # bool
owner = None            # NoneType

print(name, cpus, load, healthy, owner)
print(type(load).__name__)

print(f"{name}: load {load / cpus:.1%} per CPU")     # format inside the braces
print(f"{load=}")                                    # handy for debugging
print(7 / 2, 7 // 2, 7 % 2, 2 ** 10)                 # / always gives a float
print("web" in name, 1 < cpus <= 8)                  # comparisons can be chained

port = "8080"           # input, env variables and arguments are always text
print(int(port) + 1)
```

```bash
python3 types.demo.py
```

```text
web-1 4 3.2 True None
float
web-1: load 80.0% per CPU
load=3.2
3.5 3 1 1024
True True
8081
```

For keyboard input there is `input("Name: ")`, which returns text. In automation you almost never use it: a script that waits for a person can't run in a pipeline. Take **arguments** and **environment variables** instead.

```bash
APP_PORT=9000 python3 -c '
import os
port = int(os.environ.get("APP_PORT", "8080"))    # second value = default
print("port", port)'
```

```text
port 9000
```

## Conditions

```python
# file: disk.py
used = 87

if used >= 90:
    level = "critical"
elif used >= 80:
    level = "warning"
else:
    level = "ok"
print(level)

# the short form, like  cond ? a : b
print("alert" if level != "ok" else "quiet")

# empty things are false: "", 0, None, [], {}
errors = []
if not errors:
    print("no errors")

# match: like switch, without fall-through (Python 3.10+)
status = 503
match status:
    case 200 | 204:
        print("fine")
    case 500 | 502 | 503 | 504:
        print("server side")
    case _:
        print("something else")
```

```bash
python3 disk.py
```

```text
warning
alert
no errors
server side
```

Watch out: in JavaScript an empty array is *truthy*, in Python an empty list is **false**.

## Loops

Python's `for` always goes over a collection, like `for...of` in JavaScript. There is no `for (i = 0; ...)`.

```python
# file: loops.py
servers = ["web-1", "web-2", "db-1"]

for s in servers:
    if s.startswith("db"):
        continue            # next one
    print("restart", s)

for i, s in enumerate(servers, start=1):      # index + value
    print(i, s)

for n in range(1, 4):       # 1, 2, 3: the end is not included
    print("try", n, end="; ")
print()

ports = [80, 80, 5432]
for s, p in zip(servers, ports):              # two lists side by side
    print(f"{s}:{p}", end=" ")
print()

tries = 0
while True:
    tries += 1              # there is no tries++
    if tries == 3:
        break
print("stopped after", tries)

for s in servers:
    if s == "cache-1":
        break
else:                       # runs only if there was no break
    print("cache-1 not found")
```

```bash
python3 loops.py
```

```text
restart web-1
restart web-2
1 web-1
2 web-2
3 db-1
try 1; try 2; try 3; 
web-1:80 web-2:80 db-1:5432 
stopped after 3
cache-1 not found
```

## Common mistakes

**Mixing text and numbers.** The most common error in the first week, because arguments and environment variables are text:

```bash
python3 -c 'print("port " + 8080)' || true
python3 -c 'print("9" > "10")'
```

```text
Traceback (most recent call last):
  File "<string>", line 1, in <module>
TypeError: can only concatenate str (not "int") to str
True
```

The second line is worse than the first: no error, only a wrong answer. Convert with `int()` as soon as the value enters your program.

- **Using `is` to compare values.** `is` asks "the same object?". Use it only with `None`: `if x is None`.
- **Mixing tabs and spaces.** Set your editor to 4 spaces.
- **Naming a file `json.py` or `http.py`.** Python then imports your file instead of the library.
- **Forgetting the `:`** after `if`, `for`, `def`.

---

[Section overview](README.md) · [Quick view](notes.md) | [Strings and collections](02-python-strings-and-collections.md) →

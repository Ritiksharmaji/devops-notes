# Python: strings and collections

> Part of **Programming for DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The four collections

Most DevOps scripts do the same thing: read lines, put them in a collection, count or filter, print.

| Type | Written | Like in JS / Java | Ordered | Can change | Use it for |
|---|---|---|---|---|---|
| **list** | `[1, 2]` | Array / `ArrayList` | Yes | Yes | A row of things |
| **tuple** | `(1, 2)` | – / `record` a little | Yes | **No** | A fixed group: `(host, port)` |
| **dict** | `{"a": 1}` | Object, Map / `LinkedHashMap` | Insertion order | Yes | Look up by key |
| **set** | `{1, 2}` | Set / `HashSet` | No | Yes | Unique values, comparing groups |

## Strings

A string can't be changed; methods return a new one, as in JavaScript and Java.

```python
# file: strings.py
line = "  2026-03-02 ERROR payment: timeout after 30s \n"

clean = line.strip()                       # remove spaces and newline at both ends
date, level, rest = clean.split(maxsplit=2)     # split on any spaces, at most twice
print(date, level, rest, sep=" | ")

print(clean[:10], clean[-3:])              # slice: from, to (not included)
print("ERROR" in clean, clean.count("t"))
print(level.lower(), rest.replace("30s", "60s"))
print(rest.removeprefix("payment: "))
print(",".join(["web-1", "web-2"]))        # join is a method of the separator

name, size = "web-1", 1536
print(f"|{name:<10}|{size:>8,}|{size / 1024:6.2f}|")   # columns: left, right, decimals

sql = """many
lines"""
print(sql.splitlines())
```

```bash
python3 strings.py
```

```text
2026-03-02 | ERROR | payment: timeout after 30s
2026-03-02 30s
True 4
error payment: timeout after 60s
timeout after 30s
web-1,web-2
|web-1     |   1,536|  1.50|
['many', 'lines']
```

`"/".join(items)` looks reversed if you come from JavaScript (`items.join("/")`). In Java it is `String.join("/", items)`, which is closer.

## Lists and slices

```python
# file: lists.py
hosts = ["web-1", "web-2"]
hosts.append("db-1")                 # push / add
hosts += ["cache-1"]
print(len(hosts), hosts[0], hosts[-1])     # -1 is the last one
print(hosts[1:3])                    # a slice is a new list

hosts.remove("db-1")                 # by value
last = hosts.pop()                   # by position, last by default
print(hosts, last)

sizes = [30, 5, 120]
print(sorted(sizes), sizes)          # sorted() makes a new list
sizes.sort(reverse=True)             # .sort() changes it and returns None
print(sizes, sum(sizes), max(sizes))

copy = hosts                         # the SAME list, second name
real_copy = hosts.copy()
hosts.append("web-9")
print(copy, real_copy)
```

```bash
python3 lists.py
```

```text
4 web-1 cache-1
['web-2', 'db-1']
['web-1', 'web-2'] cache-1
[5, 30, 120] [30, 5, 120]
[120, 30, 5] 155 120
['web-1', 'web-2', 'web-9'] ['web-1', 'web-2']
```

Numbers sort as numbers. JavaScript's `[30, 5, 120].sort()` gives `[120, 30, 5]`, because it compares text; that surprise does not exist here.

## Dictionaries

```python
# file: dicts.py
server = {"name": "web-1", "cpu": 4, "tags": ["prod", "eu"]}

print(server["name"])
print(server.get("memory"), server.get("memory", 8))   # no error, with a default
server["memory"] = 16
del server["tags"]

for key, value in server.items():
    print(f"{key} = {value}")

print("cpu" in server)               # looks at keys

defaults = {"cpu": 1, "region": "eu-west-1"}
print(defaults | server)             # merge, right side wins (3.9+)
```

```bash
python3 dicts.py
```

```text
web-1
None 8
name = web-1
cpu = 4
memory = 16
True
{'cpu': 4, 'region': 'eu-west-1', 'name': 'web-1', 'memory': 16}
```

`server["disk"]` on a missing key raises **`KeyError`**. JavaScript would give `undefined` and fail later in a strange place. Use `[]` when the key **must** exist, and `.get()` when it may be missing.

## Sets: comparing two groups

"Which servers are in the inventory but not in monitoring?" is one line:

```bash
python3 - <<'EOF'
inventory = {"web-1", "web-2", "db-1"}
monitored = {"web-1", "db-1", "old-7"}
print("not monitored:", sorted(inventory - monitored))
print("should be removed:", sorted(monitored - inventory))
print("both:", sorted(inventory & monitored))
EOF
```

```text
not monitored: ['web-2']
should be removed: ['old-7']
both: ['db-1', 'web-1']
```

## Comprehensions: map and filter in one line

| JavaScript | Python |
|---|---|
| `xs.map(x => x * 2)` | `[x * 2 for x in xs]` |
| `xs.filter(x => x > 5)` | `[x for x in xs if x > 5]` |
| `Object.fromEntries(...)` | `{k: v for k, v in pairs}` |
| `xs.some(...)`, `xs.every(...)` | `any(... for x in xs)`, `all(... for x in xs)` |

```bash
python3 - <<'EOF'
disks = {"/": 91, "/home": 40, "/var": 85}
full = [mount for mount, used in disks.items() if used > 80]
free = {mount: 100 - used for mount, used in disks.items()}
print(full, free)
print(any(used > 90 for used in disks.values()))
worst = max(disks, key=disks.get)          # key= says what to compare
print(worst, sorted(disks.items(), key=lambda pair: pair[1], reverse=True))
EOF
```

```text
['/', '/var'] {'/': 9, '/home': 60, '/var': 15}
True
/ [('/', 91), ('/var', 85), ('/home', 40)]
```

If a comprehension needs two lines to read, write a normal loop.

## The `collections` module

Three helpers replace most hand-written counting code.

| Class | Job |
|---|---|
| `Counter` | Counts things; `.most_common(3)` |
| `defaultdict` | A dict that creates a missing value by itself |
| `deque` | Fast at both ends; with `maxlen` it keeps only the last N |

```bash
python3 - <<'EOF'
from collections import Counter, defaultdict, deque

codes = [200, 200, 500, 404, 200, 500]
print(Counter(codes).most_common(2))

by_role = defaultdict(list)
for host in ["web-1", "db-1", "web-2"]:
    by_role[host.split("-")[0]].append(host)
print(dict(by_role))

last = deque(maxlen=3)                     # like tail -n 3
for n in range(1, 11):
    last.append(f"line {n}")
print(list(last))
EOF
```

```text
[(200, 3), (500, 2)]
{'web': ['web-1', 'web-2'], 'db': ['db-1']}
['line 8', 'line 9', 'line 10']
```

## Common mistakes

- **`x = items.sort()`** gives `None`. Use `sorted(items)`.
- **`{}` is an empty dict**, not a set. An empty set is `set()`.
- **Changing a list while looping over it** skips elements. Loop over `items.copy()` or build a new list.
- **`("a")` is not a tuple.** The comma makes it: `("a",)`.
- **Two names, one list.** `b = a` copies nothing. Use `a.copy()`.
- **Trusting the order of a set.** Sort it before printing, or your report changes on every run.

---

← [Python basics](01-python-basics.md) | [Section overview](README.md) · [Quick view](notes.md) | [Functions, modules, virtual environments](03-python-functions-and-modules.md) →

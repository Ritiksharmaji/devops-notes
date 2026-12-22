# Programming for DevOps — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Python basics](01-python-basics.md) | Indentation, `None`, `and/or/not`, f-strings; text and numbers never mix |
| 2 | [Collections](02-python-strings-and-collections.md) | list, tuple, dict, set, `Counter`; comprehensions replace map and filter |
| 3 | [Functions, modules](03-python-functions-and-modules.md) | Named arguments; one `.venv` per project |
| 4 | [Classes, errors](04-python-classes-and-errors.md) | `@dataclass`; catch the exact error; `with` cleans up |
| 5 | [Files, formats](05-python-files-and-formats.md) | Read line by line; `json`, `yaml.safe_load`, `re` |
| 6 | [System scripting](06-python-system-scripting.md) | `pathlib`, `subprocess.run([...], check=True)`, `argparse` |
| 7 | [Log analyser](07-tool-log-analyser.md) | Parse, count, report, exit code |
| 8 | [Health checker](08-tool-health-checker.md) | Parallel, timeout, retry, JSON |
| 9 | [Go basics](09-go-basics.md) | One binary; errors are return values |
| 10 | [Go types](10-go-types.md) | Slices, maps, structs + methods, small interfaces |
| 11 | [Go concurrency](11-go-concurrency.md) | Goroutines, channels, worker pool |

## Python cheat sheet

```text
# text
f"{name:<10}{pct:.1%}"          "a b".split()          ",".join(items)
# collections
d.get("k", 0)                   d | other              sorted(d.items(), key=lambda p: p[1])
[x.name for x in xs if x.up]    {k: v for k, v in ps}  Counter(xs).most_common(3)
# files
open(p).read()                  Path(p).write_text(t)  json.load(open(p))
```

```bash
# no-run  (templates)
python3 -m venv .venv                          # own packages for this project
.venv/bin/pip install -r requirements.txt
.venv/bin/pip freeze > requirements.txt
python3 -m http.server 8000                    # quick file server
python3 -m json.tool file.json                 # pretty-print and check JSON
python3 -m unittest -v
```

The skeleton of every command-line tool:

```python
import argparse, subprocess, sys

def main() -> int:
    p = argparse.ArgumentParser(description="What it does")
    p.add_argument("host")
    p.add_argument("--dry-run", action="store_true")
    args = p.parse_args()
    if args.dry_run:
        print("would ping", args.host)
        return 0
    r = subprocess.run(["ping", "-c", "1", args.host], capture_output=True, text=True, timeout=10)
    if r.returncode != 0:
        print("no answer", file=sys.stderr)
        return 1
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

## Go cheat sheet

```bash
# no-run  (templates)
go mod init example.com/tool        # new module
go run .                            # compile and start
go build -o tool .                  # one binary
GOOS=linux GOARCH=arm64 go build .  # for another system
go test ./...                       # all tests
gofmt -w . && go vet ./...          # format, find mistakes
go get example.com/lib@latest && go mod tidy
```

| Want | Write |
|---|---|
| New variable | `x := 1` |
| Grow a slice | `xs = append(xs, x)` |
| Is the key there? | `v, ok := m[k]` |
| Check an error | `if err != nil { return fmt.Errorf("open: %w", err) }` |
| Clean up | `defer f.Close()` |
| Parallel, then wait | `wg.Go(func() { ... }); wg.Wait()` |
| Limit time | `select { case v := <-ch: ... case <-time.After(d): ... }` |

## The same idea in four languages

| Idea | JavaScript | Java | Python | Go |
|---|---|---|---|---|
| Nothing | `null` / `undefined` | `null` | `None` | `nil` / zero value |
| List | Array | `List` | list | slice |
| Key-value | Object, `Map` | `Map` | dict | map |
| Error | `throw` | `throw` | `raise` | `return err` |
| Clean up | `finally` | try-with-resources | `with` | `defer` |
| Many at once | `Promise.all` | Threads, executor | `ThreadPoolExecutor` | goroutines + channel |
| Packages | npm | Maven | pip, uv | go modules |

## Which one when

| Task | Use |
|---|---|
| Three commands in a row | Bash |
| JSON, APIs, reports, more than 50 lines | Python |
| One file for all systems, agents, operators | Go |

## Traps to remember

- Arguments and environment variables are **text**: `int(...)` first.
- `items.sort()` returns `None`; a default `[]` is shared by all calls.
- `subprocess.run` without `check=True` hides failures; `shell=True` with input is an injection.
- Never `pip install` into the system Python. Use a venv.
- `open(p, "w")` empties the file at once.
- YAML: `NO`, `on`, `3.10` need quotes. Always `safe_load`.
- HTTP calls without a **timeout** can hang forever, in Python `requests` and in Go's default client.
- Go: capital letter = public, also for JSON fields. Map order is random. `main` does not wait for goroutines.

### One line to remember

**A good tool has options, a timeout, a clear message on standard error, and an honest exit code.**

## Practice questions

**1. When do you choose Python over Bash?**

<details><summary>Answer</summary>

When the script needs data structures, JSON or an API, real error handling or tests, or grows past about 50 lines. For running a few commands in order, Bash is shorter.

</details>

**2. What is a virtual environment, and why not `sudo pip install`?**

<details><summary>Answer</summary>

A folder with its own packages for one project. A global install can break tools of the operating system, and two projects can't have different versions. Modern Debian and Ubuntu refuse it with "externally-managed-environment".

</details>

**3. Your Python script deploys with `subprocess.run(["./deploy.sh"])`. The deployment failed, but the pipeline is green. Why?**

<details><summary>Answer</summary>

`run` does not raise an error for a non-zero exit code. Add `check=True`, or look at `returncode` and end with `sys.exit(1)`.

</details>

**4. How do you count the most common error in a 20 GB log?**

<details><summary>Answer</summary>

Loop over the open file line by line, pick the message with a regex or `split`, and put it in a `Counter`; then `most_common(1)`. Only the counters are in memory. Don't use `.read()` or `.readlines()`.

</details>

**5. Python has the GIL. Is a thread pool useless for a health checker?**

<details><summary>Answer</summary>

No. The checker mostly waits for the network, and a waiting thread releases the lock. The GIL is a limit for calculations; use processes there.

</details>

**6. How does Go handle errors, and what is `%w`?**

<details><summary>Answer</summary>

Functions return an `error` as last value, and the caller checks `if err != nil`. `fmt.Errorf("read config: %w", err)` adds context and keeps the original inside, so `errors.Is` and `errors.As` still find it.

</details>

**7. What is the difference between a value receiver and a pointer receiver?**

<details><summary>Answer</summary>

A value receiver works on a copy, so changes are lost. A pointer receiver works on the original, and avoids copying a big struct.

</details>

**8. You must check 10 000 URLs in Go. Why not one goroutine for each?**

<details><summary>Answer</summary>

Goroutines are cheap, but connections, open files and the target servers are not. Use a worker pool: a fixed number of goroutines read URLs from a jobs channel and send to a results channel.

</details>

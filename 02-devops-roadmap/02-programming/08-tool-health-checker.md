# Tool 2: a health checker in Python

> Part of **Programming for DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The task

Check a list of services at once and say which are healthy. It should be useful after a deployment ("wait until the new version answers") and in a cron job ("tell me when something is down").

What makes a checker good:

| Need | Solution here |
|---|---|
| One slow service must not delay the others | Check in parallel, with a timeout |
| One lost packet must not wake anybody | Retry before saying "down" |
| "200 OK" can still be an error page | Also check the content, if wanted |
| Other tools must understand the result | Exit code and JSON |
| Adding a service must be easy | A config file, not code |

## Three services to test with

A small server plays a healthy, a broken and a slow service, and one that works only at the third try:

```python
# file: fake.py
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

calls = 0

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        global calls
        code, body = 200, b'{"status": "ok"}'
        if self.path == "/broken":
            code, body = 503, b"database down"
        elif self.path == "/slow":
            time.sleep(3)
        elif self.path == "/starting":
            calls += 1
            if calls < 3:
                code, body = 503, b"starting"
        self.send_response(code)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        try:
            self.wfile.write(body)
        except BrokenPipeError:
            pass                       # the client did not wait

    def log_message(self, *args):
        pass                           # quiet

ThreadingHTTPServer(("127.0.0.1", 8070), Handler).serve_forever()
```

```bash
(python3 fake.py >/dev/null 2>&1 &)
curl -s --retry 10 --retry-connrefused --retry-delay 1 localhost:8070/ && echo
cat > services.json <<'EOF'
[
  {"name": "shop",     "url": "http://localhost:8070/health", "contains": "\"ok\""},
  {"name": "payment",  "url": "http://localhost:8070/broken"},
  {"name": "search",   "url": "http://localhost:8070/slow", "timeout": 1},
  {"name": "worker",   "url": "http://localhost:8070/starting"},
  {"name": "old-site", "url": "http://localhost:9999/"}
]
EOF
```

```text
{"status": "ok"}
```

## The tool

```python
# file: healthcheck.py
#!/usr/bin/env python3
"""Check HTTP services from a JSON file. Exit code: 0 all healthy, 1 something is down, 2 bad config."""
import argparse
import json
import sys
import time
import urllib.error
import urllib.request
from concurrent.futures import ThreadPoolExecutor
from dataclasses import asdict, dataclass

@dataclass(frozen=True)
class Service:
    name: str
    url: str
    timeout: float = 5.0
    contains: str = ""

@dataclass(frozen=True)
class Result:
    name: str
    ok: bool
    detail: str
    ms: int
    tries: int

def try_once(s: Service) -> tuple[bool, str]:
    try:
        with urllib.request.urlopen(s.url, timeout=s.timeout) as r:
            body = r.read(100_000).decode(errors="replace")
            if s.contains not in body:
                return False, f"HTTP {r.status}, but text {s.contains!r} not found"
            return True, f"HTTP {r.status}"
    except urllib.error.HTTPError as e:
        return False, f"HTTP {e.code}"
    except TimeoutError:
        return False, f"no answer in {s.timeout:g}s"
    except urllib.error.URLError as e:
        return False, f"no connection: {e.reason}"
    except OSError as e:                      # e.g. connection cut in the middle
        return False, f"connection error: {e}"

def check(s: Service, retries: int, pause: float) -> Result:
    for n in range(1, retries + 2):
        start = time.monotonic()
        ok, detail = try_once(s)
        ms = round((time.monotonic() - start) * 1000)
        if ok or n > retries:
            return Result(s.name, ok, detail, ms, n)
        time.sleep(pause)

def main() -> int:
    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument("config")
    p.add_argument("--retries", type=int, default=2)
    p.add_argument("--pause", type=float, default=0.5, help="seconds between tries")
    p.add_argument("--json", action="store_true")
    args = p.parse_args()

    try:
        with open(args.config) as f:
            services = [Service(**item) for item in json.load(f)]
    except (OSError, ValueError, TypeError) as e:
        print(f"bad config: {e}", file=sys.stderr)
        return 2

    with ThreadPoolExecutor(max_workers=20) as pool:
        results = list(pool.map(lambda s: check(s, args.retries, args.pause), services))

    if args.json:
        print(json.dumps([asdict(r) for r in results], indent=2))
    else:
        for r in results:
            print(f"{'OK  ' if r.ok else 'DOWN'} {r.name:<10}{r.ms:>6} ms  tries: {r.tries}  {r.detail}")
        print(f"{sum(r.ok for r in results)}/{len(results)} healthy")
    return 0 if all(r.ok for r in results) else 1

if __name__ == "__main__":
    sys.exit(main())
```

```bash
start=$(date +%s)
python3 healthcheck.py services.json || echo "exit code $?"
echo "all together: about $(( $(date +%s) - start )) seconds"
```

```text
OK   shop          41 ms  tries: 1  HTTP 200
DOWN payment        1 ms  tries: 3  HTTP 503
DOWN search      1003 ms  tries: 3  no answer in 1s
OK   worker         1 ms  tries: 3  HTTP 200
DOWN old-site       0 ms  tries: 3  no connection: [Errno 111] Connection refused
2/5 healthy
exit code 1
all together: about 4 seconds
```

Read the result:

- `worker` needed three tries and is healthy. Without the retry, this would be a false alarm.
- `search` was tried three times with 1 second each. The other services did not wait for it: the total time is that of the **slowest** one, not the sum.
- `old-site`: "connection refused" means the machine answers, but nothing listens on the port. A timeout would point to a firewall or an overloaded service.

## How the parallel part works

`ThreadPoolExecutor` starts up to 20 threads. `pool.map` gives each service to a thread, and returns the results **in the order of the input**. In JavaScript you would write `Promise.all(services.map(check))`.

Python threads don't make *calculations* faster in the normal build: a lock, the **GIL**, lets one thread run Python code at a time. But waiting for a network does not hold the lock, so threads are perfect here.

| Work | Use |
|---|---|
| Waiting (HTTP, databases, SSH), up to some hundred at once | Threads |
| Waiting, thousands at once | `asyncio` |
| Calculating on several CPUs | `ProcessPoolExecutor`, or a Go program |

## Use it

**After a deployment**, as a smoke test:

```bash
echo '[{"name": "shop", "url": "http://localhost:8070/health"}]' > smoke.json
if python3 healthcheck.py smoke.json --retries 10 --pause 1; then echo "deployment ok"; else echo "roll back"; fi
```

```text
OK   shop          15 ms  tries: 1  HTTP 200
1/1 healthy
deployment ok
```

**With other tools**, through JSON:

```bash
python3 healthcheck.py services.json --retries 0 --json | jq -r '.[] | select(.ok | not) | .name' || true
```

```text
payment
search
old-site
```

**A typo in the config** gives a clear message and its own exit code, so "the checker is broken" is not mixed up with "the service is down":

```bash
echo '[{"name": "shop", "link": "http://x"}]' > wrong.json
python3 healthcheck.py wrong.json || echo "exit code $?"
```

```text
bad config: Service.__init__() got an unexpected keyword argument 'link'
exit code 2
```

**Every five minutes with cron:**

```text
*/5 * * * * /usr/bin/python3 /opt/ops/healthcheck.py /opt/ops/services.json || /opt/ops/send-alert.sh
```

## Limits

- It runs on **one machine**. If that machine or its network is down, you hear nothing. Run checks from outside your own system.
- It has no memory: no history, no "down since", no graph. Prometheus with the **blackbox exporter**, Uptime Kuma or a cloud service do that. See [Monitoring](../08-monitoring/README.md).
- The URLs in the config are trusted. Never let strangers fill it in: your server would open any address they want (this attack is called **SSRF**).

## Try it yourself

1. Add a check that the TLS certificate is valid for 14 more days (`ssl`, `socket`).
2. Send a message to a chat webhook, but only when the state **changes**. Keep the last state in a JSON file.
3. Write the same tool in Go. The [last topic](11-go-concurrency.md) shows how.

---

← [Tool 1: log analyser](07-tool-log-analyser.md) | [Section overview](README.md) · [Quick view](notes.md) | [Go basics](09-go-basics.md) →

# Tool 1: a log analyser in Python

> Part of **Programming for DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The task

"The shop was slow and gave errors around ten. What happened?" You have an nginx access log with thousands of lines. The tool should answer in one second: how many requests, how many errors, **when**, **which path**, **which client**, and how slow.

It must also work in a pipeline: read a file **or** standard input, print JSON on request, and end with an exit code when the error rate is too high.

```text
access.log --+
             +--> parse line --> count --> report (text or JSON) --> exit code 0 / 1
stdin -------+       |
                     +--> lines that don't fit are counted, not hidden
```

## Test data

A small generator creates a log with a known problem: `/api/pay` fails between 10:05 and 10:09. A fixed `seed` gives the same "random" data on every run.

```python
# file: make_log.py
import random
random.seed(7)
paths = ["/", "/", "/products", "/api/cart", "/api/pay"]
for i in range(2000):
    minute = i * 20 // 2000                      # 20 minutes of traffic
    path = random.choice(paths)
    bad = path == "/api/pay" and 5 <= minute < 10 and random.random() < 0.7
    status = 502 if bad else random.choices([200, 304, 404], [90, 7, 3])[0]
    ms = random.uniform(2.5, 4) if bad else random.uniform(0.01, 0.3)
    ip = f"203.0.113.{random.randint(1, 40)}"
    print(f'{ip} - - [02/Mar/2026:10:{minute:02}:{i % 60:02} +0000] '
          f'"GET {path}?id={i} HTTP/1.1" {status} 512 "-" "curl/8.5" {ms:.3f}')
print("this line is broken")
```

```bash
python3 make_log.py > access.log
wc -l < access.log
head -2 access.log
```

```text
2001
203.0.113.4 - - [02/Mar/2026:10:00:00 +0000] "GET /products?id=0 HTTP/1.1" 304 512 "-" "curl/8.5" 0.124
203.0.113.38 - - [02/Mar/2026:10:00:01 +0000] "GET /?id=1 HTTP/1.1" 200 512 "-" "curl/8.5" 0.037
```

This is nginx's common `combined` format plus `$request_time` (seconds) at the end. The time is **not** in the default format; you add it with `log_format`. Do that on your servers: without it, a log can't tell you what was slow.

## The tool

```python
# file: loganalyse.py
#!/usr/bin/env python3
"""Summarise an nginx access log (combined format, optional request time at the end)."""
import argparse
import json
import re
import sys
from collections import Counter, defaultdict

LINE = re.compile(
    r'(?P<ip>\S+) \S+ \S+ \[(?P<time>[^\]]+)\] '
    r'"(?P<method>[A-Z]+) (?P<path>\S+) [^"]*" '
    r'(?P<status>\d{3}) (?P<size>\d+|-) "[^"]*" "[^"]*"'
    r'(?: (?P<secs>\d+\.\d+))?'
)

def percentile(values, p):
    """Value that p percent of the requests stay under."""
    if not values:
        return None
    values = sorted(values)
    return values[min(len(values) - 1, int(len(values) * p / 100))]

def analyse(lines):
    total = broken = 0
    status, ips, bad_paths, bad_minutes = Counter(), Counter(), Counter(), Counter()
    times = defaultdict(list)
    for line in lines:
        m = LINE.match(line)
        if not m:
            broken += 1
            continue
        total += 1
        path = m["path"].split("?")[0]            # /pay?id=1 and /pay?id=2 are one path
        status[m["status"][0] + "xx"] += 1
        ips[m["ip"]] += 1
        if m["secs"]:
            times[path].append(float(m["secs"]))
        if m["status"].startswith("5"):
            bad_paths[path] += 1
            bad_minutes[m["time"][12:17]] += 1    # "02/Mar/2026:10:05:33 +0000" -> 10:05
    return {
        "requests": total,
        "unreadable_lines": broken,
        "status": dict(sorted(status.items())),
        "error_rate": round(100 * status["5xx"] / total, 2) if total else 0.0,
        "error_paths": dict(bad_paths.most_common(5)),
        "error_minutes": dict(sorted(bad_minutes.items())),
        "top_clients": dict(ips.most_common(3)),
        "p95_seconds": {p: percentile(t, 95) for p, t in sorted(times.items())},
    }

def show(r):
    print(f"requests    {r['requests']}  (unreadable lines: {r['unreadable_lines']})")
    print("status     ", "  ".join(f"{k}: {v}" for k, v in r["status"].items()))
    print(f"error rate  {r['error_rate']}%")
    print("top clients", "  ".join(f"{k} ({v})" for k, v in r["top_clients"].items()))
    print("\np95 time per path")
    for path, secs in r["p95_seconds"].items():
        print(f"  {path:<12}{secs:>7.3f}s   5xx: {r['error_paths'].get(path, 0)}")
    if r["error_minutes"]:
        print("\n5xx per minute")
        for minute, n in r["error_minutes"].items():
            print(f"  {minute} {n:>4} {'#' * min(n, 50)}")

def main():
    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument("file", nargs="?", default="-", help="log file (default: standard input)")
    p.add_argument("--json", action="store_true", help="print JSON")
    p.add_argument("--max-error-rate", type=float, metavar="PCT", help="exit 1 above this")
    args = p.parse_args()

    try:
        if args.file == "-":
            result = analyse(sys.stdin)
        else:
            with open(args.file, errors="replace") as f:
                result = analyse(f)
    except OSError as e:
        print(f"error: {e}", file=sys.stderr)
        return 2
    if result["requests"] == 0:
        print("error: no readable lines", file=sys.stderr)
        return 2
    print(json.dumps(result, indent=2)) if args.json else show(result)
    if args.max_error_rate is not None and result["error_rate"] > args.max_error_rate:
        print(f"error rate {result['error_rate']}% is above {args.max_error_rate}%", file=sys.stderr)
        return 1
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

```bash
python3 loganalyse.py access.log
```

```text
requests    2000  (unreadable lines: 1)
status      2xx: 1709  3xx: 142  4xx: 84  5xx: 65
error rate  3.25%
top clients 203.0.113.6 (68)  203.0.113.31 (66)  203.0.113.16 (61)

p95 time per path
  /             0.279s   5xx: 0
  /api/cart     0.289s   5xx: 0
  /api/pay      3.577s   5xx: 65
  /products     0.284s   5xx: 0

5xx per minute
  10:05   17 #################
  10:06    9 #########
  10:07   12 ############
  10:08   17 #################
  10:09   10 ##########
```

The answer to the question is now visible: `/api/pay` failed from 10:05 to 10:09, and its p95 was over 3 seconds, so something behind it timed out. The other paths are healthy, so it is not nginx or the whole server. Next step: the log of the payment service at 10:05.

## Use it with other tools

```bash
grep '10:0[5-9]:' access.log | python3 loganalyse.py --json | jq -c '{requests, error_rate, error_paths}'
python3 loganalyse.py access.log --max-error-rate 2 >/dev/null || echo "exit code $?"
echo garbage | python3 loganalyse.py || echo "exit code $?"
```

```text
{"requests":500,"error_rate":13.0,"error_paths":{"/api/pay":65}}
error rate 3.25% is above 2.0%
exit code 1
error: no readable lines
exit code 2
```

In a pipeline or cron job, the exit code is what matters: `loganalyse.py access.log --max-error-rate 2 || send-alert`.

## Test it

The work is in `analyse()`, which takes any list of lines and returns a dict. No file, no printing, so it is easy to test:

```python
# file: test_loganalyse.py
import unittest
from loganalyse import analyse, percentile

def line(path="/", status=200, secs="0.100"):
    return f'10.0.0.1 - - [02/Mar/2026:10:05:33 +0000] "GET {path} HTTP/1.1" {status} 5 "-" "x" {secs}'

class AnalyseTest(unittest.TestCase):
    def test_counts_errors_by_path_without_query(self):
        r = analyse([line("/pay?id=1", 502), line("/pay?id=2", 500), line()])
        self.assertEqual(r["error_paths"], {"/pay": 2})
        self.assertEqual(r["error_minutes"], {"10:05": 2})

    def test_broken_lines_are_counted(self):
        r = analyse(["nonsense", line()])
        self.assertEqual((r["requests"], r["unreadable_lines"]), (1, 1))

    def test_time_is_optional(self):
        r = analyse([line().rsplit(" ", 1)[0]])
        self.assertEqual((r["requests"], r["p95_seconds"]), (1, {}))

    def test_percentile(self):
        self.assertEqual(percentile(list(range(100)), 95), 95)
        self.assertIsNone(percentile([], 95))
```

```bash
python3 -m unittest -v 2>&1 | sed -E 's/in [0-9.]+s/in …s/'
```

```text
test_broken_lines_are_counted (test_loganalyse.AnalyseTest.test_broken_lines_are_counted) ... ok
test_counts_errors_by_path_without_query (test_loganalyse.AnalyseTest.test_counts_errors_by_path_without_query) ... ok
test_percentile (test_loganalyse.AnalyseTest.test_percentile) ... ok
test_time_is_optional (test_loganalyse.AnalyseTest.test_time_is_optional) ... ok

----------------------------------------------------------------------
Ran 4 tests in …s

OK
```

Many teams use **pytest**, which needs less text (`assert a == b`). The idea is the same.

## Why it is written this way

- **It reads line by line.** The counters stay small, whatever the size of the log. Only the times are kept in memory; for huge logs, use buckets as Prometheus histograms do.
- **Broken lines are counted.** If the format changes one day, you see "unreadable lines: 90000" and not a happy "0 errors".
- **p95, not average.** 95 % of the requests are faster than this value. An average hides the slow ones.
- **One parser for all.** Adding a report means adding a counter.

## When not to write this

For one question, one line is enough:

```bash
awk '$9 >= 500 {split($7, p, "?"); print p[1]}' access.log | sort | uniq -c | sort -rn
```

```text
65 /api/pay
```

And for many servers, send the logs to Loki, Elasticsearch or CloudWatch, and ask there. See [Monitoring](../08-monitoring/README.md). A small tool is right for one server, one incident, or a check in a pipeline.

## Try it yourself

1. Add `--since 10:05` to look at later lines only.
2. Read `.gz` files too (`gzip.open(path, "rt")`), because old logs are compressed.
3. Warn when one client makes more than 20 % of all requests.

---

← [System scripting](06-python-system-scripting.md) | [Section overview](README.md) · [Quick view](notes.md) | [Tool 2: health checker](08-tool-health-checker.md) →

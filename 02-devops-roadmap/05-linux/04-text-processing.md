# Text processing: grep, sed, awk and pipes

> Part of **Linux** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The idea

Logs, configs and command output are text. Small tools do one thing each, and **pipes** connect them. With six or seven tools you can answer most questions about a log without any monitoring system.

An access log to work with (format: IP, time, method, path, status, milliseconds):

```bash
cat > access.log <<'LOG'
10.0.0.5 09:00:01 GET /home 200 12
10.0.0.7 09:00:02 GET /api/orders 200 85
10.0.0.5 09:00:03 POST /api/orders 201 140
10.0.0.9 09:00:04 GET /api/orders 500 2100
10.0.0.9 09:00:05 GET /api/orders 502 3005
10.0.0.7 09:01:01 GET /admin 403 5
10.0.0.9 09:01:02 GET /api/orders 500 1980
10.0.0.5 09:01:03 GET /home 200 10
LOG
wc -l access.log
```

```text
8 access.log
```

## grep: choose lines

```bash
grep " 500 " access.log
grep -cE ' 5[0-9]{2} ' access.log          # -c counts, -E = extended regex
grep -v "/api" access.log | head -2        # -v = lines WITHOUT it
grep -oE '^[0-9.]+' access.log | head -2   # -o = only the matching part
```

```text
10.0.0.9 09:00:04 GET /api/orders 500 2100
10.0.0.9 09:01:02 GET /api/orders 500 1980
3
10.0.0.5 09:00:01 GET /home 200 12
10.0.0.7 09:01:01 GET /admin 403 5
10.0.0.5
10.0.0.7
```

| Option | Use |
|---|---|
| `-i` | Ignore upper and lower case |
| `-n` | Line number |
| `-r` | All files in a folder |
| `-l` | Only file names |
| `-A 3 -B 3` | 3 lines after and before (good for stack traces) |
| `-F` | Plain text, no regex: `grep -F "a.b[0]"` |
| `-q` | No output, only the exit code, for `if` |

`grep` ends with code 1 if it finds nothing. In a script with `set -e` this stops the script; add `|| true` if "nothing" is fine.

`zgrep` searches in `.gz` files, so also in rotated logs.

**Regex in short:** `.` any character, `*` zero or more, `+` one or more, `^` start, `$` end, `[0-9]` one digit, `(a|b)` a or b, `\.` a real dot.

## sort, uniq, cut, tr

The classic "top ten" pipe:

```bash
cut -d' ' -f1 access.log | sort | uniq -c | sort -rn
```

```text
      3 10.0.0.9
      3 10.0.0.5
      2 10.0.0.7
```

Read it: take column 1, sort, count equal neighbours, sort by number. **`uniq` sees only neighbours, so `sort` must come first.**

| Tool | Use |
|---|---|
| `sort -n`, `-r`, `-h`, `-k2` | As numbers; reverse; `2K 1M`; by column 2 |
| `cut -d, -f2` | Column 2, separated by commas |
| `tr 'a-z' 'A-Z'`, `tr -d '\r'` | Change or delete characters |
| `column -t` | Nice columns |
| `paste`, `join`, `comm` | Put files together, compare lists |

## awk: columns and sums

`awk 'condition { action }'` runs for each line. `$1` is the first column, `$NF` the last, `NR` the line number.

```bash
awk '$5 >= 500 {print $2, $4, $5}' access.log          # filter on a number
awk '{n[$5]++} END {for (s in n) print s, n[s]}' access.log | sort
awk '{sum[$4]+=$6; n[$4]++}
     END {for (p in sum) printf "%-12s %6.1f ms  %d requests\n", p, sum[p]/n[p], n[p]}' access.log | sort
```

```text
09:00:04 /api/orders 500
09:00:05 /api/orders 502
09:01:02 /api/orders 500
200 3
201 1
403 1
500 2
502 1
/admin          5.0 ms  1 requests
/api/orders  1462.0 ms  5 requests
/home          11.0 ms  2 requests
```

This is a small `GROUP BY`. For other separators use `-F`: `awk -F: '{print $1}' /etc/passwd`.

The error rate, and the slowest value that 95% of requests stay under:

```bash
awk '$5 >= 500 {e++} END {printf "errors: %.1f%%\n", 100*e/NR}' access.log
awk '{print $6}' access.log | sort -n | awk '{v[NR]=$1} END {i=int(NR*0.95); if (i<NR*0.95) i++; print "p95:", v[i], "ms"}'
```

```text
errors: 37.5%
p95: 3005 ms
```

## sed: change text

```bash
cat > app.conf <<'CONF'
# shop config
port=3000
host=localhost
debug=true
CONF
sed 's/localhost/0.0.0.0/' app.conf                    # prints, file is not changed
sed -i.bak -E 's/^debug=.*/debug=false/' app.conf      # changes the file, keeps app.conf.bak
diff app.conf.bak app.conf || true
```

```text
# shop config
port=3000
host=0.0.0.0
debug=true
4c4
< debug=true
---
> debug=false
```

| Command | Does |
|---|---|
| `sed 's/a/b/'` | First match in each line |
| `sed 's/a/b/g'` | All matches |
| `sed 's#/old/path#/new/path#'` | Another separator, good for paths |
| `sed -n '10,20p' file` | Print lines 10 to 20 |
| `sed '/^#/d'` | Delete comment lines |

On **macOS** `sed -i` needs an argument: `sed -i '' …`. With `-i.bak` it works on both.

Show a config without comments and empty lines:

```bash
grep -Ev '^\s*(#|$)' app.conf
```

```text
port=3000
host=localhost
debug=false
```

## xargs: output becomes arguments

```bash
mkdir -p tmp && touch tmp/a.log "tmp/b c.log"
find tmp -name '*.log' -print0 | xargs -0 ls -1          # -print0 and -0: safe with spaces
printf '%s\n' web api db | xargs -I{} echo "restart {}"
```

```text
tmp/a.log
tmp/b c.log
restart web
restart api
restart db
```

`xargs -P 4` runs four at the same time.

## JSON: jq

`grep` is wrong for JSON. Use `jq`:

```bash
cat > pods.json <<'JSON'
{"items":[{"name":"web","ready":true,"restarts":0},{"name":"api","ready":false,"restarts":7}]}
JSON
jq -r '.items[] | select(.ready == false) | "\(.name) restarts=\(.restarts)"' pods.json
jq '[.items[].restarts] | add' pods.json
jq -r '.items[] | [.name, .restarts] | @csv' pods.json
```

```text
api restarts=7
7
"web",0
"api",7
```

`-r` gives plain text without quotes. For YAML there is a similar tool, `yq`.

## Which one when

| Task | Tool |
|---|---|
| Find lines | `grep` (or the faster `rg`) |
| Take columns, sums, conditions on numbers | `awk` |
| Replace text | `sed` |
| Count and rank | `sort \| uniq -c \| sort -rn` |
| JSON / YAML | `jq` / `yq` |
| More than about 10 lines of awk | Python |

## Common mistakes

- `cat file | grep x > file`: the shell empties `file` first. Write to a new file, then `mv`.
- `uniq` without `sort`.
- `grep 10.0.0.5` also finds `10x0y0z5`, because a dot is any character. Use `-F`.
- Changing config with `sed` in production by hand. Next time nobody knows. Use a template and Git.

---
← [Users, groups and sudo](03-users-and-sudo.md) | [Section overview](README.md) · [Quick view](notes.md) | [Bash scripting, the next level](05-bash-scripting.md) →

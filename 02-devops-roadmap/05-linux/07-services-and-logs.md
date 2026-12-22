# Services and logs: systemd and journalctl

> Part of **Linux** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

The blocks for `systemctl` and `journalctl` were **not run**, because my test container has no systemd.

## What systemd does

**systemd** is process 1 on nearly all distros. It starts services in the right order, restarts them after a crash, limits them, and collects their logs.

Everything it manages is a **unit**:

| Unit | For |
|---|---|
| `.service` | A program |
| `.timer` | Start something at a time (like cron) |
| `.socket` | Start a service when the first connection comes |
| `.mount` | A file system |
| `.target` | A group, such as `multi-user.target` (normal server mode) |

## systemctl

```bash
# no-run  (needs systemd)
systemctl status nginx              # state, PID, memory, last log lines
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx        # stop + start: short break
sudo systemctl reload nginx         # read the config again, no break
sudo systemctl enable --now nginx   # start at boot AND now
sudo systemctl disable --now nginx
systemctl --failed                  # first command on a sick server
systemctl list-units --type=service --state=running
systemctl list-timers
```

**`start` and `enable` are different.** `start` = now. `enable` = at every boot. A service that is only started is gone after the next restart, often weeks later.

## A unit for your app

```bash
# file: shop.service
[Unit]
Description=Shop API
Wants=network-online.target
After=network-online.target

[Service]
User=shopapp
WorkingDirectory=/opt/shop
EnvironmentFile=/etc/shop/env
ExecStart=/usr/bin/node server.js
Restart=on-failure
RestartSec=3
TimeoutStopSec=30

# limits
MemoryMax=512M
LimitNOFILE=65535

# security: a hacked app can do less
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/var/lib/shop

[Install]
WantedBy=multi-user.target
```

| Line | Meaning |
|---|---|
| `After=` | Only the **order**. `Wants=` / `Requires=` say that it is needed |
| `User=` | Never run your app as root |
| `EnvironmentFile=` | `KEY=value` lines; file with rights `600`, owner root |
| `ExecStart=` | **Full path**. It is not a shell: no `&&`, no `>`, no `~` |
| `Restart=on-failure` | After a crash, but not after a clean stop |
| `TimeoutStopSec=` | Time between SIGTERM and SIGKILL |
| `MemoryMax=` | Above this the service is killed (OOM) |
| `ProtectSystem=strict` | The file system is read-only except `ReadWritePaths` |

The checker of systemd works without a running systemd. It finds wrong names and missing programs:

```bash
sed 's/^Restart=on-failure/Restart=sometimes/; s/^User=.*/User=asha/; s#/usr/bin/node#/usr/bin/nodde#' shop.service > bad.service
systemd-analyze verify ./bad.service 2>&1 | grep bad.service | sed "s#$PWD/##" | head -4 || true
```

```text
bad.service:11: Failed to parse service restart specifier, ignoring: sometimes
bad.service: Command /usr/bin/nodde is not executable: No such file or directory
```

Install it:

```bash
# no-run  (needs systemd)
sudo cp shop.service /etc/systemd/system/
sudo systemctl daemon-reload            # after EVERY change of a unit file
sudo systemctl enable --now shop
systemctl status shop
```

To change a unit that came with a package, don't edit the file in `/usr/lib`. Use `sudo systemctl edit nginx`: it makes a small extra file with only your lines, and package updates don't delete it.

## When a service does not start

```bash
# no-run  (needs systemd)
systemctl status shop
journalctl -u shop -n 50 --no-pager
systemctl cat shop                                  # the unit that is really used
sudo -u shopapp /usr/bin/node /opt/shop/server.js   # try it by hand as the same user
sudo systemctl reset-failed shop                    # after "start request repeated too quickly"
```

| `status=` | Meaning |
|---|---|
| `203/EXEC` | Program not found or not executable: wrong path in `ExecStart`, bad first line of a script |
| `217/USER` | The user does not exist |
| `200/CHDIR` | `WorkingDirectory` is missing |
| `1/FAILURE` | The app itself ended with an error: read its log |
| `code=killed, signal=KILL` | Often out of memory |

## Logs with journalctl

What a service writes to stdout and stderr goes to the **journal**. So your app needs no log file: just print, best as JSON.

```bash
# no-run  (needs systemd)
journalctl -u shop -f                       # live
journalctl -u shop --since "10 min ago"
journalctl -u shop --since "2026-12-22 09:00" --until "09:15"
journalctl -u shop -p err                   # only errors and worse
journalctl -u shop -o cat | jq .            # only the message, for JSON logs
journalctl -k                               # kernel (OOM kills, disk errors)
journalctl -b -1 -e                         # the boot before this one: why did it crash?
journalctl --disk-usage
sudo journalctl --vacuum-size=500M          # delete old entries
```

Levels: 0 emerg, 1 alert, 2 crit, 3 **err**, 4 **warning**, 5 notice, 6 **info**, 7 debug.

Limit the size in `/etc/systemd/journald.conf`: `SystemMaxUse=500M`. With `Storage=persistent` logs stay after a restart.

## Log files

| File (Ubuntu) | Content |
|---|---|
| `/var/log/syslog` | General (RHEL: `/var/log/messages`) |
| `/var/log/auth.log` | Logins, sudo (RHEL: `/var/log/secure`) |
| `/var/log/nginx/access.log`, `error.log` | Web server |
| `/var/log/apt/history.log` | What was installed and when. Great after "it worked yesterday" |

**logrotate** cuts files so that the disk does not fill:

```text
/var/log/shop/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 shopapp adm
    postrotate
        systemctl kill -s HUP shop.service
    endscript
}
```

After the rename the app still writes into the **old** file until it opens the log again. The signal in `postrotate` asks it to do so. If your app can't, use `copytruncate` (a few lines can get lost). Test: `sudo logrotate -d /etc/logrotate.d/shop`.

With more than one server, send the logs to one place: CloudWatch Logs, Loki, Elasticsearch; see [Monitoring](../08-monitoring/README.md).

## Jobs at a time: cron or timer

A cron line has five fields: minute, hour, day of month, month, day of week.

```text
30 2 * * 1-5   /opt/shop/backup.sh      at 02:30, Monday to Friday
*/10 * * * *   /opt/shop/check.sh       every 10 minutes
@reboot        /opt/shop/warmup.sh
```

The same with a timer: two files, `backup.service` (with `Type=oneshot`) and

```bash
# file: backup.timer
[Unit]
Description=Nightly backup

[Timer]
OnCalendar=Mon..Fri 02:30
RandomizedDelaySec=5m
Persistent=true

[Install]
WantedBy=timers.target
```

Check when it will run. This works everywhere:

```bash
systemd-analyze calendar --base-time="2026-12-24 12:00" --iterations=2 "Mon..Fri 02:30" \
  | grep -E 'elapse|Iteration'
```

```text
    Next elapse: Fri 2026-12-25 02:30:00 UTC
   Iteration #2: Mon 2026-12-28 02:30:00 UTC
```

| | cron | systemd timer |
|---|---|---|
| Setup | One line | Two files |
| Log | Mail or your own file | Journal, `journalctl -u backup` |
| Missed because the server was off | Lost | Done later with `Persistent=true` |
| Runs twice at the same time | Possible: use `flock` | Not possible for one unit |
| Limits, user, dependencies | No | Yes |

**A job that fails silently is the real danger.** Send a signal to a monitoring service after success, and let it alarm when the signal is missing ("dead man's switch").

## Common mistakes

- No `daemon-reload` after a change.
- `Restart=always` and an app with a wrong config: it restarts forever. Look at the counter in `systemctl status`.
- Secrets in the unit file: every user can read them with `systemctl cat`.
- Time zones: check `timedatectl`. Keep servers on **UTC**.

---
← [Package management](06-package-management.md) | [Section overview](README.md) · [Quick view](notes.md) | [Networking tools](08-networking-tools.md) →

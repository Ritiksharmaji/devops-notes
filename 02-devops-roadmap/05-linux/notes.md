# Linux — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Command line](01-command-line-essentials.md) | Small commands, joined with pipes, `&&` and redirection |
| 2 | [Permissions](02-files-and-permissions.md) | r=4 w=2 x=1 for owner, group, others; never 777 |
| 3 | [Users and sudo](03-users-and-sudo.md) | One account per person, one user per service |
| 4 | [Text processing](04-text-processing.md) | `grep` finds, `awk` counts, `sed` replaces, `jq` for JSON |
| 5 | [Bash scripting](05-bash-scripting.md) | `set -euo pipefail`, quotes, lock, trap, exit codes |
| 6 | [Packages](06-package-management.md) | `apt update` = lists, `apt upgrade` = versions |
| 7 | [Services and logs](07-services-and-logs.md) | `enable --now`, `daemon-reload`, `journalctl -u` |
| 8 | [Networking tools](08-networking-tools.md) | `ip`, `ss`, `dig`, `nc`, `curl`, `tcpdump` |
| 9 | [Security](09-security-basics.md) | Keys only, firewall, updates, few open ports |
| 10 | [Server is slow](10-server-is-slow.md) | Load → CPU, memory, disk; else the app waits |

## Cheat sheet

```bash
# no-run  (templates)
# files
find /var -xdev -type f -size +100M; grep -rn "text" .; tail -F app.log
tar -czf b.tar.gz dir; tar -tzf b.tar.gz; tar -xzf b.tar.gz -C target
chmod 640 file; chmod -R u=rwX,g=rX,o= dir; chown user:group file; namei -l /path/file

# users
sudo useradd -m -s /bin/bash anna; sudo usermod -aG sudo anna; id anna
sudo -u www-data cat /srv/app/.env; sudo -l; sudo visudo -f /etc/sudoers.d/deploy

# text
cut -d' ' -f1 access.log | sort | uniq -c | sort -rn | head
awk '$9 >= 500 {n++} END {print n}' access.log; sed -i.bak 's/a/b/g' file; jq -r '.items[].name' f.json

# packages
sudo apt update && sudo apt install nginx; apt list --upgradable; dpkg -S /usr/bin/ssh; dpkg -L nginx

# services and logs
systemctl --failed; systemctl status shop; sudo systemctl enable --now shop
sudo systemctl daemon-reload && sudo systemctl restart shop
journalctl -u shop -f; journalctl -u shop -p err --since "1 hour ago"; journalctl -k -b -1

# security
sudo sshd -t; sudo sshd -T | grep -i password; sudo ufw allow 22/tcp && sudo ufw enable
```

## Numbers for chmod

| Number | For |
|---|---|
| 600 | Secrets, private keys |
| 640 | Config for owner and service group |
| 644 / 755 | Normal files / folders and programs |
| 700 | `~/.ssh` |

## Which one when

| Task | Use | Not |
|---|---|---|
| Follow a log | `tail -F` or `journalctl -f` | Editor |
| Run at night | systemd timer, or cron with `flock` | A shell left open |
| Keep an app running | systemd service or container | `node app.js &` |
| JSON | `jq` | `grep` |
| In scripts | `apt-get`, `curl -fsS --max-time` | `apt`, plain `curl` |
| Reload config without a break | `systemctl reload` | `restart` |
| Remove a package with its config | `purge` | `remove` |

| Ubuntu | RHEL, Amazon Linux |
|---|---|
| `apt`, `dpkg` | `dnf`, `rpm` |
| Group `sudo` | Group `wheel` |
| `ufw` | `firewalld` |
| AppArmor | SELinux |
| `/var/log/syslog`, `auth.log` | `/var/log/messages`, `secure` |

## Slow server in one minute

`uptime` → `dmesg` → `vmstat 1 5` → `free -m` → `df -h; df -i` → `ss -s` → `systemctl --failed` → `top`. If all is quiet, ask: **what does the app wait for?**

## Traps to remember

- `sudo echo x > /etc/file` fails: the `>` is done by your shell. Use `| sudo tee`.
- `usermod -G` without `-a` removes the other groups.
- Locking a password does not stop SSH keys. Expire the account.
- `start` is not `enable`.
- After each change of a unit file: `daemon-reload`.
- Allow SSH **before** `ufw enable`, and test SSH changes in a second terminal.
- Docker's published ports go around ufw.
- In `sshd_config` the **first** value wins. Check with `sshd -T`.
- Group `docker` = root.
- `uniq` needs `sort` first.
- `cat f | … > f` empties the file.
- `local x=$(cmd)` hides the error.

### One line to remember

**Look before you change: the log, the status and the right user explain most problems.**

## Practice questions

**1. nginx returns 403 for a file with rights 644. What can be wrong?**

<details><summary>Answer</summary>

A folder in the path has no `x` for the nginx user, for example a home folder with 750. Check with `namei -l /path/file` and test with `sudo -u www-data cat /path/file`. Also possible: SELinux or AppArmor.

</details>

**2. The service worked for months. After a restart of the server it is not running. Why?**

<details><summary>Answer</summary>

It was started, but not enabled. `sudo systemctl enable --now shop`. If it is enabled, look at `journalctl -u shop -b`: maybe it started before the network or a mount was ready.

</details>

**3. Show the five IP addresses with the most requests.**

<details><summary>Answer</summary>

`cut -d' ' -f1 access.log | sort | uniq -c | sort -rn | head -5`

</details>

**4. What is the difference between `apt update` and `apt upgrade`?**

<details><summary>Answer</summary>

`update` gets the newest lists of packages and installs nothing. `upgrade` installs the newer versions from these lists.

</details>

**5. You set `PasswordAuthentication no` in `/etc/ssh/sshd_config`, but passwords still work. Why?**

<details><summary>Answer</summary>

A file in `sshd_config.d/`, often `50-cloud-init.conf`, is read earlier and sets `yes`. The first value wins. Put your setting in a file with a lower number, check with `sudo sshd -T`, then reload.

</details>

**6. A cron job runs every 5 minutes, but sometimes takes 8. What happens and what do you do?**

<details><summary>Answer</summary>

Two copies run at the same time and can damage data. Use `flock -n /tmp/job.lock job.sh`, or a systemd timer, which does not start a unit that is still active.

</details>

**7. A script works by hand but not in cron. Three things to check?**

<details><summary>Answer</summary>

Full paths (cron has a short `PATH`), environment variables (`.bashrc` is not read), and the working folder. Send the output to a file to see the error.

</details>

**8. Response times are bad, but CPU, memory and disk are nearly idle. What now?**

<details><summary>Answer</summary>

The app waits for something: slow queries or locks in the database, another API, a full connection pool, DNS. Look at `pg_stat_activity`, at the open connections with `ss`, and at timings in the app log.

</details>

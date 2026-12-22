# Linux

GeeksforGeeks DevOps roadmap — section 05. Notes are in my own words.

This section is the daily work on a Linux server: the command line, permissions, users, text tools, scripts, packages, services, network tools and security. The last topic joins everything into a checklist for a slow server. The theory behind it is in [Operating systems](../03-operating-systems/README.md) and [Networking](../04-networking/README.md).

The examples were run in an Ubuntu 24.04 container. It has no systemd, so blocks with `systemctl`, `journalctl` or fail2ban start with `# no-run` and were not run. The same is true for blocks that need a real server.

## Topics

- [x] Command line essentials → [`01-command-line-essentials.md`](01-command-line-essentials.md)
- [x] Files and permissions → [`02-files-and-permissions.md`](02-files-and-permissions.md)
- [x] Users, groups and sudo → [`03-users-and-sudo.md`](03-users-and-sudo.md)
- [x] Text processing: grep, sed, awk, pipes → [`04-text-processing.md`](04-text-processing.md)
- [x] Bash and shell scripting → [`05-bash-scripting.md`](05-bash-scripting.md)
- [x] Package management: apt, dpkg, dnf → [`06-package-management.md`](06-package-management.md)
- [x] Services and logs: systemd, journalctl → [`07-services-and-logs.md`](07-services-and-logs.md)
- [x] Networking tools → [`08-networking-tools.md`](08-networking-tools.md)
- [x] Security basics → [`09-security-basics.md`](09-security-basics.md)
- [x] "The server is slow": a troubleshooting checklist (my addition) → [`10-server-is-slow.md`](10-server-is-slow.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

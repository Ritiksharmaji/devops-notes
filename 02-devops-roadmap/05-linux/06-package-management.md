# Package management

> Part of **Linux** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Why packages

A **package** is a program with its files, its version, its dependencies and scripts for install and removal. The **package manager** gets it from a **repository**, checks the signature and knows every file it put on the disk. So you can update a whole server with two commands.

| Family | Low level (one file) | High level (repositories, dependencies) | Format |
|---|---|---|---|
| Debian, **Ubuntu** | `dpkg` | **`apt`** | `.deb` |
| RHEL, Rocky, Fedora, **Amazon Linux 2023** | `rpm` | **`dnf`** (old: `yum`) | `.rpm` |
| Alpine | | `apk` | `.apk` |

`apt` decides *what* to install and downloads it; `dpkg` unpacks it. Dependencies are the work of `apt`.

## apt: every day

```bash
sudo apt-get update 2>&1 | tail -1             # 1. get the newest LISTS (installs nothing)
sudo apt-get install -y hello >/dev/null 2>&1  # 2. install
hello
apt-cache policy hello | grep -E 'Installed|Candidate'
```

```text
Reading package lists...
Hello, world!
  Installed: 2.10-3build1
  Candidate: 2.10-3build1
```

| Command | Does |
|---|---|
| `apt update` | Refresh the lists. **First, always** |
| `apt upgrade` | New versions, never removes a package |
| `apt full-upgrade` | The same, but may remove packages if needed |
| `apt install nginx` | Install. With `nginx=1.24.0-…` a fixed version |
| `apt remove x` | Remove, **keep the config** |
| `apt purge x` | Remove with the config in `/etc` |
| `apt autoremove` | Remove dependencies nobody needs |
| `apt search`, `apt show x` | Look for it |
| `apt list --upgradable` | What would be updated? |

**`apt` or `apt-get`?** `apt` is for people (colours, progress bar). In scripts and Dockerfiles use `apt-get`, because its output and behaviour stay stable. For scripts also:

```bash
# no-run  (template)
export DEBIAN_FRONTEND=noninteractive      # never ask questions
sudo -E apt-get update
sudo -E apt-get install -y --no-install-recommends curl jq
```

Try before you do it: `-s` only simulates.

```bash
apt-get -s remove hello | grep -E '^Remv'
```

```text
Remv hello [2.10-3build1]
```

## dpkg: ask what is there

```bash
dpkg -s hello | grep -E '^(Status|Version|Architecture)'
dpkg -L hello | grep bin                  # which files did it bring?
dpkg -S /usr/bin/ssh                      # which package owns this file?
dpkg -l 'openssh*' | awk '/^ii/ {print $2, $3}'
```

```text
Status: install ok installed
Architecture: arm64
Version: 2.10-3build1
/usr/bin
/usr/bin/hello
openssh-client: /usr/bin/ssh
openssh-client 1:9.6p1-3ubuntu13.20
openssh-server 1:9.6p1-3ubuntu13.20
openssh-sftp-server 1:9.6p1-3ubuntu13.20
```

The two letters at the start of a `dpkg -l` line: `ii` = installed, `rc` = removed, but the config is still there.

| `dpkg` option | Does |
|---|---|
| `-i file.deb` | Installs a file, but **does not get dependencies** |
| `-r x`, `-P x` | Remove; purge |
| `-V x` | Were files changed since the install? |
| `-c file.deb`, `-I file.deb` | Look into a file: list, information |
| `--configure -a` | Finish an install that was interrupted |
| `--print-architecture` | `amd64` or `arm64` |

A `.deb` file from a website: let `apt` install it, because it gets the dependencies too. Note the `./`:

```bash
apt-get download hello >/dev/null 2>&1
dpkg -I hello_*.deb | grep -E 'Package|Version|Depends'
sudo apt-get install -y --reinstall ./hello_*.deb 2>&1 | grep -c 'Setting up'
```

```text
Package: hello
 Version: 2.10-3build1
 Depends: libc6 (>= 2.38)
1
```

## Keep a version

```bash
sudo apt-mark hold hello
apt-mark showhold
sudo apt-mark unhold hello >/dev/null
sudo apt-get purge -y hello >/dev/null 2>&1
dpkg -s hello 2>&1 | head -1 || true
```

```text
hello set on hold.
hello
dpkg-query: package 'hello' is not installed and no information is available
```

`hold` is common for Kubernetes tools and databases, which you update by plan. A held package gets **no security fixes**, so write down why it is held.

## Repositories

On Ubuntu 24.04 the main list is `/etc/apt/sources.list.d/ubuntu.sources`:

```bash
grep -vE '^(#|$)' /etc/apt/sources.list.d/ubuntu.sources | head -5
```

```text
Types: deb
URIs: http://ports.ubuntu.com/ubuntu-ports/
Suites: noble noble-updates noble-backports
Components: main universe restricted multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
```

| Part | Meaning |
|---|---|
| `noble` | Code name of 24.04. `noble-updates` and `noble-security` hold the fixes |
| `main` | Supported by Canonical |
| `universe` | Community |
| `Signed-By` | The key that must have signed this repository |

To add another source, for example Docker, save the key in `/etc/apt/keyrings` and name it in the source:

```bash
# no-run  (example; follow the page of the vendor)
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt-get update && sudo apt-get install -y docker-ce
```

**Outdated:** `apt-key add`. Such a key was trusted for *all* repositories. If a tutorial uses it, look for a newer one.

Every extra repository can install anything as root on your server. Add only those you really trust.

## Security updates

```bash
# no-run  (needs a real server)
apt list --upgradable 2>/dev/null | grep -i security
sudo unattended-upgrade --dry-run -v
cat /var/run/reboot-required               # exists = restart needed
sudo needrestart -r l                      # which services still use old libraries?
```

- Ubuntu servers install **security** updates by themselves (`unattended-upgrades`).
- A new **kernel** works only after a restart. A new library works only after the **service** restarts.
- An LTS version gets five years of standard security updates.

## dnf in brief

| Task | apt | dnf |
|---|---|---|
| Refresh lists | `apt update` | By itself |
| Update all | `apt upgrade` | `dnf upgrade` |
| Install, remove | `apt install`, `apt remove` | `dnf install`, `dnf remove` |
| Which package has this file? | `dpkg -S /path` (installed) | `dnf provides /path` (all) |
| Files of a package | `dpkg -L x` | `rpm -ql x` |
| **Undo** | No simple way | `dnf history`, `dnf history undo <id>` |

Amazon Linux 2023 locks its repositories to a **release version**, so `dnf upgrade` alone may find nothing new. You choose a newer one with `dnf upgrade --releasever=<version>`.

## Snap, Flatpak and language packages

- **Snap**: packages with all their dependencies, update themselves. Ubuntu uses it for some programs (certbot, LXD). Automatic updates can surprise you on a server.
- `npm`, `pip`, Maven are for **your app**, not for the system. Ubuntu stops `sudo pip install` with "externally-managed-environment": use a virtual environment.

## In a Dockerfile

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
```

`update` and `install` must be in **one** `RUN`. Otherwise Docker uses an old cached list and the download fails with 404. More in [Docker](../../03-docker/README.md).

## When it breaks

| Message | What to do |
|---|---|
| `Unable to locate package` | `apt update` first; wrong name; repository missing |
| `Could not get lock` | Another apt runs. Wait. `ps aux \| grep apt` |
| `dpkg was interrupted` | `sudo dpkg --configure -a` |
| `unmet dependencies` | `sudo apt --fix-broken install` |
| `NO_PUBKEY` | The key of the repository is missing or old |
| `404 Not Found` | Old lists: `apt update`. Or the Ubuntu version is no longer supported |

## Common mistakes

- `apt upgrade` on production in the middle of the day. It restarts services.
- Installing by hand on one of three servers. Use an image or a tool such as Ansible.
- `curl … | sudo bash` as an install method without reading the script.

---
← [Bash scripting, the next level](05-bash-scripting.md) | [Section overview](README.md) · [Quick view](notes.md) | [Services and logs: systemd and journalctl](07-services-and-logs.md) →

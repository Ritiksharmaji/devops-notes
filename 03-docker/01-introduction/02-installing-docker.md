# Installing Docker (Ubuntu, Mac, Windows)

> Part of **Docker introduction** (GeeksforGeeks Docker tutorial, section 1). Notes are in my own words.

## Which one to install

| Your machine | Install | Notes |
|---|---|---|
| Ubuntu server | **Docker Engine** from Docker's apt repository | The normal choice for servers |
| Ubuntu desktop | Docker Engine, or Docker Desktop for a GUI | Engine alone is enough for these notes |
| Mac | **Docker Desktop** (or Colima, OrbStack) | Runs Linux in a small VM |
| Windows | **Docker Desktop** with the WSL 2 backend | Runs Linux through WSL 2 |

**Docker Engine** is open source. **Docker Desktop** is free for personal use, education, non-commercial open source and small companies (fewer than 250 employees **and** less than $10 million yearly revenue). Bigger companies need a paid subscription.

## Ubuntu: the official apt repository

Supported in December 2026: Ubuntu 22.04, 24.04 and 26.04 LTS, and 26.10, all 64-bit. Older guides also list 18.04 and 20.04; those are no longer on the supported list.

### Step 1: remove conflicting packages

Ubuntu's own packages (`docker.io` and friends) conflict with Docker's packages.

```bash
# no-run (needs sudo on an Ubuntu host)
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

It is fine if apt says none of them are installed. Images and volumes in `/var/lib/docker/` are not deleted.

### Step 2: add Docker's repository

```bash
# no-run (needs sudo on an Ubuntu host)
# 1. Docker's signing key, so apt can check that packages are genuine
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 2. The repository itself
sudo tee /etc/apt/sources.list.d/docker.sources <<EOT
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOT

sudo apt update
```

Many tutorials still use `apt-key add`. That command is **gone** from new Ubuntu versions. The key now lives in `/etc/apt/keyrings` and only this repository trusts it (`Signed-By`). A one-line `docker.list` file also works; `docker.sources` is the newer format.

### Step 3: install

```bash
# no-run (needs sudo on an Ubuntu host)
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl status docker       # is it running?
sudo docker run hello-world        # full test: pull, create, start
```

| Package | What it gives you |
|---|---|
| `docker-ce` | The daemon, `dockerd` |
| `docker-ce-cli` | The `docker` command |
| `containerd.io` | containerd and runc, which run the containers |
| `docker-buildx-plugin` | BuildKit builds (`docker build`, `docker buildx`) |
| `docker-compose-plugin` | `docker compose` |

For a fixed version, list them with `apt list --all-versions docker-ce`, then install `docker-ce=<version>` and `docker-ce-cli=<version>`.

### Step 4: after the install

Start on boot (Debian and Ubuntu do this already) and use Docker without `sudo`:

```bash
# no-run (needs sudo on an Ubuntu host)
sudo systemctl enable --now docker.service containerd.service

sudo groupadd docker               # usually exists already
sudo usermod -aG docker "$USER"
newgrp docker                      # or log out and log in again
docker run hello-world             # no sudo now
```

**Warning:** a member of the `docker` group can become root on that machine, for example by mounting `/` into a container. Add only people you would trust with `sudo`. If you want to avoid this, look at **rootless mode**.

### Step 5: limit log size

The default log driver (`json-file`) does **not** rotate logs, so one noisy container can fill the disk. A sensible `/etc/docker/daemon.json` for a server:

```bash
# no-run (changes the host's daemon settings)
sudo tee /etc/docker/daemon.json <<'EOT'
{
  "log-driver": "local",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
EOT
sudo dockerd --validate --config-file /etc/docker/daemon.json
sudo systemctl restart docker
```

If the file already exists, merge these keys into it: `tee` replaces the whole file. The restart also stops running containers unless live restore is on. The new log settings apply only to containers created afterwards.

### Other ways to install on Ubuntu

| Way | Use it when |
|---|---|
| Official apt repository | Almost always |
| Ubuntu's `docker.io` package | You want only Ubuntu's own packages; versions can be behind |
| `.deb` files by hand | The server has no internet access |
| `get.docker.com` script | Quick test machines only, not production |

## Firewall note for servers

A published port (`-p 8080:80`) **bypasses ufw**: Docker adds its own firewall rules, so the port is open even if ufw says it is blocked. For something only this machine needs, publish on localhost: `-p 127.0.0.1:5432:5432`. On AWS, the security group still protects the instance.

## Mac

1. Download Docker Desktop for your chip (Apple silicon or Intel) from docs.docker.com, or use `brew install --cask docker-desktop`.
2. Open it once and accept the terms.
3. Check with `docker version`.

It supports the current macOS and the two before it, and needs 4 GB RAM.

## Windows

1. In an administrator PowerShell run `wsl --install`, then restart.
2. Install Docker Desktop and keep the **WSL 2** backend.
3. Keep project files inside the Linux file system (`~/projects`), not under `/mnt/c`. File access is much faster.

You need a recent 64-bit Windows 10 (22H2) or Windows 11 (23H2 or later) and virtualization switched on in the BIOS. 8 GB RAM is the stated minimum.

## Check that it works

These commands work on every system:

```bash
docker version --format 'client {{.Client.Version}}, server {{.Server.Version}} ({{.Server.Os}}/{{.Server.Arch}})'
docker compose version
docker buildx version
docker run --rm alpine:3.22 echo "Docker works"
```

```text
client 29.10.1, server 29.5.2 (linux/arm64)
Docker Compose version 5.7.1
github.com/docker/buildx v0.39.0 …
Docker works
```

If `docker version` prints a client but no server, the CLI is installed and the **daemon** is not reachable.

A few useful facts about the installation:

```bash
docker info --format 'Storage driver: {{.Driver}}
Logging driver: {{.LoggingDriver}}
Cgroup version: {{.CgroupVersion}}
CPUs: {{.NCPU}}'
```

```text
Storage driver: overlayfs
Logging driver: json-file
Cgroup version: 2
CPUs: 3
```

## Common mistakes

| Symptom | Cause | Fix |
|---|---|---|
| `Cannot connect to the Docker daemon` | Daemon is not running, or the CLI looks at the wrong socket | Start Docker; check `docker context ls` and `DOCKER_HOST` |
| `permission denied` on `docker.sock` | You are not in the `docker` group, or did not log in again | `usermod -aG docker`, then log out and in |
| `docker-compose: command not found` | That was the old separate program | Use `docker compose` with a space |
| `Unable to locate package docker-ce` | Docker's repository was not added, or your Ubuntu version is not supported | Repeat step 2 and `apt update` |

## Uninstall

```bash
# no-run (the second command deletes all images, containers and volumes)
sudo apt purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-ce-rootless-extras
sudo rm -rf /var/lib/docker /var/lib/containerd
```

---
← [Docker introduction](01-docker-introduction.md) | [Section overview](README.md) · [Quick view](notes.md) | [Docker architecture](03-docker-architecture.md) →

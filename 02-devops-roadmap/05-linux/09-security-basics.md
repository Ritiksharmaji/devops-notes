# Security basics for a Linux server

> Part of **Linux** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

A new server with a public address gets login attempts from bots within minutes. They look for weak passwords, open databases and old software. These basics stop nearly all of them.

## The order of work

1. Own user with SSH key, no root login
2. SSH: no passwords
3. Firewall: only the ports you need
4. Automatic security updates
5. Services as their own user, listening only where needed
6. Logs, backups, monitoring

## SSH hardening

Put your settings in a small file. On Ubuntu, `/etc/ssh/sshd_config` reads `sshd_config.d/*.conf` **first**, and for most options the **first value wins**. The files are read by name. Cloud images can have a `50-cloud-init.conf` that sets `PasswordAuthentication`, so choose a lower number:

```bash
sudo mkdir -p /run/sshd && sudo ssh-keygen -A >/dev/null
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf >/dev/null <<'CONF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
X11Forwarding no
AllowUsers asha
CONF
sudo sshd -t && echo "syntax fine"
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|maxauthtries|allowusers) '
```

```text
syntax fine
maxauthtries 3
permitrootlogin no
passwordauthentication no
kbdinteractiveauthentication no
allowusers asha
```

`sshd -t` checks the syntax; **`sshd -T` shows the values that really count**. Always look at them.

Start it (here on port 2222) and see that a login without a key is refused:

```bash
sudo /usr/sbin/sshd -p 2222
O="-p 2222 -o StrictHostKeyChecking=accept-new -o LogLevel=ERROR"
ssh $O -o PubkeyAuthentication=no asha@localhost true 2>&1 || true
mkdir -p ~/.ssh && chmod 700 ~/.ssh && ssh-keygen -q -t ed25519 -N "" -f ~/.ssh/id_ed25519
cp ~/.ssh/id_ed25519.pub ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
ssh $O asha@localhost 'echo "key login works"'
```

```text
asha@localhost: Permission denied (publickey).
key login works
```

On a real server:

```bash
# no-run  (needs a real server)
sudo sshd -t && sudo systemctl reload ssh       # on RHEL the service is called sshd
```

**Don't lock yourself out:** keep your session open and test the login in a **second** terminal before you close the first.

Another port than 22 only makes the log quieter; it is not real protection. On newer Ubuntu versions SSH is started by `ssh.socket`, so after a port change also run `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket`.

**Even better: no open SSH port at all**, with AWS Session Manager or a VPN.

## Firewall with ufw

**ufw** is a simple front end for the Linux firewall. Rule: **close everything coming in, then open what you need**.

```bash
sudo ufw default deny incoming >/dev/null
sudo ufw default allow outgoing >/dev/null
sudo ufw allow 22/tcp comment 'SSH' >/dev/null           # BEFORE enable!
sudo ufw allow 80,443/tcp comment 'web' >/dev/null
sudo ufw allow from 10.0.0.0/16 to any port 5432 proto tcp comment 'db from VPC' >/dev/null
sudo ufw --force enable
sudo ufw status numbered | sed 's/ *$//'
```

```text
Firewall is active and enabled on system startup
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere                   # SSH
[ 2] 80,443/tcp                 ALLOW IN    Anywhere                   # web
[ 3] 5432/tcp                   ALLOW IN    10.0.0.0/16                # db from VPC
[ 4] 22/tcp (v6)                ALLOW IN    Anywhere (v6)              # SSH
[ 5] 80,443/tcp (v6)            ALLOW IN    Anywhere (v6)              # web
```

| Command | Use |
|---|---|
| `ufw delete 3` | Delete rule 3 |
| `ufw limit 22/tcp` | Block an address after 6 tries in 30 seconds |
| `ufw deny from 203.0.113.9` | Block one address (must be above the allow rules: `ufw insert 1 …`) |
| `ufw status verbose` | With the defaults |

- **Docker goes around ufw**: a port published with `-p 5432:5432` is open to the world although ufw says no. Publish on `127.0.0.1`; see [Docker networking](../../03-docker/07-networking/README.md).
- In a cloud, the **security group** is the first firewall. Use it always; ufw is a second wall.
- Behind ufw is **nftables**, the follower of iptables. RHEL uses **firewalld** instead.

## Updates

```bash
# no-run  (needs a real server)
sudo apt update && sudo apt upgrade
systemctl status unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Most break-ins use holes that already have a fix. Think also of what apt does **not** update: Docker images, npm packages, things you installed by hand.

## fail2ban

**fail2ban** reads the logs and blocks addresses with many failed logins.

```bash
# no-run  (needs systemd and logs)
sudo apt install fail2ban
sudo tee /etc/fail2ban/jail.local <<'CONF'
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
ignoreip = 127.0.0.1/8 203.0.113.10

[sshd]
enabled = true
CONF
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
sudo fail2ban-client set sshd unbanip 198.51.100.7
```

Write your settings in `jail.local`, not in `jail.conf`, which updates may replace. If SSH takes only keys, fail2ban is a nice extra (fewer log lines, less load), not the main protection. It also works for nginx logins.

## What is open? What runs?

A quick check of any server:

```bash
sudo ss -tlnH | awk '{print $4}' | sort -u                    # listening addresses
awk -F: '$3 == 0 {print "UID 0:", $1}' /etc/passwd            # only root should be here
sudo awk -F: '$2 == "" {print "no password:", $1}' /etc/shadow
sudo find / -xdev -perm -4000 -type f | wc -l           # setuid programs
sudo find /etc -xdev -type f -perm -o+w | wc -l                # files that everybody can change
```

```text
0.0.0.0:2222
[::]:2222
UID 0: root
10
0
```

For a full report use **Lynis** (`sudo lynis audit system`) or the CIS benchmark for your distro.

## Secrets

- Not in Git, not in the image, not in the unit file.
- In a file with `600` (or `640` for the service's group), better in AWS Secrets Manager, Parameter Store or Vault.
- On AWS give the server an **IAM role**, never access keys in a file.
- A secret that was public once is burnt: **change it**. Deleting the commit is not enough.

## Backups are security

The answer to ransomware, a wrong `rm` and a broken disk is the same: a backup that is **somewhere else**, that the server itself **can't delete**, and that you have **tested by restoring it**.

## If a server was hacked

1. Take it off the network (security group without rules), but **don't switch it off**: the memory holds traces.
2. Make a snapshot of the disk.
3. Change **all** secrets that were on it.
4. Build a **new** server from code. Don't try to clean the old one.
5. Find the hole, and tell the people who must know.

Signs: CPU at 100% by an unknown process (crypto miner), new users, unknown lines in `crontab -l` or `authorized_keys`, connections to strange addresses.

## Checklist

| | |
|---|---|
| SSH only with keys, no root | `sshd -T` |
| Only 80 and 443 open to the world | `ufw status`, security group |
| Databases not public | `ss -tln` |
| Automatic updates on, restart planned | `unattended-upgrades` |
| Apps don't run as root | `ps -eo user,cmd` |
| One account per person | `getent passwd` |
| Backup restored as a test | Date in the calendar |
| Alarms for disk, memory, failed services | [Monitoring](../08-monitoring/README.md) |

## Common mistakes

- `ufw enable` before allowing SSH. You are out. The way back is the console of the cloud.
- Redis, MongoDB or Elasticsearch on `0.0.0.0` without a password.
- SELinux or AppArmor switched off "because of an error".
- Security on the first day only. Updates and access lists need a fixed date.

---
← [Networking tools](08-networking-tools.md) | [Section overview](README.md) · [Quick view](notes.md) | ["The server is slow": a troubleshooting checklist (my addition)](10-server-is-slow.md) →

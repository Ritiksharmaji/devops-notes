# FTP, FTPS and SFTP

> Part of **Networking** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Three names, two families

| | FTP | FTPS | SFTP |
|---|---|---|---|
| What it is | Old file transfer protocol | FTP inside TLS | File transfer inside **SSH** |
| Encrypted | **No**, not even the password | Yes | Yes |
| Port | 21 for commands + other ports for data | 21 (explicit) or 990 (implicit) + data ports | **22 only** |
| Login | User and password | Password, certificates | Password or **SSH key** |
| Firewall | Difficult | Difficult | Easy |
| Needs | An FTP server | FTP server + certificate | The SSH server that is already there |

**SFTP is not "FTP with security".** It is a completely different protocol that is part of SSH.

**Today:** use SFTP or something newer. Browsers have removed FTP. You meet it only at old hosting companies, devices and some partners.

## Why FTP is difficult

FTP uses **two connections**: one for commands and one for each file.

- **Active mode**: the *server* opens the data connection back to the client. Client firewalls and NAT block that.
- **Passive mode**: the client opens both, but the server chooses a random high port for the data. The server's firewall needs a whole range open.

If login works but the file list hangs, it is this problem.

## SFTP in practice

Here an SSH server runs in the test machine on port 2222. On a real server it is already there on port 22.

```bash
sudo mkdir -p /run/sshd && sudo ssh-keygen -A >/dev/null && sudo /usr/sbin/sshd -p 2222
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -q -t ed25519 -N "" -f ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
printf 'Host files\n  HostName localhost\n  Port 2222\n  User asha\n  StrictHostKeyChecking accept-new\n' > ~/.ssh/config
ssh files 'mkdir -p upload; hostname' 2>/dev/null
```

```text
lab
```

SFTP is interactive (`sftp files`, then `ls`, `put`, `get`, `exit`). For scripts, give the commands with `-b`:

```bash
echo "id,total" > report.csv
printf 'cd upload\nput report.csv\nls -l\nget report.csv copy.csv\n' > commands.txt
sftp -b commands.txt files 2>/dev/null
cat copy.csv
```

```text
sftp> cd upload
sftp> put report.csv
sftp> ls -l
-rw-r--r--    ? asha     asha            9 Dec 22 16:10 report.csv
sftp> get report.csv copy.csv
id,total
```

With `-b`, `sftp` stops at the first error and gives an exit code that is not 0. That is what a script needs.

## scp and rsync

```bash
scp -q report.csv files:upload/second.csv           # one file, simple
mkdir -p site && echo a > site/a.html && echo b > site/b.html
rsync -az --stats site/ files:upload/site/ | grep 'files transferred'
echo changed > site/a.html
rsync -az --stats site/ files:upload/site/ | grep 'files transferred'
```

```text
Number of regular files transferred: 2
Number of regular files transferred: 1
```

The second `rsync` sent only the changed file.

| Tool | Good for |
|---|---|
| `scp` | One quick copy. Newer OpenSSH versions use the SFTP protocol inside |
| `sftp` | Many steps, partners, programs |
| `rsync` | Folders, repeated copies, big data. Sends only differences, can go on after a break (`--partial`) |

Be careful with `rsync`:

- `site/` (with slash) copies the **content**, `site` copies the folder itself.
- `--delete` removes files on the target that are not in the source. Try with `--dry-run` first.

## Give a partner SFTP but no shell

In the SSH server config, lock a group into its own folder:

```bash
sudo tee /etc/ssh/sshd_config.d/50-sftp-only.conf >/dev/null <<'CONF'
Match Group sftponly
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
    PasswordAuthentication no
CONF
sudo sshd -t && echo "config is valid"
```

```text
config is valid
```

Two rules that cost people hours:

1. The chroot folder (`/srv/sftp/anna`) and all folders above it must belong to **root** and must not be writable for others. Otherwise the login fails.
2. So the user can't write there directly. Make a folder inside, for example `upload`, that belongs to the user.

## Newer ways

| Need | Use |
|---|---|
| Users upload files to your app | S3 with a presigned URL |
| Copy to S3 | `aws s3 sync` |
| Partner wants SFTP, you want S3 | AWS Transfer Family (costs per hour, also when idle) |
| Deploy an app | A CI/CD pipeline or container image, not files by hand |

## Common mistakes

- Calling SFTP "FTP" in a ticket. The other side opens port 21.
- FTP over the internet with a real password. Anyone on the way can read it.
- `StrictHostKeyChecking no` in scripts. Then you would also send your files to a false server. Save the host key in `known_hosts` instead.
- Editing files on the production server over SFTP. Nobody knows later what changed.

---
← [HTTPS and the TLS handshake](05-https-and-tls.md) | [Section overview](README.md) · [Quick view](notes.md) | [SMTP and email records](07-smtp-and-email.md) →

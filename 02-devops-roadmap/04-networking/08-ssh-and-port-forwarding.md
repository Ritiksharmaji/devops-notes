# SSH and port forwarding

> Part of **Networking** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What SSH is

**SSH** (Secure Shell) is an encrypted connection to another computer, on port **22**. You use it for a shell, for single commands, for files (SFTP) and for **tunnels**. Git uses it too.

Two checks happen:

1. **You check the server**: its **host key** must be the one in `~/.ssh/known_hosts`.
2. **The server checks you**: with a key (good) or a password (bad on the internet).

## Keys

You have a pair: the **private key** stays on your computer, the **public key** goes to the server into `~/.ssh/authorized_keys`. The private key never travels; it only signs a question from the server.

```bash
# the test machine plays both sides: client and server
sudo mkdir -p /run/sshd && sudo ssh-keygen -A >/dev/null && sudo /usr/sbin/sshd -p 2222

mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -q -t ed25519 -N "" -C "asha laptop" -f ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys      # on real servers: ssh-copy-id user@host
chmod 600 ~/.ssh/authorized_keys
ls -l ~/.ssh | awk 'NR>1 {print $1, $NF}'
```

```text
-rw------- authorized_keys
-rw------- id_ed25519
-rw-r--r-- id_ed25519.pub
```

`-N ""` means no passphrase, only for this demo. For your own key **set a passphrase**; `ssh-agent` remembers it. Use the type `ed25519`; `rsa` with 3072 or 4096 bits only for old systems.

If the rights are too open, SSH ignores the key: `700` for `~/.ssh`, `600` for private keys and `authorized_keys`.

## The config file

Write long options once into `~/.ssh/config`:

```bash
cat > ~/.ssh/config <<'CONF'
Host web
  HostName 127.0.0.1
  Port 2222
  User asha
  IdentityFile ~/.ssh/id_ed25519
  StrictHostKeyChecking accept-new
  ServerAliveInterval 30
CONF
ssh web 'echo "on $(hostname) as $(whoami)"' 2>&1
```

```text
Warning: Permanently added '[127.0.0.1]:2222' (ED25519) to the list of known hosts.
on lab as asha
```

`accept-new` saves an unknown host key without asking, but still stops if a known key **changed**.

**"REMOTE HOST IDENTIFICATION HAS CHANGED"**: either the server was rebuilt (or the IP belongs to another server now), or somebody is in the middle. If you know the reason: `ssh-keygen -R host`. If not, stop.

## Port forwarding

SSH can carry other connections. The usual reason: a service is not open to the internet, and it should stay that way.

| Type | Flag | Who opens the port | Typical use |
|---|---|---|---|
| **Local** | `-L` | Your computer | Reach a database behind the server |
| **Remote** | `-R` | The server | Show your local app to others |
| **Dynamic** | `-D` | Your computer (SOCKS proxy) | Reach many hosts through the server |

Useful with all three: `-N` = no shell, `-f` = go to the background.

For the demo, a "private" service listens only on the loopback of the server:

```bash
mkdir -p private && echo "private admin page" > private/index.html
python3 -m http.server 9000 --bind 127.0.0.1 --directory private >/dev/null 2>&1 &
sleep 1
curl -s http://127.0.0.1:9000/
```

```text
private admin page
```

### Local: `-L my-port:target:target-port`

```text
your laptop :8081  ==== SSH ====>  server  ---->  127.0.0.1:9000
```

```bash
ssh -f -N -o ExitOnForwardFailure=yes -L 8081:127.0.0.1:9000 web >/dev/null 2>&1
curl -s http://localhost:8081/
```

```text
private admin page
```

The target is looked up **from the server's side**. So `127.0.0.1` here is the server, not your laptop. The target can also be another machine, for example a database in a private subnet:

```bash
# no-run  (a real database behind a server)
ssh -N -L 5433:mydb.abc123.ap-south-1.rds.amazonaws.com:5432 web
psql -h localhost -p 5433 -U app shop          # in a second terminal
```

### Remote: `-R server-port:target:target-port`

```text
someone -> server :8082  ==== SSH ====>  your laptop  ---->  127.0.0.1:9000
```

```bash
ssh -f -N -o ExitOnForwardFailure=yes -R 8082:127.0.0.1:9000 web >/dev/null 2>&1
ssh web 'curl -s http://127.0.0.1:8082/; ss -tln | grep 8082' 2>/dev/null
```

```text
private admin page
LISTEN 0      128        127.0.0.1:8082      0.0.0.0:*          
LISTEN 0      128            [::1]:8082         [::]:*
```

By default the port is open only on the server's **loopback**, as you see. To open it for others, the server needs `GatewayPorts clientspecified`. Think twice: this makes a hole through your firewall into your laptop.

### Dynamic: `-D port`

One tunnel, any target. The program must speak **SOCKS**:

```bash
ssh -f -N -o ExitOnForwardFailure=yes -D 1080 web >/dev/null 2>&1
curl -s --socks5-hostname 127.0.0.1:1080 http://127.0.0.1:9000/
```

```text
private admin page
```

A browser with this proxy opens internal pages as if it were on the server. `--socks5-hostname` means that the **server** resolves the name too.

Close the tunnels:

```bash
pkill -f '[s]sh -f -N' && sleep 0.5     # [s] so that pkill does not find its own command line
curl -s --max-time 2 http://localhost:8081/ || echo "tunnel is closed"
```

```text
tunnel is closed

```

## Jump host

A **bastion** is the only server with an open SSH port. You go through it to the others:

```bash
# no-run  (needs two servers)
ssh -J asha@bastion.example.com asha@10.0.2.15
```

In the config: `ProxyJump bastion`. Your key stays on your laptop. This is safer than **agent forwarding** (`-A`), where root on the bastion could use your key.

## Without open port 22

| Tool | How |
|---|---|
| **AWS Session Manager** | Shell and port forwarding through the AWS API; no open port, no key, with a log |
| EC2 Instance Connect Endpoint | SSH to a private EC2 instance without a public IP |
| Tailscale, WireGuard | Private network; SSH only inside it |
| `kubectl port-forward` | The same idea as `-L`, for Kubernetes |

```bash
# no-run  (needs AWS and the Session Manager plugin)
aws ssm start-session --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["mydb.abc123.ap-south-1.rds.amazonaws.com"],"portNumber":["5432"],"localPortNumber":["5433"]}'
```

## When it does not work

Always start with `ssh -v host`.

| Message | Cause |
|---|---|
| `Connection timed out` | Firewall, security group, wrong IP |
| `Connection refused` | SSH server is not running, or another port |
| `Permission denied (publickey)` | Wrong user (`ubuntu`, `ec2-user`, `admin`), wrong key, wrong rights on the files |
| `UNPROTECTED PRIVATE KEY FILE` | `chmod 600 key.pem` |
| `Too many authentication failures` | The agent offers too many keys: `-o IdentitiesOnly=yes -i key` |
| `bind: Address already in use` | Local port is taken: choose another |
| `channel … open failed: connect failed` | The tunnel works, but the server can't reach the target |

How to make an SSH server safe is in [Linux](../05-linux/README.md).

## Common mistakes

- Opening the database port to the internet "for a moment" instead of a tunnel.
- One private key shared by the whole team. When a person leaves, you must change it everywhere.
- `-L 0.0.0.0:8081:…` on office Wi-Fi: now everybody there can use your tunnel.
- A tunnel as a permanent solution for production. Use private networking or a VPN.

---
← [SMTP and email records](07-smtp-and-email.md) | [Section overview](README.md) · [Quick view](notes.md)

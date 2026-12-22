# Users, groups and sudo

> Part of **Linux** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Kinds of users

| | UID (Ubuntu) | Use |
|---|---|---|
| **root** | 0 | May do everything |
| **System users** | 1–999 | One per service: `www-data`, `postgres`. No login |
| **People** | from 1000 | One account **per person** |

```bash
id
getent passwd root www-data asha
```

```text
uid=1001(asha) gid=1001(asha) groups=1001(asha)
root:x:0:0:root:/root:/bin/bash
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
asha:x:1001:1001::/home/asha:/bin/bash
```

The fields in `/etc/passwd`: name, (password is elsewhere), UID, GID, comment, home, shell. `nologin` as the shell = nobody can log in. The password hashes are in `/etc/shadow`, only for root.

## Create users

```bash
sudo useradd -m -s /bin/bash -c "Anna Dev" anna                       # a person
sudo useradd --system --no-create-home --shell /usr/sbin/nologin shopapp   # a service
sudo groupadd deployers
sudo usermod -aG deployers anna          # -a = ADD. Without it, other groups are removed!
id anna
sudo -u anna -i whoami
```

```text
uid=1002(anna) gid=1002(anna) groups=1002(anna),1003(deployers)
anna
```

New groups count only after the next **login**.

On Ubuntu `adduser anna` is a friendlier command that asks questions. Scripts use `useradd`.

Give the person access with a public key, not with a password:

```bash
sudo install -d -m 700 -o anna -g anna /home/anna/.ssh
echo "ssh-ed25519 AAAA...example anna@laptop" | sudo tee /home/anna/.ssh/authorized_keys >/dev/null
sudo chown anna:anna /home/anna/.ssh/authorized_keys
sudo chmod 600 /home/anna/.ssh/authorized_keys
sudo ls -la /home/anna/.ssh | awk 'NR>1 {print $1, $3, $4, $NF}'
```

```text
drwx------ anna anna .
drwxr-x--- anna anna ..
-rw------- anna anna authorized_keys
```

## When a person leaves

```bash
sudo usermod --lock --expiredate 1 anna       # locks password AND account
sudo passwd -S anna | cut -d' ' -f1,2
sudo pkill -u anna || true                    # end running sessions
sudo userdel anna                             # keeps /home/anna; -r deletes it
id anna 2>&1 || true
```

```text
anna L
id: 'anna': no such user
```

Locking only the password (`passwd -l`) is **not enough**: login with an SSH key still works. That is why `--expiredate 1` is there. Think also of cron jobs, tokens in CI and cloud accounts.

With more than a few servers, don't manage users by hand. Use a central login (AWS IAM Identity Center with Session Manager, LDAP, Teleport) or a tool such as Ansible; see [Infrastructure as code](../06-infrastructure-as-code/README.md).

## sudo

**sudo** runs one command as root (or another user) and writes a log line. This is better than logging in as root: you see **who** did **what**.

| Command | Use |
|---|---|
| `sudo cmd` | One command as root |
| `sudo -u postgres psql` | As another user |
| `sudo -i` | A root shell. Leave it soon |
| `sudo -l` | What am I allowed to do? |
| `sudo -k` | Forget my password now |

Who may use it? On Ubuntu members of the group `sudo`, on RHEL and Amazon Linux `wheel`.

### Own rules

Rules live in `/etc/sudoers` and `/etc/sudoers.d/`. **A syntax error can lock everybody out of sudo**, so never use a normal editor. `visudo` checks before it saves.

Example: the deploy user may only restart one service.

```bash
sudo useradd -m deploy
echo 'deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart shop.service' > rule
visudo -cf rule                                        # check first
sudo install -m 440 rule /etc/sudoers.d/deploy         # then put it in place
sudo -u deploy sudo -l | tail -1
sudo -u deploy sudo -n cat /etc/shadow 2>&1 || true
```

```text
rule: parsed OK
    (root) NOPASSWD: /usr/bin/systemctl restart shop.service
sudo: a password is required
```

Read the rule as: *who* `ALL`(on any host)`=`(*as whom*) *option*`:` *command*.

Be careful what you allow. These all give **full root**, even if they look small:

- `sudo vim`, `sudo less`, `sudo find`: they can start a shell;
- `sudo systemctl edit`: the user writes a service that runs as root;
- a script that the user can change;
- membership in the group **`docker`**: the user can mount `/` into a container.

## Logs: who was here?

```bash
# no-run  (needs a real server)
who                                   # logged in now
last -n 5                             # last logins
sudo journalctl _COMM=sudo --since today
sudo journalctl -u ssh --since today | grep Accepted
```

## Common mistakes

- `usermod -G docker anna` without `-a`. Anna loses the group `sudo`.
- One shared account `ubuntu` for the whole team.
- Running the app as root because of port 80. Use a reverse proxy, or `AmbientCapabilities=CAP_NET_BIND_SERVICE` in systemd.
- `NOPASSWD: ALL` for a CI user.

---
← [Files and permissions](02-files-and-permissions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Text processing: grep, sed, awk and pipes](04-text-processing.md) →

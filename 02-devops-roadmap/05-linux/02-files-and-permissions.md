# Files and permissions

> Part of **Linux** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Read the line

```bash
echo '#!/usr/bin/env bash
echo deployed' > deploy.sh
mkdir -p releases
ls -l
```

```text
total 8
-rw-r--r-- 1 asha asha   34 Dec 22 16:12 deploy.sh
drwxr-xr-x 2 asha asha 4096 Dec 22 16:12 releases
```

```text
-  rw-  r--  r--   1  asha   asha
|   |    |    |       |      '-- group
|   |    |    |       '--------- owner
|   |    |    '-- others
|   |    '------- group
|   '------------ owner
'---------------- type: - file, d folder, l link
```

| Right | On a file | On a folder | Number |
|---|---|---|---|
| **r** | Read | List the names | 4 |
| **w** | Change | Create, rename and **delete** files in it | 2 |
| **x** | Run | Go into it | 1 |

Two surprises:

- To delete a file you need **w on the folder**, not on the file.
- To read `/srv/app/file` you need **x on every folder** in the path. A missing `x` on a home folder is a classic reason for nginx's 403.

The kernel checks only **one** group of rights: if you are the owner, only the owner part counts.

## chmod

Add the numbers for owner, group, others:

| Number | Rights | Use for |
|---|---|---|
| `644` | rw-r--r-- | Normal files |
| `640` | rw-r----- | Config that a service's group may read |
| `600` | rw------- | Secrets, private keys |
| `755` | rwxr-xr-x | Folders, programs |
| `750` | rwxr-x--- | Folder for one team |
| `700` | rwx------ | `~/.ssh` |

```bash
./deploy.sh 2>&1 || true
chmod u+x deploy.sh                    # u owner, g group, o others, a all
./deploy.sh
chmod 640 deploy.sh && stat -c '%a %A %n' deploy.sh
```

```text
bash: line 2: ./deploy.sh: Permission denied
deployed
640 -rw-r----- deploy.sh
```

For a whole tree, folders need `x`, normal files do not. The capital `X` does exactly that:

```bash
mkdir -p site/css && touch site/index.html site/css/a.css
chmod -R u=rwX,g=rX,o= site
find site -exec stat -c '%a %n' {} +
```

```text
750 site
640 site/index.html
750 site/css
640 site/css/a.css
```

**Never `chmod 777`.** It lets every program on the server change the file. It also hides the real question: *which user runs the service, and what does it need?*

## chown

```bash
# no-run  (needs the users to exist)
sudo chown -R deploy:www-data /srv/app
```

Good pattern for a website: the **deploy user owns** the files, the web server's **group may read**, others get nothing. The web server can write only to the upload folder. Then a hacked website can't change its own code.

## Who runs the service?

```bash
sudo mkdir -p /srv/app && echo "secret=1" | sudo tee /srv/app/.env >/dev/null
sudo chown root:www-data /srv/app/.env && sudo chmod 640 /srv/app/.env
cat /srv/app/.env 2>&1 || true                    # asha: not owner, not in the group
sudo -u www-data cat /srv/app/.env                # the web server's user can
namei -l /srv/app/.env                            # rights of each step of the path
```

```text
cat: /srv/app/.env: Permission denied
secret=1
f: /srv/app/.env
drwxr-xr-x root root     /
drwxr-xr-x root root     srv
drwxr-xr-x root root     app
-rw-r----- root www-data .env
```

`sudo -u <user> <command>` is the best test for permission problems: try exactly as the service does.

## umask

New files start with 666 and new folders with 777, minus the **umask**:

```bash
umask
(umask 077; touch private.txt; stat -c '%a %n' private.txt)
touch normal.txt; stat -c '%a %n' normal.txt
```

```text
0022
600 private.txt
644 normal.txt
```

Use `umask 077` in scripts that write secrets. Then the file is never open, not even for a moment.

## Special bits

| Bit | Number | Effect | Example |
|---|---|---|---|
| **setuid** | 4000 | Program runs as its **owner** | `/usr/bin/passwd`, `sudo` |
| **setgid** on a folder | 2000 | New files get the folder's **group** | Shared team folder |
| **sticky** on a folder | 1000 | Only the owner can delete a file | `/tmp` |

```bash
stat -c '%a %A %n' /usr/bin/passwd /tmp
mkdir shared && sudo chgrp www-data shared && sudo chmod 2775 shared
touch shared/note && stat -c '%G %n' shared/note
```

```text
4755 -rwsr-xr-x /usr/bin/passwd
1777 drwxrwxrwt /tmp
www-data shared/note
```

A setuid program with a bug can give root to anybody. Security checks look for them with `find / -xdev -perm -4000`.

## Beyond the nine letters

- **ACL**: rights for one more user or group: `setfacl -m u:anna:r file`, `getfacl file`. A `+` at the end of the `ls -l` line shows an ACL. (Package `acl`.)
- **Attributes**: `sudo chattr +i file` makes a file that even root can't change until `chattr -i`.
- **Capabilities**: a small part of root's power. Let a program use port 80 without root: `sudo setcap cap_net_bind_service=+ep /usr/local/bin/myapp`.
- **SELinux** (RHEL, Amazon Linux) and **AppArmor** (Ubuntu): extra rules per program. If the rights look right and it still says "Permission denied", look here: `ausearch -m avc` or `dmesg | grep -i apparmor`. Don't switch it off; fix the rule.

## Containers

A volume from the host keeps its **numbers** (UID and GID). A file of host user 1000 belongs to user 1000 in the container, whatever the name is. So "permission denied" on a mounted folder means: compare `id` in the container with `ls -ln` on the host.

## Permission denied: checklist

1. Which user? `ps -o user= -p <pid>` or `id`.
2. Whole path: `namei -l /path/to/file`.
3. Try as this user: `sudo -u www-data cat /path/to/file`.
4. Read-only file system? `findmnt -T /path`.
5. SELinux or AppArmor?

## Common mistakes

- `chmod -R 777` or `chown -R` on `/` or `/etc`: the server may not start any more, and `sudo` and SSH break.
- `chmod -R 644` on a tree: folders lose `x`, nobody can go in.
- A secret file with `644`.
- Running `npm install` with `sudo`: later the files belong to root and your user can't change them.

---
← [Command line essentials](01-command-line-essentials.md) | [Section overview](README.md) · [Quick view](notes.md) | [Users, groups and sudo](03-users-and-sudo.md) →

# Command line essentials

> Part of **Linux** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Why the command line

Servers have no desktop. You log in with SSH and get a **shell**, a program that reads your commands. On Ubuntu this is **Bash**. Commands can be saved, repeated, reviewed and automated; mouse clicks can't.

The GfG page uses Kali Linux, a distro for security testing. The commands are the same on every Debian or Ubuntu system. For servers use Ubuntu, Debian, RHEL or Amazon Linux, not Kali.

```text
asha@lab:~$ ls -l /var/log
user host  |  |  |  '--- argument
           |  |  '------ option
           |  '--------- command
           '------------ ~ = home folder;  $ = normal user, # = root
```

## Where am I, what is here

```bash
whoami; hostname; pwd
mkdir -p shop/{src,logs,config}        # makes three folders at once
touch shop/src/app.js shop/.env
cd shop
ls -la
cd - >/dev/null && pwd                 # back to the folder before
```

```text
asha
lab
/home/asha/work
total 20
drwxr-xr-x 5 asha asha 4096 Dec 22 16:12 .
drwxr-xr-x 3 asha asha 4096 Dec 22 16:12 ..
-rw-r--r-- 1 asha asha    0 Dec 22 16:12 .env
drwxr-xr-x 2 asha asha 4096 Dec 22 16:12 config
drwxr-xr-x 2 asha asha 4096 Dec 22 16:12 logs
drwxr-xr-x 2 asha asha 4096 Dec 22 16:12 src
/home/asha/work
```

Files that start with a dot are hidden; `-a` shows them.

| Path | What is there |
|---|---|
| `/etc` | Configuration |
| `/var/log` | Logs |
| `/var/lib` | Data of services (databases, Docker) |
| `/home/<user>`, `/root` | Home folders |
| `/usr/bin`, `/usr/local/bin` | Programs; the second one for things you add yourself |
| `/opt` | Extra software, often your apps |
| `/srv` | Data that the server offers (convention) |
| `/tmp` | Temporary, may be deleted |
| `/proc`, `/sys`, `/dev` | Kernel and devices, not real files |

`/etc/nginx` is an **absolute** path (starts at `/`); `src/app.js` is **relative** (starts here). `.` = here, `..` = one up, `~` = home.

## Files and folders

```bash
cd ~/work/shop
echo "PORT=3000" > .env                # > writes a new file
echo "DEBUG=false" >> .env             # >> adds at the end
cp .env config/app.env                 # copy a file
cp -r config config-backup             # copy a folder
mv config/app.env config/prod.env      # move or rename
rm -r config-backup                    # delete a folder: no trash, no undo
tree -a
```

```text
.
|-- .env
|-- config
|   `-- prod.env
|-- logs
`-- src
    `-- app.js

4 directories, 3 files
```

**`rm` is final.** Before `rm -rf path/*`, run `ls path/*` with the same path. Never build the path from a variable that can be empty.

## Read files

| Command | Use |
|---|---|
| `cat file` | Short files |
| `less file` | Long files: `/word` searches, `n` next, `G` end, `q` quit |
| `head -20`, `tail -20` | First or last lines |
| `tail -f app.log` | Follow a log live |
| `tail -F app.log` | The same, also after the log file was rotated |
| `wc -l file` | Count lines |
| `file x` | What kind of file is it? |
| `diff a b` | Differences |

## Find things

```bash
find . -name "*.env"                              # by name
find /etc -maxdepth 1 -name "host*" -type f
find . -type f -mmin -5 | wc -l                   # changed in the last 5 minutes
grep -rn "PORT" .                                 # text inside files
command -v python3                                # where is a program?
```

```text
./config/prod.env
./.env
/etc/host.conf
/etc/hosts
/etc/hostname
/etc/hosts.deny
/etc/hosts.allow
3
./config/prod.env:1:PORT=3000
./.env:1:PORT=3000
/usr/bin/python3
```

On a server `find /var -xdev -type f -size +100M` lists big files. Actions are possible: `find logs -name "*.gz" -mtime +30 -delete`. Always run it **without** `-delete` first.

## Pipes and redirection

Each program has three channels: input (0), output (1), errors (2).

| Sign | Meaning |
|---|---|
| `a \| b` | Output of a becomes input of b |
| `> file`, `>> file` | Output to a file: new / add |
| `2> file` | Errors to a file |
| `> all.log 2>&1` | Both to one file. **Order matters** |
| `2>/dev/null` | Throw errors away |
| `< file` | Input from a file |
| `a \| tee file` | To the screen and into a file |

```bash
ls app.js src 2> errors.txt || true
cat errors.txt
echo "127.0.0.1 shop.test" | sudo tee -a /etc/hosts
```

```text
src:
app.js
ls: cannot access 'app.js': No such file or directory
127.0.0.1 shop.test
```

Why `tee`? `sudo echo … > /etc/hosts` fails: `sudo` works for `echo`, but the **`>` is done by your shell** without root rights.

## Join commands

| Form | Meaning |
|---|---|
| `a && b` | b only if a **worked** |
| `a \|\| b` | b only if a **failed** |
| `a ; b` | b in any case |
| `a &` | In the background |

So a deploy is `npm ci && npm test && ./deploy.sh`, not with `;`.

## Archives and downloads

```bash
tar -czf backup.tar.gz src config       # c = create, z = gzip, f = file
tar -tzf backup.tar.gz                  # t = list, look before you unpack
mkdir restore && tar -xzf backup.tar.gz -C restore      # x = extract
curl -fsSL https://example.com -o page.html && ls restore
```

```text
src/
src/app.js
config/
config/prod.env
config
src
```

`curl -f` gives an error for 404 and 500. Without it you save the error page as if it were your file.

## Help

- `man ls` (quit with `q`), `ls --help`, for shell commands `help cd`.
- `type ll` shows whether it is a program, an alias or a function.
- Explain a command before you copy it from the web. **Never** paste a command with `sudo` or `curl … | bash` that you don't understand.

## Keys that save time

| Key | Does |
|---|---|
| `Tab` | Completes names |
| `Ctrl+R` | Search in old commands |
| `Ctrl+A` / `Ctrl+E` | Start / end of the line |
| `Ctrl+C` | Stop the program |
| `Ctrl+D` | End of input; closes the shell |
| `Ctrl+Z`, then `bg` or `fg` | Pause, go on in the background or front |
| `!!` | Last command, such as `sudo !!` |

**Long jobs over SSH:** start `tmux` first. If the connection breaks, the job goes on; `tmux attach` brings you back. Without it, a lost connection normally ends your program.

## Environment variables

```bash
export APP_ENV=staging                    # also for programs you start
bash -c 'echo "child sees: $APP_ENV"'
LANG=C date -u -d @0 +%F                  # only for this one command
echo "$PATH" | tr ':' '\n' | head -3      # where the shell looks for programs
```

```text
child sees: staging
1970-01-01
/usr/local/sbin
/usr/local/bin
/usr/sbin
```

`export` lives until you close the shell. For always: `~/.bashrc`. For a service: in its systemd unit, not in `.bashrc`.

## Common mistakes

- Spaces in names without quotes: `rm my file.txt` tries two files.
- `>` instead of `>>`: the old content is gone.
- Working as root all the time.
- `cd` in a script without a check. Write `cd /opt/app || exit 1`.

---
[Section overview](README.md) · [Quick view](notes.md) | [Files and permissions](02-files-and-permissions.md) →

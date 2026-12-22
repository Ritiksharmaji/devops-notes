# Git Bash on Windows

> Part of **Installation and setup** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

**Git Bash** is a terminal for Windows that comes with Git for Windows. It runs the **Bash** shell and common Linux tools (`ls`, `grep`, `ssh`, `curl`, `sed`). So commands from tutorials, colleagues with a Mac, and Linux servers work on Windows too.

It is not a virtual machine and not Linux. The tools are Windows programs, built on **MSYS2**. For real Linux programs or Docker development, use **WSL 2**.

| | Git Bash | PowerShell | WSL 2 |
|---|---|---|---|
| Shell | Bash | PowerShell | Bash in a real Linux |
| Paths | `/c/Users/asha` | `C:\Users\asha` | `/home/asha`, Windows disk at `/mnt/c` |
| Linux programs | Only the ones that come with it | No | All |
| Git works | Yes | Yes | Yes, its own installation |

## Install and open

Install Git for Windows ([Installing Git](01-install-git.md)). Then:

- Start menu → **Git Bash**, or
- in a folder: right-click → **Open Git Bash here**, or
- in VS Code or Windows Terminal, choose the Git Bash profile.

The prompt looks like this:

```text
asha@LAPTOP MINGW64 /c/projects/app (main)
$
```

User, computer, system, folder and, inside a repo, the **current branch**. Look at the branch before you commit.

## Shell commands you need

| Command | Does |
|---|---|
| `pwd` | Where am I? |
| `ls -la` | List files, also hidden ones |
| `cd /c/projects`, `cd ..` | Change folder |
| `mkdir app` | New folder |
| `touch a.txt` | New empty file |
| `cat a.txt` | Print a file |
| `cp a b`, `mv a b` | Copy, move or rename |
| `rm a.txt`, `rm -r dir` | Delete. **No recycle bin** |
| `clear` | Clean the screen |
| `history` | Old commands |
| `start .` | Open the folder in Explorer |

Tab completes names of files, commands and Git branches. ↑ brings the last command back. Copy and paste are `Ctrl+Insert` and `Shift+Insert`; `Ctrl+C` stops a running program, as in Linux.

## A first session

The same commands work in Git Bash, on macOS and on Linux:

```bash
mkdir my-site && cd my-site
git init -q
echo "<h1>Hello</h1>" > index.html
git add index.html
git commit -qm "Add first page"
git switch -q -c feature/about
echo "<h1>About</h1>" > about.html
git add about.html && git commit -qm "Add about page"
git switch -q main
git merge feature/about | tail -3
git log --oneline | wc -l
```

```text
 about.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 about.html
2
```

Then connect it to an empty GitHub repo:

```bash
# no-run  (needs an account)
git remote add origin https://github.com/yourname/my-site.git
git push -u origin main          # a browser window asks you to log in
```

Git Credential Manager opens the browser and remembers the login. To remove it later, open **Credential Manager** in Windows and delete the entry for `github.com`.

## Windows problems and fixes

| Problem | Why | Fix |
|---|---|---|
| `cd C:\projects` fails | `\` is an escape sign in Bash | `cd /c/projects`, or `cd "C:\projects"` |
| A folder with spaces | Two words | Quotes: `cd "/c/My Files"` |
| `docker run -v /app …` gets a strange Windows path | Git Bash rewrites arguments that look like Linux paths | `MSYS_NO_PATHCONV=1 docker run …` |
| `python` or `node` shows no prompt | Some console programs need a real Windows console | `winpty python`, or use Windows Terminal |
| `warning: … CRLF will be replaced by LF` | Line endings | Use [`.gitattributes`](02-first-configuration.md#line-endings) |
| `Filename too long` | Old Windows path limit | `git config --global core.longpaths true` |
| A script is not executable on Linux | Windows has no such bit | `git update-index --chmod=+x run.sh` |
| Only the case changed: `Readme` → `README` | Windows ignores case | `git mv Readme.md README.md` |

The executable bit is stored in Git, so you can set it from any system:

```bash
printf '#!/bin/sh\necho hi\n' > run.sh
git add run.sh
git ls-files -s run.sh | cut -d' ' -f1
git update-index --chmod=+x run.sh
git ls-files -s run.sh | cut -d' ' -f1
```

```text
100644
100755
```

`100644` is a normal file, `100755` an executable one.

## Common mistakes

- Using Git in Windows **and** in WSL on the same folder. Line endings and file modes then show up as changes. Choose one side per project.
- Pasting with `Ctrl+V` and getting strange signs. Use `Shift+Insert` or the right mouse button.
- Running Git Bash "as administrator" for daily work. It is not needed.

---

← [Using Git on the command line](04-git-on-the-command-line.md) | [Section overview](README.md) · [Quick view](notes.md) | [Your own Git server on Ubuntu](06-git-server-on-ubuntu.md) →

---

← [Using Git on the command line](04-git-on-the-command-line.md) | [Section overview](README.md) · [Quick view](notes.md) | [Your own Git server on Ubuntu](06-git-server-on-ubuntu.md) →

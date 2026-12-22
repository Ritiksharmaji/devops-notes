# .gitignore

> Part of **Introduction to Git** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

A **`.gitignore`** file lists files that Git must not offer for tracking: dependencies, build output, logs, local secrets. You commit the file, so the whole team shares the rules.

```bash
git init -q web && cd web
mkdir -p node_modules/react dist src logs
touch node_modules/react/index.js dist/app.js src/app.js logs/a.log debug.log
echo "DB_PASSWORD=example" > .env
echo "DB_PASSWORD=" > .env.example
```

```gitignore
# file: .gitignore
# dependencies and build output
node_modules/
/dist/

# logs, but keep one
*.log
!important.log

# local settings
.env
.env.*
!.env.example
```

```bash
touch important.log
git status -s -uall           # -uall lists each file, not only folders
```

```text
?? .env.example
?? .gitignore
?? important.log
?? src/app.js
```

## Patterns

| Pattern | Matches |
|---|---|
| `*.log` | Every `.log` file, in any folder |
| `build/` | Any **folder** named `build`, with all its content |
| `/build/` | Only `build` next to this `.gitignore` |
| `docs/*.pdf` | PDFs directly in `docs`, not deeper |
| `docs/**/*.pdf` | PDFs in `docs` at any depth |
| `**/temp` | `temp` at any depth (same as `temp`) |
| `file?.txt` | `file1.txt`, but not `file10.txt` |
| `file[0-9].txt` | One character from the range |
| `!keep.log` | Exception: do **not** ignore this |
| `# text` | Comment |
| `\#name`, `\!name` | A name that really starts with `#` or `!` |

Rules to know:

- A slash at the **start or in the middle** ties the pattern to the folder of the `.gitignore`. Without one, it matches at any depth.
- `*` does not cross a `/`. `**` does.
- The **last matching line wins**, so put exceptions after the general rule.
- Sub-folders can have their own `.gitignore`. The closer file wins.

### The exception trap

You can't bring back a file whose **parent folder** is ignored, because Git doesn't look inside:

```bash
mkdir uploads && touch uploads/keep.txt uploads/a.jpg
printf 'uploads/\n!uploads/keep.txt\n' >> .gitignore
git check-ignore -q uploads/keep.txt && echo "still ignored"
```

Ignore the **content** (`uploads/*`), not the folder:

```bash
sed -i.bak 's|^uploads/$|uploads/*|' .gitignore && rm .gitignore.bak
git status -s -uall uploads
```

```text
?? uploads/keep.txt
```

## Which rule ignores my file?

`git check-ignore -v` shows the file, line and pattern:

```bash
git check-ignore -v debug.log node_modules/react/index.js .env
git status -s --ignored | grep '^!!'
```

```text
.gitignore:6:*.log	debug.log
.gitignore:2:node_modules/	node_modules/react/index.js
.gitignore:10:.env	.env
!! .env
!! debug.log
!! dist/
!! logs/
!! node_modules/
!! uploads/a.jpg
```

No output from `check-ignore` means: not ignored.

## Already tracked files

`.gitignore` works only for **untracked** files. A file that was committed before stays tracked:

```bash
git add . && git commit -qm "Start"
echo "a=1" > config.local && git add config.local && git commit -qm "Oops, local config"
echo "config.local" >> .gitignore
echo "a=2" > config.local
git status -s
```

```text
 M .gitignore
 M config.local
```

The rule is there, but the change is still seen. Stop tracking it, and keep the file on disk:

```bash
git rm -q --cached config.local
git add .gitignore && git commit -qm "Stop tracking config.local"
git status -s
ls config.local
```

```text
config.local
```

For many files at once, commit your work, then: `git rm -r -q --cached .`, `git add .`, look at `git status`, and commit.

Two warnings:

- For **other people**, the next pull **deletes** the file from their folder, because the commit removes it. Tell them to copy it first.
- The old versions **stay in the history**. If it held a password or key, change that secret now. Removing it from history is a second step: see [Advanced commands](../08-advanced-commands/README.md).

To add one ignored file on purpose: `git add -f <file>`.

## Rules only for you

| Place | For | Committed? |
|---|---|---|
| `.gitignore` | The whole team | Yes |
| `.git/info/exclude` | You, this repo | No |
| Global file | You, all repos | No |

Editor and system files (`.DS_Store`, `.idea/`) are personal, so a global file fits. Git reads `~/.config/git/ignore` by default, or the file you set:

```bash
printf '.DS_Store\n*.swp\n' > ~/.gitignore_global
git config --global core.excludesFile '~/.gitignore_global'
touch .DS_Store
git check-ignore -v .DS_Store
```

```text
/home/asha/.gitignore_global:1:.DS_Store	.DS_Store
```

## Start from a template

GitHub offers ready files when you create a repo, and the collection is public at `github.com/github/gitignore`.

| Project | Typical entries |
|---|---|
| Node / React | `node_modules/`, `dist/`, `build/`, `coverage/`, `.env` |
| Java | `target/`, `build/`, `.gradle/`, `*.class` |
| Python | `__pycache__/`, `.venv/`, `*.pyc` |
| Terraform | `.terraform/`, `*.tfstate`, `*.tfstate.*` |

**Do** commit lock files such as `package-lock.json`. They keep installs equal for everybody.

## Common mistakes

- Adding `.gitignore` after `git add .` and wondering why `node_modules` is in the repo.
- Ignoring `.env` but giving no `.env.example`, so new people don't know the variables.
- A space or comment after the pattern: `*.log # logs` does not work. Comments need their own line.
- Using `.gitignore` as security. It only prevents an accident.

---

← [What is a Git repository?](04-git-repositories.md) | [Section overview](README.md) · [Quick view](notes.md) | [README.md and Markdown](06-readme-and-markdown.md) →

---

← [What is a Git repository?](04-git-repositories.md) | [Section overview](README.md) · [Quick view](notes.md) | [README.md and Markdown](06-readme-and-markdown.md) →

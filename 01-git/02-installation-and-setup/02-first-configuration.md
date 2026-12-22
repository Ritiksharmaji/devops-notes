# First configuration

> Part of **Installation and setup** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The first five minutes

```bash
git config --global user.name "Asha Verma"
git config --global user.email "asha@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false          # git pull merges; see section 04
git config --global core.editor "code --wait"  # VS Code; or "nano"
```

| Setting | Why |
|---|---|
| `user.name`, `user.email` | Written into **every commit**. Git may refuse to commit without them |
| `init.defaultBranch` | Name of the first branch. Git 2.x still starts with `master`; Git 3.0 will change to `main` |
| `pull.rebase` | How `git pull` joins two histories: `false` = merge, `true` = rebase |
| `core.editor` | Opens for commit messages and rebase lists. `--wait` is needed, or Git thinks you are done at once |

`user.name` is **not** a login. It is only a label on the commit.

## Levels

The same key can be set at several levels. The **most specific one wins**:

```text
 system  <  global  <  local  <  worktree  <  -c on the command line
 (all users) (you)    (this repo)            (this one command)
```

| Level | File | Flag |
|---|---|---|
| system | `/etc/gitconfig` or similar | `--system` |
| global | `~/.gitconfig` or `~/.config/git/config` | `--global` |
| local | `.git/config` | `--local` (default when you write) |
| worktree | `.git/config.worktree` | `--worktree`, only if enabled |

A typical use: a work email in one repo only.

```bash
git init -q work-app && cd work-app
git config user.email "asha@company.example"
git config --show-origin --show-scope --get-all user.email
echo "used here: $(git config user.email)"
echo "used once: $(git -c user.email=test@example.com config user.email)"
```

```text
global	file:/home/asha/.gitconfig	asha@example.com
local	file:.git/config	asha@company.example
used here: asha@company.example
used once: test@example.com
```

`--show-origin` and `--show-scope` answer "where does this value come from?". Use them each time a setting surprises you.

## Read, change, remove

```bash
git config set --global alias.st "status -sb"
git config get alias.st
git config unset --global alias.st
git config list --local
```

```text
status -sb
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
core.ignorecase=true
core.precomposeunicode=true
user.email=asha@company.example
```

These sub-commands (`set`, `get`, `unset`, `list`) are the newer style, from Git 2.46. The older forms still work and are in most tutorials:

| New | Old |
|---|---|
| `git config set user.name "Asha"` | `git config user.name "Asha"` |
| `git config get user.name` | `git config user.name` |
| `git config unset user.name` | `git config --unset user.name` |
| `git config list` | `git config --list` |
| `git config edit --global` | `git config --global --edit` |

## Different identity per folder

You don't have to remember it for every repo. Let Git include a second file, based on the folder:

```bash
cd ..
git config set --global "includeIf.gitdir:~/work/office/.path" "~/.gitconfig-office"
git config set --file ~/.gitconfig-office user.email "asha@company.example"
git init -q office/api
git init -q hobby
echo "office: $(git -C office/api config user.email)"
echo "hobby:  $(git -C hobby config user.email)"
```

```text
office: asha@company.example
hobby:  asha@example.com
```

The `/` at the end of the path matters: it means "everything below".

## Line endings

Windows ends a line with two characters (**CRLF**), macOS and Linux with one (**LF**). If they mix, Git shows a file as changed on every line.

The best fix is a **`.gitattributes`** file in the repo, because it is the same for everybody:

```bash
cd hobby
```

```gitattributes
# file: .gitattributes
* text=auto
*.sh  text eol=lf
*.bat text eol=crlf
*.png binary
```

`text=auto`: Git finds out which files are text, and stores them with LF. `eol=` sets what you get in the working tree.

```bash
printf 'line one\r\nline two\r\n' > notes.txt      # a file with Windows endings
printf '#!/bin/sh\necho hi\n' > run.sh
git add . 2>/dev/null && git commit -qm "Add files"
git ls-files --eol notes.txt run.sh
```

```text
i/lf    w/crlf  attr/text=auto        	notes.txt
i/lf    w/lf    attr/text eol=lf      	run.sh
```

`i/` is the version in Git, `w/` the working tree. `notes.txt` is stored with LF, although your file has CRLF.

The personal setting `core.autocrlf` does a similar job per computer: `true` on Windows (check out CRLF, store LF), `input` on macOS and Linux (only store LF). `.gitattributes` is stronger and shared, so prefer it.

For an old repo, add the file and then run `git add --renormalize .` and commit once.

Why it matters in DevOps: a shell script with CRLF fails in a Linux container with an error such as `exec ./run.sh: no such file or directory`, although the file is there.

## Other useful settings

| Setting | Effect |
|---|---|
| `push.autoSetupRemote true` | The first `git push` of a branch sets its upstream alone |
| `fetch.prune true` | Forget remote branches that were deleted on the server |
| `rerere.enabled true` | Remember how you solved a conflict |
| `merge.conflictStyle zdiff3` | Also show the original text in conflicts |
| `diff.colorMoved default` | Moved lines get their own colour |
| `core.excludesFile` | Your global ignore file |

## Common mistakes

- `git config user.email` inside a repo, then wondering why it is not used elsewhere. That was the local level.
- Setting the name after the first commits. Old commits keep the old name. Correct only the last one with `git commit --amend --reset-author --no-edit`, if it is not pushed.
- Storing a password or token in a config file or in the remote URL. Use SSH or a credential helper.

---

← [Installing Git](01-install-git.md) | [Section overview](README.md) · [Quick view](notes.md) | [SSH keys and signed commits](03-ssh-keys-and-signed-commits.md) →

---

← [Installing Git](01-install-git.md) | [Section overview](README.md) · [Quick view](notes.md) | [SSH keys and signed commits](03-ssh-keys-and-signed-commits.md) →

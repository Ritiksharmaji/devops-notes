# Using Git on the command line

> Part of **Installation and setup** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The shape of a command

```text
 git  [global options]  command  [options]  [arguments]
 git  -C ../app         log      --oneline  main -- src/
```

| Part | Example | Meaning |
|---|---|---|
| Global option | `-C <folder>` | Run as if you were in that folder |
| Command | `log` | What to do |
| Options | `--oneline`, `-n 5` | How to do it |
| Arguments | `main` | Branch, commit or file |
| `--` | `-- src/` | After this, **only file names** |

Short options can be joined: `git commit -am "x"` is `-a -m "x"`.

Useful global options:

| Option | Effect |
|---|---|
| `-C <path>` | Work in another folder |
| `-c key=value` | A setting for this one command |
| `--no-pager` | Print directly, without `less` |
| `--version` | The version |

## Getting help

| Command | Shows |
|---|---|
| `git <command> -h` | A short option list in the terminal |
| `git help <command>` | The full manual page |
| `git help -a` | All commands |
| `git help -g` | Guides, for example `git help everyday` |

```bash
git restore -h 2>&1 | head -4 || true
```

```text
usage: git restore [<options>] [--source=<branch>] <file>...

    -s, --[no-]source <tree-ish>
                          which tree-ish to checkout from
```

Long output opens in a **pager** (`less`): Space = next page, `/word` = search, `q` = quit. Many beginners think the terminal hangs. Press `q`.

If you type a wrong command, Git makes a guess:

```bash
git comit 2>&1 || true
```

```text
git: 'comit' is not a git command. See 'git --help'.

The most similar command is
	commit
```

## A full daily flow

A folder plays the server here. With GitHub, only the address is different.

```bash
git init -q --bare server.git
git clone -q server.git notes-app 2>/dev/null && cd notes-app
echo "# Notes app" > README.md
git add README.md
git commit -m "Add README" | tail -2
git push -q -u origin main
```

```text
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

**Each task** then goes through the same steps:

```bash
git switch -q main && git pull -q           # 1. start from the newest state
git switch -c add-search                    # 2. own branch
echo "function search() {}" > search.js     # 3. work
git status -sb                              # 4. look
git add search.js
git diff --staged --stat                    # 5. check what will be saved
git commit -qm "Add search function"        # 6. save
git push -u origin add-search 2>&1 | tail -2  # 7. share, then open a pull request
```

```text
Switched to a new branch 'add-search'
## add-search
?? search.js
 search.js | 1 +
 1 file changed, 1 insertion(+)
 * [new branch]      add-search -> add-search
branch 'add-search' set up to track 'origin/add-search'.
```

```bash
git log --oneline --graph --all --decorate
```

```text
* b5d1e1d (HEAD -> add-search, origin/add-search) Add search function
* 50821ad (origin/main, origin/HEAD, main) Add README
```

(Your hashes will differ.) After the pull request is merged: `git switch main`, `git pull`, `git branch -d add-search`.

## Naming a commit

| You write | Means |
|---|---|
| `HEAD` or `@` | The commit you are on |
| `HEAD~1`, `HEAD~3` | 1 or 3 steps back |
| `HEAD^2` | The second parent of a merge |
| `main`, `v1.0`, `origin/main` | A branch, tag, remote-tracking branch |
| `a1b2c3d` | A short hash |
| `main..add-search` | Commits in `add-search` that are not in `main` |

```bash
git log --format=%s main..add-search
git show --stat --format='%an: %s' HEAD
```

```text
Add search function
Asha Verma: Add search function

 search.js | 1 +
 1 file changed, 1 insertion(+)
```

## Commit messages

First line: short, says what the commit **does** ("Add search", not "changes"). Then an empty line, then the **why**. Two `-m` options make two paragraphs:

```bash
echo "// uses lower case" >> search.js
git commit -qam "Ignore case in search" -m "Users typed names with capital letters and found nothing."
git log -1 --format='%B'
```

```text
Ignore case in search

Users typed names with capital letters and found nothing.
```

Without `-m`, Git opens your editor. In Vim: `i` to type, `Esc`, then `:wq` to save, or `:q!` to leave. Saving an **empty** message cancels the commit.

## For scripts

Normal output is made for people and may change. In scripts use the stable forms: `git status --porcelain`, `git rev-parse`, `git log --format=…`. And test the exit code:

```bash
if git diff --quiet; then echo "clean"; else echo "there are changes"; fi
```

```text
clean
```

## Common mistakes

- `git commit -a` for a **new** file. `-a` takes only tracked files; new ones need `git add`.
- Forgetting quotes around a message with spaces.
- A branch and a file with the same name. Put `--` before file names.
- Copying a command with `--force` or `--hard` from the internet without reading what it deletes.

---

← [SSH keys and signed commits](03-ssh-keys-and-signed-commits.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git Bash on Windows](05-git-bash.md) →

---

← [SSH keys and signed commits](03-ssh-keys-and-signed-commits.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git Bash on Windows](05-git-bash.md) →

# git status

> Part of **Repositories and basic commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it does

`git status` answers "where am I, and what happens if I commit now?". It changes nothing, so run it as often as you like: before `add`, before `commit`, and whenever you are lost.

It shows three groups:

| Group in the output | It compares | Meaning |
|---|---|---|
| Changes to be committed | Last commit ↔ index | Staged |
| Changes not staged for commit | Index ↔ working tree | Edited, not staged |
| Untracked files | – | New to Git |

## Read the full output

```bash
git init -q shop
cd shop
git status
```

```text
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

A new repo: the branch has no commit yet. Now make one change of every kind:

```bash
echo "home" > index.html
echo "cart" > cart.js
echo "old" > old.txt
echo "*.log" > .gitignore
git add .
git commit -q -m "Start"

echo "home v2" > index.html
git add index.html
echo "cart v2" > cart.js
rm old.txt
echo "new" > pay.js
echo "x" > debug.log
git status
```

```text
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
    modified:   index.html

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
    modified:   cart.js
    deleted:    old.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
    pay.js
```

Git prints the **next command** for each group in brackets. Beginners who read these hints rarely get stuck. `debug.log` is not listed, because it is ignored.

## Short form

```bash
git status -s -b
```

```text
## main
 M cart.js
M  index.html
 D old.txt
?? pay.js
```

Each line is `XY file`. **X = staging area, Y = working tree.** `-b` adds the branch line.

| Code | Meaning |
|---|---|
| `M ` | Modified, staged |
| ` M` | Modified, not staged |
| `MM` | Staged, then edited again |
| `A ` | New file, staged |
| `D ` / ` D` | Deleted, staged / not staged |
| `R ` | Renamed, staged |
| `??` | Untracked |
| `!!` | Ignored (only with `--ignored`) |
| `UU` | Merge conflict: both sides changed it |

## Ahead and behind

With an upstream branch, status also compares your branch with the server's.

```bash
git add -A
git commit -q -m "Add payment"
git init -q --bare ../server.git
git remote add origin ../server.git
git push -q -u origin main
echo "pay v2" > pay.js
git commit -q -a -m "Improve payment"
git status
```

```text
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

| Message | Meaning | Next step |
|---|---|---|
| `up to date` | Same as your last known `origin/main` | – |
| `ahead ... by 1 commit` | You have a commit the server lacks | `git push` |
| `behind ... by 2 commits` | The server has more | `git pull` |
| `have diverged` | Both have new commits | Merge or rebase |

**Trap:** `git status` never contacts the server. "Up to date" means up to date with your **last fetch**. For the truth, run `git fetch` first.

Status also tells you when you are in the middle of a merge, rebase, cherry-pick or bisect, and how to continue or abort.

## Options

| Option | Use |
|---|---|
| `-s` | Short |
| `-b` | Branch line in the short form |
| `-u` (`-uall`) | List every file inside untracked folders |
| `-uno` | Hide untracked files. Faster in a huge repo |
| `--ignored` | Show ignored files too |
| `-v` | Add the staged diff |
| `--porcelain` | Fixed format for scripts |
| `-- <path>` | Only this path |

```bash
mkdir img
echo a > img/a.png
echo b > img/b.png
git status -s
echo "--"
git status -s -uall
```

```text
?? img/
--
?? img/a.png
?? img/b.png
```

By default a new folder is one line. `-uall` opens it.

### In a script

`--porcelain` output stays the same between Git versions, so scripts can rely on it. A common CI check: "did the build change any file?"

```bash
if [ -n "$(git status --porcelain)" ]; then
  echo "working tree is dirty"
else
  echo "clean"
fi
```

```text
working tree is dirty
```

## Status, diff or log?

| Question | Command |
|---|---|
| **Which files** changed? | `git status` |
| **Which lines** changed? | `git diff`, `git diff --staged` |
| Which **commits** exist? | `git log --oneline` |

## Common mistakes

- Trusting "up to date" without a `git fetch`.
- `nothing to commit, working tree clean` but your edit is missing? You did not save in the editor, or the file is ignored. Ask `git check-ignore -v <file>`.
- Mixing up `M ` and ` M`. Left is staged.

---

← [git commit](05-git-commit.md) | [Section overview](README.md) · [Quick view](notes.md) | [Saving a file, from edit to commit](07-save-a-file-from-edit-to-commit.md) →

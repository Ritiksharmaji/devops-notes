# The working tree and the index in depth

> Part of **History and debugging** (GeeksforGeeks Git tutorial). Notes are in my own words.

You already know the everyday steps from [Repositories and basics](../03-repositories-and-basics/README.md). This page looks behind them. When you know what these areas really are, `diff`, `reset` and `restore` stop being magic.

## Three copies of your files

```text
 Working tree          Index (staging area)       HEAD (last commit)
 normal files    --->  the next commit     --->   saved snapshot
 in your folder  add   .git/index          commit .git/objects
```

| Area | What it is | Changed by |
|---|---|---|
| **Working tree** | The files you see and edit | Your editor, `switch`, `restore` |
| **Index** | A complete list of files for the **next** commit | `add`, `rm`, `mv`, `restore --staged` |
| **HEAD** | The last commit on this branch | `commit`, `reset`, `switch` |

The most important point: **the index is never "empty" after a commit.** It always holds the full project. "Nothing staged" means the index is **equal** to HEAD.

```bash
git init -q shop && cd shop
echo "price = 100" > app.txt
echo "readme" > README.md
git add . && git commit -qm "First"
git status -s
git ls-files --stage
```

```text
100644 8178c76d627cade75005b40711b92f4177bc6cfc 0	README.md
100644 f7e1494035a722d5e044a106161c5d4d08fa9123 0	app.txt
```

The status is clean, and the index still lists both files. Each line has the file mode, the hash of the content, a stage number, and the path. The content itself is stored as a **blob** in `.git/objects`.

| Mode | Meaning |
|---|---|
| `100644` | Normal file |
| `100755` | Executable file |
| `120000` | Symbolic link |
| `160000` | Submodule |

There is no mode for folders. That is why Git can't store an empty folder.

## One file, three versions

```bash
echo "price = 90" > app.txt && git add app.txt
echo "price = 80" > app.txt
git status -s
echo "HEAD:    $(git show HEAD:app.txt)"
echo "index:   $(git show :app.txt)"
echo "on disk: $(cat app.txt)"
```

```text
MM app.txt
HEAD:    price = 100
index:   price = 90
on disk: price = 80
```

`git add` took a **snapshot** at that moment. The later edit is not in it. The two letters in the short status compare the three areas: first letter = index against HEAD, second letter = disk against index.

The three diffs compare the same pairs:

```bash
diffs() { echo "$1: $(git diff $2 | grep '^[+-]price' | tr '\n' ' ')"; }
diffs "disk vs index" ""
diffs "index vs HEAD" "--staged"
diffs "disk vs HEAD " "HEAD"
```

```text
disk vs index: -price = 90 +price = 80
index vs HEAD: -price = 100 +price = 90
disk vs HEAD : -price = 100 +price = 80
```

A commit now would save 90, not 80. That is the index at work: you choose **what** goes in, even a part of a file with `git add -p`.

## What reset and restore do to the areas

| Command | HEAD / branch | Index | Working tree |
|---|---|---|---|
| `git restore app.txt` | – | – | Copied from the **index** |
| `git restore --staged app.txt` | – | Copied from HEAD | – |
| `git restore --staged --worktree app.txt` | – | From HEAD | From HEAD |
| `git reset --soft X` | Moves to X | – | – |
| `git reset X` (mixed) | Moves | Becomes X | – |
| `git reset --hard X` | Moves | Becomes X | Becomes X, **edits are lost** |

```bash
git restore app.txt && cat app.txt
git restore --staged app.txt && git status -s
git restore app.txt && cat app.txt
```

```text
price = 90
 M app.txt
price = 100
```

The first `restore` gave 90 (the index), not 100 (the commit). That surprises many people.

## Tracked, untracked, ignored

**Tracked** means "it is in the index". Nothing else.

```bash
echo "*.log" > .gitignore
echo "x" > debug.log; echo "y" > new.txt
git status -s --ignored
echo "tracked:"; git ls-files
echo "untracked:"; git ls-files --others --exclude-standard
```

```text
?? .gitignore
?? new.txt
!! debug.log
tracked:
README.md
app.txt
untracked:
.gitignore
new.txt
```

So `.gitignore` has no effect on a file that is already in the index. Take it out first with `git rm --cached file` (the file stays on disk).

Ask which rule ignores a file:

```bash
git check-ignore -v debug.log
```

```text
.gitignore:1:*.log	debug.log
```

## The index during a conflict

In a conflict one path has **three** entries in the index:

```bash
git add . && git commit -qm "Add ignore file"
git switch -q -c sale && echo "price = 50" > app.txt && git commit -qam "Sale"
git switch -q main && echo "price = 120" > app.txt && git commit -qam "Raise"
git merge sale || true
git ls-files --stage app.txt
git show :1:app.txt :2:app.txt :3:app.txt
git merge --abort
```

```text
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
Automatic merge failed; fix conflicts and then commit the result.
100644 f7e1494035a722d5e044a106161c5d4d08fa9123 1	app.txt
100644 1d7a4b227d510ae5a019b0270de6b3688db7ae3f 2	app.txt
100644 05075ed20270b08d33083806325dda1e40149b5b 3	app.txt
price = 100
price = 120
price = 50
```

Stage 1 is the base, 2 is ours, 3 is theirs. `git add app.txt` replaces the three with one normal entry (stage 0). That is all "marking as resolved" means.

## Why Git is fast

The index also keeps each file's size and time. `git status` compares only those numbers and reads a file only when they differ. In a very large repository two settings help more:

| Setting | Effect |
|---|---|
| `core.fsmonitor true` | A small background program tells Git which files changed (macOS, Windows, and Linux in new versions) |
| `core.untrackedCache true` | Remembers folders without new files |

## Useful extra commands

| Command | Meaning |
|---|---|
| `git ls-files -m` / `-d` | Modified / deleted files |
| `git add -N new.txt` | "I will add this later": it appears in `git diff` |
| `git update-index --chmod=+x run.sh` | Set the executable bit (useful on Windows) |
| `git update-index --skip-worktree f` | Hide local changes to a tracked file. Fragile: it can get in the way of switch and pull |

**`--assume-unchanged` is not a way to ignore local settings.** It is a promise for speed, and Git may still overwrite the file. Better: commit `config.example`, and ignore the real `config`.

## A broken index

Error `index file corrupt`? The index can be built again from HEAD. Your files on disk are not touched, only the staging is lost:

```bash
echo "work" >> README.md
rm .git/index
git reset -q
git status -s
```

```text
 M README.md
```

## Common mistakes

- Editing after `git add` and committing the old version. Look for `MM` in `git status -s`.
- Thinking `git restore file` goes back to the last commit. It goes back to the **index**.
- Expecting `.gitignore` to untrack a file.

---

← [Git blame](06-git-blame.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git worktree (my addition)](08-git-worktree.md) →

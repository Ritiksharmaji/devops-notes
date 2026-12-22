# Saving a file, from edit to commit

> Part of **Repositories and basic commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Two kinds of saving

| | Ctrl+S in the editor | `git commit` |
|---|---|---|
| Keeps | Only the newest version | Every version |
| Says who, when and why | No | Yes |
| Can go back | Only with editor undo | Any time |

Git needs both: first save the file on disk, then save it in Git.

## The daily loop

```text
 edit + Ctrl+S  ->  git status  ->  git diff  ->  git add  ->  git diff --staged  ->  git commit  ->  git push
                    which files?    which lines?  choose       last check            save here      share
```

### 1. A project and its server

```bash
git init -q --bare server.git
git clone -q server.git todo 2>/dev/null
cd todo
echo "# Todo" > README.md
git add README.md
git commit -q -m "Initial commit"
git push -q -u origin main
```

### 2. Edit

```bash
cat > todo.txt <<'LIST'
buy milk
call Ravi
LIST
echo "A small list of things to do." >> README.md
```

### 3. Look

```bash
git status -s
git diff
```

```text
 M README.md
?? todo.txt
diff --git a/README.md b/README.md
index 1f60..bba4… 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,2 @@
 # Todo
+A small list of things to do.
```

`git diff` shows only the README. `todo.txt` is untracked, so Git has no old version to compare with.

### 4. Stage and check

```bash
git add todo.txt README.md
git diff --staged --stat
```

```text
 README.md | 1 +
 todo.txt  | 2 ++
 2 files changed, 3 insertions(+)
```

### 5. Commit

```bash
git commit -m "Add todo list and describe the project"
git status
```

```text
[main 98f3…] Add todo list and describe the project
 2 files changed, 3 insertions(+)
 create mode 100644 todo.txt
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

The work is now safe in your local history. `ahead by 1 commit` means it is not on the server yet.

### 6. Push

```bash
git push
git log --oneline
```

```text
To /home/asha/work/server.git
   b6f7..98f3…  main -> main
98f3… Add todo list and describe the project
b6f7… Initial commit
```

## Go back to a saved version

This is the payoff. Spoil the file, then look at the history and restore it:

```bash
echo "oops" > todo.txt
git commit -q -a -m "Break the list"
git log --oneline -- todo.txt
git restore --source=HEAD~1 todo.txt
cat todo.txt
git commit -q -a -m "Bring the list back"
```

```text
df6c… Break the list
98f3… Add todo list and describe the project
buy milk
call Ravi
```

`--source=HEAD~1` takes the file as it was one commit ago. Only this file changes; nothing else moves back.

## How often should I commit?

- When **one small thing** works: a function, a fix, a renamed file.
- Before you try something risky.
- At the end of the day, push your branch too. A commit is history, but on one disk it is **not a backup**.

A half-finished state? Commit it on your own branch and tidy up later, or use `git stash` ([Changes and undo](../06-changes-and-undo/README.md)).

## The shortest version

```bash
echo "read a book" >> todo.txt
git add -A
git commit -q -m "Add a book to the list"
git push -q
git status -sb
```

```text
## main...origin/main
```

## Problems and fixes

| You see | Reason | Fix |
|---|---|---|
| `nothing to commit, working tree clean` | File not saved, or ignored | Save it; `git check-ignore -v <file>` |
| `Changes not staged for commit` after a commit command | You did not `git add` | Add, commit again |
| `Author identity unknown` | No name or email set | `git config --global user.name` and `user.email` |
| `pathspec 'x' did not match any files` | Wrong name or folder | Check with `ls` and `git status` |
| `has no upstream branch` on push | First push of the branch | `git push -u origin <branch>` |

---

← [git status](06-git-status.md) | [Section overview](README.md) · [Quick view](notes.md)

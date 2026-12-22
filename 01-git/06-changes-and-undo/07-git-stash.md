# git stash (my addition)

> Part of **Changes and undo** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The problem

You are in the middle of something. Suddenly you must fix a bug on another branch. The work is not ready for a commit, and `git switch` may refuse:

```bash
git init -q shop
cd shop
echo "home" > index.html
git add .
git commit -q -m "Start"
git switch -q -c feature
echo "feature home" > index.html
git commit -q -a -m "New home"

echo "half done" >> index.html
git switch main || true
```

```text
error: Your local changes to the following files would be overwritten by checkout:
    index.html
Please commit your changes or stash them before you switch branches.
Aborting
```

`git stash` puts your changes in a drawer and gives you a clean working tree. Later you take them out again, on the same branch or another one.

## Put away, take back

```bash
git stash push -m "home page, half done"
git status -sb
git stash list
```

```text
Saved working directory and index state On feature: home page, half done
## feature
stash@{0}: On feature: home page, half done
```

Now fix the bug elsewhere, come back and continue:

```bash
git switch -q main
echo "fix" > fix.txt
git add .
git commit -q -m "Fix bug"

git switch -q feature
git stash pop
```

```text
On branch feature
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
    modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (f547…)
```

Plain `git stash` means `git stash push`. A message costs three seconds and helps a lot next week.

## pop or apply?

| | `git stash pop` | `git stash apply` |
|---|---|---|
| Brings the changes back | Yes | Yes |
| Removes the stash from the list | Yes, if there was no conflict | No |
| Use it when | Normal case | You want it on several branches, or to be careful |

## New files need -u

By default, **untracked files are not stashed**. This surprises everybody once.

```bash
echo "new" > new.js
git stash push -q -m "only tracked"
git status -s
echo "--"
git stash push -q -u -m "new files too"
git status -s
git stash list
```

```text
?? new.js
--
stash@{0}: On feature: new files too
stash@{1}: On feature: only tracked
```

| Option | Stashes |
|---|---|
| (none) | Changes in tracked files, staged and not staged |
| `-u` (`--include-untracked`) | New files too |
| `-a` (`--all`) | Ignored files too (`node_modules`, `.env`). Rarely right |
| `-k` (`--keep-index`) | Stashes all, but leaves the staged part in place too. Good for testing exactly what you will commit |
| `-S` (`--staged`) | Only what is staged |
| `-p` | You choose hunks |
| `-- <path>` | Only these files |

## Work with several stashes

The newest is always `stash@{0}`. The numbers move when you add or remove one.

```bash
git stash show 'stash@{1}'
git stash show -p --include-untracked 'stash@{0}' | tail -3
```

```text
 index.html | 1 +
 1 file changed, 1 insertion(+)
+++ b/new.js
@@ -0,0 +1 @@
+new
```

The quotes protect `{}` in shells such as PowerShell. Newer Git also accepts only the number: `git stash pop 1`.

| Command | Job |
|---|---|
| `git stash list` | All stashes |
| `git stash show -p <stash>` | Its diff |
| `git stash pop <stash>` | Take a certain one |
| `git stash drop <stash>` | Delete one |
| `git stash clear` | **Delete all, without a question** |
| `git stash branch <name> <stash>` | New branch from the old commit, with the stash on it |

```bash
git stash pop -q 'stash@{0}'
git stash pop -q
git status -s
git stash list
```

```text
Already up to date.
 M index.html
?? new.js
```

Both are back, and the list is empty.

`git stash pop --index` also restores what was **staged**. Without it, changes to tracked files come back as not staged.

## Conflicts

If the branch has changed the same lines, `pop` stops with a conflict and **keeps** the stash:

```bash
rm new.js
git stash push -q -m "my text"
echo "other text" > index.html
git commit -q -a -m "Other text"
git stash pop || true
git status -s
```

```text
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
On branch feature
Unmerged paths:
  (use "git restore --staged <file>..." to unstage)
  (use "git add <file>..." to mark resolution)
    both modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
The stash entry is kept in case you need it again.
UU index.html
```

Solve it, then drop the stash by hand:

```bash
printf 'other text\nhalf done\n' > index.html
git restore --staged index.html
git stash drop -q
git status -s
```

```text
 M index.html
```

Too messy? `git stash branch rescue` starts a branch at the commit where you made the stash, so it always applies.

## Dropped by mistake

A stash is a commit inside, so it survives for a while. `drop` prints its hash, and you can apply that:

```bash
git stash push -q -m "important"
hash=$(git rev-parse 'stash@{0}')      # git stash drop prints this hash
git stash drop -q
git stash apply -q "$hash"
git status -s
```

```text
 M index.html
```

Hash not on the screen any more? Search for lost commits:

```bash
git fsck --no-reflogs --unreachable 2>/dev/null | grep commit | wc -l | tr -d ' '
```

```text
11
```

Look at each with `git show <hash>`. Stash messages start with `On <branch>:` or `WIP on <branch>:`.

## Stash or something else?

| Situation | Better |
|---|---|
| Away for minutes, then back | **Stash** |
| Work for days, or before going home | A **WIP commit** on your branch, pushed: `git commit -am "WIP"`, later `git reset --soft HEAD~1` |
| Two branches open at the same time | `git worktree add ../shop-fix main` |
| Update a branch with local edits | `git pull --rebase --autostash` |

Stashes live **only on your computer**. They are not pushed and not in a clone, so they are no backup.

## Common mistakes

- Forgetting `-u`, and finding new files on the wrong branch.
- Ten stashes without a message. After a week nobody knows what they are.
- `git stash clear` to "tidy up".

---

← [Undoing a commit, before and after a push](06-undo-a-commit.md) | [Section overview](README.md) · [Quick view](notes.md)

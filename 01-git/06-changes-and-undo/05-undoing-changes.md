# Undoing changes

> Part of **Changes and undo** (GeeksforGeeks Git tutorial). Notes are in my own words.

## First question: where is the change?

"Undo" means different things in different places. Find the place, then the command is clear.

```text
 working tree  ->  staging area  ->  local commit  ->  pushed commit
 git restore       git restore       git reset         git revert
                   --staged          or --amend
```

## The decision table

| Situation | Command | Do you lose work? |
|---|---|---|
| Throw away edits in a file | `git restore <file>` | **Yes, the edits** |
| Unstage, keep the edits | `git restore --staged <file>` | No |
| Throw away staged and unstaged edits | `git restore --staged --worktree <file>` | **Yes** |
| Get one file from an older commit | `git restore --source=<hash> <file>` | Current edits in that file |
| Delete new, untracked files | `git clean -n`, then `-f` | **Yes, for ever** |
| Last commit: wrong message or a forgotten file | `git commit --amend` | No |
| Undo the last commit, keep it staged | `git reset --soft HEAD~1` | No |
| Undo the last commit, keep the edits | `git reset HEAD~1` | No |
| Undo the last commit and its content | `git reset --hard HEAD~1` | **Yes, uncommitted work too** |
| Undo a commit that is **pushed** | `git revert <hash>` | No |
| Put everything away for a moment | `git stash -u` | No |
| Stop a merge or rebase in the middle | `git merge --abort`, `git rebase --abort` | No |

The golden rule: **not pushed → you may rewrite (`amend`, `reset`). Pushed and shared → add a new commit (`revert`).**

## restore, reset, revert

Three similar names, three jobs:

| | Works on | Moves the branch? | Changes history? |
|---|---|---|---|
| `git restore` | **Files** | No | No |
| `git reset` | The **branch** (and staging, files) | Yes, back | Yes, removes commits from it |
| `git revert` | A **commit** | Forward, by a new commit | No, only adds |

## git restore: files

```bash
git init -q shop
cd shop
echo "price 10" > cart.txt
git add .
git commit -q -m "Add cart"

echo "price 99999" > cart.txt
git restore cart.txt
cat cart.txt
```

```text
price 10
```

**Warning:** the edit is gone. Git never stored it, so only your editor's undo or local history can help. Look at `git diff` first. To pick only some parts: `git restore -p cart.txt`.

Without `--source`, restore copies from the **staging area**. So a staged edit survives a plain `git restore`:

```bash
echo "price 20" > cart.txt
git add cart.txt
git restore cart.txt
echo "still: $(cat cart.txt)"
git restore --staged --worktree cart.txt
echo "now:   $(cat cart.txt)"
```

```text
still: price 20
now:   price 10
```

With `--staged`, it copies from the last commit (HEAD).

| Old command | Today |
|---|---|
| `git checkout -- file` | `git restore file` |
| `git checkout <hash> -- file` | `git restore --source=<hash> --staged --worktree file` |
| `git reset HEAD file` | `git restore --staged file` |

The old ones still work. `restore` and `switch` were split off because `checkout` had too many jobs, and a small typing mistake could delete edits.

## git reset: move the branch back

```bash
echo "tax 2" >> cart.txt
git commit -q -a -m "Add tax"
echo "coupon" >> cart.txt
git commit -q -a -m "Add coupon"
git log --oneline
```

```text
a558… Add coupon
9114… Add tax
aaaa… Add cart
```

```text
 A <--- B <--- C   <- main          git reset HEAD~1

 A <--- B   <- main                 C has no branch now, but is still in the reflog
         \
          C
```

`HEAD~1` = one commit before the current one. The three modes differ in **how much comes back with the branch**:

| Mode | Branch | Staging area | Files | The content of C is now |
|---|---|---|---|---|
| `--soft` | Moves | Stays | Stay | Staged |
| `--mixed` (default) | Moves | Reset | Stay | Edited, not staged |
| `--hard` | Moves | Reset | **Reset** | Gone from your files |

Try all three. `ORIG_HEAD` is where the branch was before the reset, so we can always return:

```bash
git reset --soft HEAD~1
echo "soft:  [$(git status -s)]"
git reset -q --hard ORIG_HEAD

git reset -q --mixed HEAD~1
echo "mixed: [$(git status -s)]"
git commit -q -a -m "Add coupon"

git reset --hard HEAD~1
echo "hard:  [$(git status -s)]"
cat cart.txt
```

```text
soft:  [M  cart.txt]
mixed: [ M cart.txt]
HEAD is now at 9114… Add tax
hard:  []
price 10
tax 2
```

`--soft` is also the easy way to join the last commits into one: `git reset --soft HEAD~3`, then `git commit`.

There is a careful cousin of `--hard`: **`--keep`**. It also resets the files, but stops if you have uncommitted changes in files that it must change.

```bash
git reset -q --hard ORIG_HEAD
echo "my unsaved work" >> cart.txt
git reset --keep HEAD~1 || true
tail -1 cart.txt
```

```text
error: Entry 'cart.txt' not uptodate. Cannot merge.
fatal: Could not reset index file to revision 'HEAD~1'.
my unsaved work
```

## git revert: a new, opposite commit

```bash
git restore cart.txt
git revert --no-edit HEAD
git log --oneline
cat cart.txt
```

```text
[main 3126…] Revert "Add coupon"
 Date: …
 1 file changed, 1 deletion(-)
3126… Revert "Add coupon"
a558… Add coupon
9114… Add tax
aaaa… Add cart
price 10
tax 2
```

Nothing was removed from the history. A new commit takes the coupon line out. Everybody can pull it normally, so this is the right way for shared branches. Details, conflicts and merges: [Undoing a commit](06-undo-a-commit.md).

## Look at an old version, without undoing

```bash
git switch --detach HEAD~2
cat cart.txt
git switch main
```

```text
HEAD is now at 9114… Add tax
price 10
tax 2
Previous HEAD position was 9114… Add tax
Switched to branch 'main'
```

You are on no branch for a moment (**detached HEAD**). Look around, then go back. To start work from there: `git switch -c <new-branch>`.

## Get lost work back

| Lost | Chance | How |
|---|---|---|
| A commit (`reset --hard`, `amend`, deleted branch, bad rebase) | **Good** | `git reflog` |
| Content that was staged once | Fair | `git fsck --lost-found` |
| A dropped stash | Fair | `git fsck --no-reflogs --unreachable` |
| Edits that were never staged | **None in Git** | Editor's local history |
| Files deleted by `git clean` | **None in Git** | Backup |

**A lost commit:**

```bash
git reset -q --hard HEAD~2
git log --oneline
echo "-- reflog"
git reflog -3
git reset -q --hard 'HEAD@{1}'
echo "-- back again"
git log --oneline
```

```text
9114… Add tax
aaaa… Add cart
-- reflog
9114… HEAD@{0}: reset: moving to HEAD~2
3126… HEAD@{1}: checkout: moving from 9114… to main
9114… HEAD@{2}: checkout: moving from main to HEAD~2
-- back again
3126… Revert "Add coupon"
a558… Add coupon
9114… Add tax
aaaa… Add cart
```

The **reflog** is your private diary of where HEAD has been. Entries normally live 90 days (30 days if the commit is on no branch). It is local: it is never pushed, and a fresh clone has an empty one. More: [History and debugging](../07-history-and-debugging/README.md).

**Staged, never committed, then lost:**

```bash
echo "two hours of work" > report.txt
git add report.txt
git reset -q --hard
ls
git fsck --lost-found 2>/dev/null | grep blob
cat .git/lost-found/other/*
```

```text
cart.txt
dangling blob d173…
dangling blob 7d27…
two hours of work
price 20
```

The file is not on disk any more, but `git add` had stored its content. The second blob is `price 20`, which we staged and threw away earlier. File names are lost, so you must look at the contents. Do it soon: Git cleans up such objects after some time (two weeks by default).

## Common mistakes

- `git reset --hard` with uncommitted work. Run `git status` first, and `git stash -u` if unsure.
- `git reset` on a pushed shared branch, then `--force`.
- Expecting `git revert HEAD~2` to go **back to** that commit. It undoes **only that one** commit.
- Expecting `reset --hard` to delete untracked files. It doesn't.
- Panic. Stop, don't run random commands from the internet, and read `git reflog`.

---

← [Adding an empty directory](04-add-an-empty-directory.md) | [Section overview](README.md) · [Quick view](notes.md) | [Undoing a commit, before and after a push](06-undo-a-commit.md) →

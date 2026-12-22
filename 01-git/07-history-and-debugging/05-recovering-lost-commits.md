# Recovering lost commits

> Part of **History and debugging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## First: stay calm

A commit is almost never gone at once. `reset`, `rebase`, `commit --amend` and `branch -D` only move or delete **pointers**. The commits stay in the repository for weeks.

```text
A --- B --- C --- D      after  git reset --hard B
      ^                  C and D still exist,
      main               but no branch points to them
```

So the plan is always the same: **find the hash, then give it a name.**

```text
1. git reflog                      find it
2. git show <hash>                 check it
3. git branch rescue <hash>        save it
```

Two rules while you search: don't run `git gc` or any prune command, and don't try random `reset --hard` commands.

## Case 1: after git reset --hard

```bash
git init -q shop && cd shop
for n in A B C D; do echo "$n" > "$n.txt"; git add .; git commit -qm "Commit $n"; done
git reset --hard HEAD~2
git log --oneline
```

```text
HEAD is now at 218115b Commit B
218115b (HEAD -> main) Commit B
53e534d Commit A
```

```bash
git reflog -3
git branch rescue "$(git rev-parse 'HEAD@{1}')"
git log --oneline rescue
```

```text
218115b (HEAD -> main) HEAD@{0}: reset: moving to HEAD~2
ef52540 HEAD@{1}: commit: Commit D
6f31f82 HEAD@{2}: commit: Commit C
ef52540 (rescue) Commit D
6f31f82 Commit C
218115b (HEAD -> main) Commit B
53e534d Commit A
```

`HEAD@{1}` is the place before the reset. If all is good, bring `main` there with `git merge rescue`:

```bash
git merge --ff-only rescue
git branch -d rescue
```

```text
Updating 218115b..ef52540
Fast-forward
 C.txt | 1 +
 D.txt | 1 +
 2 files changed, 2 insertions(+)
 create mode 100644 C.txt
 create mode 100644 D.txt
Deleted branch rescue (was ef52540).
```

## Case 2: a deleted branch

```bash
git switch -q -c feature
echo pay > pay.txt && git add . && git commit -qm "Add payment"
git switch -q main
git branch -D feature
```

```text
Deleted branch feature (was c8fd9a8).
```

Copy the hash from the message. If the terminal is closed, look for it in the reflog:

```bash
git reflog --grep-reflog="Add payment" --format='%h %gs'
LOST=$(git reflog --grep-reflog="commit: Add payment" --format=%h -1)
git branch feature "$LOST"
git log --oneline -1 feature
```

```text
c8fd9a8 commit: Add payment
c8fd9a8 (feature) Add payment
```

If the branch was pushed, it is even easier: `git switch feature` takes it from `origin/feature`.

## Case 3: a bad amend or rebase

`--amend` makes a **new** commit and leaves the old one behind:

```bash
echo "good text" > D.txt && git commit -qam "Improve D"
echo "oops" > D.txt && git commit -qa --amend -m "Improve D (broken)"
git show 'HEAD@{1}:D.txt'
git reset --soft 'HEAD@{1}'
git log --oneline -1
```

```text
good text
4792e09 (HEAD -> main) Improve D
```

`--soft` goes back to the old commit and keeps the newer version of the files staged.

After a **rebase**, use the branch's own reflog. The whole rebase is **one** entry there: `git reset --hard 'feature@{1}'`. `ORIG_HEAD` also works if you did nothing else since.

## Case 4: nothing in the reflog

`git fsck` checks all objects, and can list those that nobody points to:

```bash
git restore --staged --worktree .
echo "hidden" > h.txt && git add . && git commit -qm "Hidden work"
git reset -q --hard HEAD~1
git fsck --no-reflogs --no-progress --unreachable | grep commit | cut -d' ' -f3 > ../found.txt
git log --no-walk --oneline --stdin < ../found.txt
```

```text
62b6300 Hidden work
64a030d Improve D (broken)
```

`--no-reflogs` means "don't count the reflog as a pointer", so commits known only there are shown too. `git fsck --lost-found` also writes them to `.git/lost-found/`.

## Case 5: a dropped stash

A stash is a commit too. `git stash drop` prints its hash:

```bash
echo "half done" > A.txt
git stash -q
git stash drop | tee ../drop.txt
HASH=$(sed 's/.*(\(.*\)).*/\1/' ../drop.txt)
git stash apply "$HASH"
cat A.txt
```

```text
Dropped refs/stash@{0} (38de9f99fc435b1681d869db65e6e72e59842aed)
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   A.txt

no changes added to commit (use "git add" and/or "git commit -a")
half done
```

Lost the message? `git fsck --no-reflogs --unreachable` finds it. Look for a commit called "WIP on main: …".

## Case 6: staged, but never committed

`git add` already stores the file's content. If a `reset --hard` deleted it, the content still exists as a **blob** without a name:

```bash
git restore A.txt
echo "my long text" > essay.txt
git add essay.txt
git reset -q --hard
ls essay.txt || true
BLOB=$(git fsck --no-progress --lost-found | awk '/dangling blob/ {print $3}' | while read -r b; do
  if git cat-file -p "$b" | grep -q "long text"; then echo "$b"; fi; done)
git cat-file -p "$BLOB" > essay.txt
cat essay.txt
```

```text
ls: essay.txt: No such file or directory
my long text
```

## Case 7: a colleague's force-push deleted your commits

They are still in **your** clone. `git reflog show origin/main` lists where the server branch was before the last fetch. Create a branch from the older hash, and talk to your colleague before you push.

## What can't be recovered by Git

| Lost | Chance |
|---|---|
| Committed work | Very good, for weeks |
| Stashed work | Good |
| Staged work | Possible with `fsck`, names are gone |
| **Changed but never staged** | **None.** Try your editor's local history (VS Code: Timeline) |
| Untracked files after `git clean -f` | None |
| Everything, after `gc --prune=now` | None, look for another clone |

This is why "commit early, commit often" is good advice. You can always clean up later with a squash.

## Common mistakes

- Cloning again and deleting the old folder. You delete the reflog and with it the lost commits.
- Counting on the server: GitHub does not show your local reflog.
- Recovering with `reset --hard` while you have new uncommitted work. `git branch rescue <hash>` never destroys anything.

---

← [Refs and the reflog](04-refs-and-reflog.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git blame](06-git-blame.md) →

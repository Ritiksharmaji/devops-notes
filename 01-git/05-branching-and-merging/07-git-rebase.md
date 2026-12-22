# Git rebase

> Part of **Branching and merging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it does

**Rebase** takes the commits of your branch and **makes them again on top of another commit**. The result looks as if you had started your work today.

```text
Before:  A --- B --- E             <- main
                \
                 C --- D           <- feature

git switch feature
git rebase main

After:   A --- B --- E             <- main
                      \
                       C' --- D'   <- feature
```

`C'` and `D'` have the same changes and messages, but they are **new commits with new hashes**. The old `C` and `D` are no longer on any branch. Remember this: everything good and bad about rebase follows from it.

## Try it

```bash
git init -q shop && cd shop
echo "home" > index.html && git add . && git commit -qm "Add home page"
git switch -q -c feature/cart
echo "cart" > cart.html && git add . && git commit -qm "Add cart page"
echo "total" >> cart.html && git commit -qam "Show total"
git switch -q main
echo "about" > about.html && git add . && git commit -qm "Add about page"
git log --oneline --graph --all
```

```text
* ce0a191 (HEAD -> main) Add about page
| * 989c8d9 (feature/cart) Show total
| * 8b0bd3f Add cart page
|/
* 0d69672 Add home page
```

```bash
git switch -q feature/cart
git rebase main
git log --oneline --graph --all
```

```text
Rebasing (1/2)
Rebasing (2/2)
Successfully rebased and updated refs/heads/feature/cart.
* 3a969e9 (HEAD -> feature/cart) Show total
* ddf9a1c Add cart page
* ce0a191 (main) Add about page
* 0d69672 Add home page
```

The fork is gone, and the hashes of the two cart commits changed. Now `main` can take the feature with a simple fast-forward:

```bash
git switch -q main
git merge feature/cart
```

```text
Updating ce0a191..3a969e9
Fast-forward
```

## The golden rule

> **Don't rebase commits that other people already have.**

Suppose you pushed `C` and `D`, and Ravi built `F` on top of them. You rebase and force-push. Now the server has `C' D'`, Ravi has `C D F`. When he pulls, the same changes exist twice, and he must clean it up.

| Branch | Rebase? |
|---|---|
| Local, never pushed | Yes, freely |
| Pushed, but only you use it (your PR branch) | Yes, then `git push --force-with-lease` |
| Shared with others | Only after everybody agreed |
| `main`, `develop`, release branches | **Never** |

## Push after a rebase

The server has the old commits, so a normal push is rejected:

```bash
git init -q --bare ../server.git
git remote add origin ../server.git
git switch -q -c feature/search HEAD~1
echo "search" > search.html && git add . && git commit -qm "Add search"
git push -q -u origin main feature/search
git rebase -q main
git push || true
```

```text
To ../server.git
 ! [rejected]        feature/search -> feature/search (non-fast-forward)
error: failed to push some refs to '../server.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

**Don't follow the hint and `git pull`** here: it would mix old and new commits. You rewrote the branch on purpose, so replace it:

```bash
git push --force-with-lease
```

```text
To ../server.git
 + 6ff1185...29a5a11 feature/search -> feature/search (forced update)
```

`--force-with-lease` overwrites only if the server branch is still where you last saw it. If a colleague pushed in between, it stops. Plain `--force` would delete their commit. Tools that fetch in the background can weaken this check, so add `--force-if-includes` for more safety.

## Conflicts in a rebase

Commits are replayed **one by one**, so a rebase can stop several times.

```bash
git switch -q -c feature/title main
echo "home: big sale" > index.html && git commit -qam "Sale title"
git switch -q main
echo "home: welcome" > index.html && git commit -qam "Welcome title"
git switch -q feature/title
git rebase main || true
```

```text
Rebasing (1/1)
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
error: could not apply 29d612d... Sale title
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
Could not apply 29d612d... # Sale title
```

```bash
cat index.html
```

```text
<<<<<<< HEAD
home: welcome
=======
home: big sale
>>>>>>> 29d612d (Sale title)
```

Look: `HEAD` ("ours") is **main**, and "theirs" is **your** commit. It is the opposite of a merge, because Git stands on `main` and applies your commits to it.

```bash
echo "home: welcome to the big sale" > index.html
git add index.html
git rebase --continue
git log --oneline -3
```

```text
[detached HEAD 8c39569] Sale title
 1 file changed, 1 insertion(+), 1 deletion(-)
Successfully rebased and updated refs/heads/feature/title.
8c39569 (HEAD -> feature/title) Sale title
55dbda5 (main) Welcome title
3a969e9 (origin/main, feature/cart) Show total
```

| Command | Meaning |
|---|---|
| `git rebase --continue` | Solved, go on |
| `git rebase --skip` | Leave this commit out |
| `git rebase --abort` | Stop, go back to the start |

## Merge or rebase?

| | Merge | Rebase |
|---|---|---|
| History | Shows what really happened, with forks | One straight line |
| Old commits | Stay the same | Replaced by new ones |
| Conflicts | Solved once | Maybe once per commit |
| On shared branches | Safe | Dangerous |
| Undo | `git reset`, `git revert -m 1` | `git reflog` |

A common team habit: **rebase your own branch** on `main` to keep it fresh, then **merge it through a pull request**. Neither is "the right one". Follow your team.

## pull with rebase

`git pull` = `git fetch` + merge (or rebase). `git pull --rebase` puts your unpushed commits on top of the server's new ones, so there are no "Merge branch 'main' of …" commits. To make it the default:

```bash
git config --global pull.rebase true
git config --global rebase.autoStash true
```

`autoStash` puts uncommitted changes aside and brings them back after.

## Move a branch to another base: --onto

You started `b` from `a`, but `b` should start from `main`:

```bash
git switch -q -c a main && echo a > a.txt && git add . && git commit -qm "A work"
git switch -q -c b && echo b > b.txt && git add . && git commit -qm "B work"
git rebase -q --onto main a b
git log --oneline -2
```

```text
b2428d6 (HEAD -> b) B work
55dbda5 (main) Welcome title
```

Read it as: "take the commits after `a` up to `b`, and put them on `main`."

For stacked branches, `git rebase --update-refs` also moves the branches in the middle.

## Undo a rebase

The old commits still exist. Right after the rebase, `ORIG_HEAD` points to the old tip; later use the branch's reflog:

```bash
git reflog show b -2
git reset --hard 'b@{1}'
git log --oneline -3
```

```text
b2428d6 (HEAD -> b) b@{0}: rebase (finish): refs/heads/b onto 55dbda573ec4fec38d83d436cb32a40bd7638870
3de2138 b@{1}: commit: B work
HEAD is now at 3de2138 B work
3de2138 (HEAD -> b) B work
6e9e760 (a) A work
55dbda5 (main) Welcome title
```

`reset --hard` also deletes uncommitted changes, so check `git status` first.

## Common mistakes

- Rebasing `main` onto your feature. You should stand on the **feature** and rebase onto `main`.
- `git commit` instead of `git rebase --continue` after solving a conflict.
- Pulling after a rebase because the push was rejected.
- Plain `--force`.

---

← [Merge strategies](06-merge-strategies.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git squash](08-git-squash.md) →

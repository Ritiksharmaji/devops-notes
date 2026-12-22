# Git merge

> Part of **Branching and merging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it does

`git merge feature` brings the commits of `feature` **into the branch you are on**. First stand on the receiving branch, then merge the other one:

```text
git switch main
git merge feature        ->  main changes, feature does not
```

Git finds the **merge base**: the last commit both branches share. What happens next depends on whether the current branch has moved since then.

## Case 1: fast-forward

`main` got no new commits, so there is nothing to combine. Git just moves the pointer forward.

```text
Before:  A --- B            <- main
                \
                 C --- D    <- feature

After:   A --- B --- C --- D    <- main, feature
```

```bash
git init -q shop && cd shop
echo "home" > index.html && git add . && git commit -qm "Add home page"
git switch -q -c feature/cart
echo "cart" > cart.html && git add . && git commit -qm "Add cart page"
git switch -q main
git merge feature/cart
git log --oneline --graph
```

```text
Updating 0c292eb..e09b229
Fast-forward
 cart.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 cart.html
* e09b229 (HEAD -> main, feature/cart) Add cart page
* 0c292eb Add home page
```

No new commit, straight history. It can never conflict.

## Case 2: three-way merge

Both branches have new commits. Git compares **three** versions (the merge base and the two tips), combines the changes, and saves the result as a **merge commit** with two parents.

```text
Before:  A --- B --- E          <- main
                \
                 C --- D        <- feature

After:   A --- B --- E --- M    <- main
                \         /
                 C ----- D      <- feature
```

```bash
git switch -q -c feature/footer
echo "footer" > footer.html && git add . && git commit -qm "Add footer"
git switch -q main
echo "about" > about.html && git add . && git commit -qm "Add about page"
git merge feature/footer -m "Merge feature/footer"
git log --oneline --graph
```

```text
Merge made by the 'ort' strategy.
 footer.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 footer.html
*   22e486d (HEAD -> main) Merge feature/footer
|\
| * 7197cd9 (feature/footer) Add footer
* | d8860b8 Add about page
|/
* e09b229 (feature/cart) Add cart page
* 0c292eb Add home page
```

Without `-m`, Git opens your editor with a ready message. Save and close to accept it, or use `--no-edit`.

How the three versions are combined, for each part of a file:

| Base → current branch | Base → other branch | Result |
|---|---|---|
| Not changed | Changed | Take the change |
| Changed | Not changed | Keep the change |
| Changed | Changed in the same way | Keep it once |
| Changed | Changed differently, same place | **Conflict**: you decide |

`HEAD^1` is the first parent (where you were), `HEAD^2` the second (what you merged in):

```bash
git log -1 --format='%h parents: %p' 
git show -s --oneline HEAD^1 HEAD^2
git merge-base HEAD^1 HEAD^2
```

```text
22e486d parents: d8860b8 7197cd9
d8860b8 Add about page
7197cd9 (feature/footer) Add footer
e09b229cb82fd5e3f9f6c5860f3f9edad504e347
```

## Case 3: --no-ff

`--no-ff` ("no fast-forward") makes a merge commit **even when a fast-forward is possible**:

```bash
git switch -q -c feature/search
echo "s1" > search.js && git add . && git commit -qm "Search: add box"
echo "s2" >> search.js && git commit -qam "Search: add results"
git switch -q main
git merge --no-ff feature/search -m "Merge feature/search"
git log --oneline --graph -4
```

```text
Merge made by the 'ort' strategy.
 search.js | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 search.js
*   5f9ccd8 (HEAD -> main) Merge feature/search
|\
| * 2e0a6f4 (feature/search) Search: add results
| * 13ee5c6 Search: add box
|/
*   22e486d Merge feature/footer
|\
```

Why do it? The two commits stay visible as **one feature**. `git log --first-parent` gives a clean list of features, and one command can undo all of it (`git revert -m 1 <merge>`). GitHub's **Create a merge commit** button works this way.

| Option | Result | Use it when |
|---|---|---|
| (default, `--ff`) | Fast-forward if possible, else merge commit | Everyday local work |
| `--no-ff` | Always a merge commit | You want to see each feature in history |
| `--ff-only` | Fast-forward or **stop** | You never want a surprise merge commit |
| `--squash` | One plain change, not committed | See [Git squash](08-git-squash.md) |

```bash
git switch -q -c topic HEAD~1
echo "t" > t.txt && git add . && git commit -qm "Topic work"
git switch -q main
git merge --ff-only topic || true
```

```text
hint: Diverging branches can't be fast-forwarded, you need to either:
hint:
hint: 	git merge --no-ff
hint:
hint: or:
hint:
hint: 	git rebase
hint:
hint: Disable this message with "git config set advice.diverging false"
fatal: Not possible to fast-forward, aborting.
```

Many people use `git config --global pull.ff only`, so `git pull` never makes a merge commit without asking.

## Before and after

```bash
git log --oneline main..topic
git diff --stat main...topic
git merge-tree --write-tree --name-only main topic
```

```text
fb08dd1 (topic) Topic work
 t.txt | 1 +
 1 file changed, 1 insertion(+)
39ce0e966152401acb90072843736383d3050d7a
```

- `main..topic` (two dots in `log`): commits that would come in.
- `main...topic` (three dots in `diff`): what `topic` changed since the merge base. This is what a pull request shows.
- `merge-tree` tries the merge **without touching your files**. It exits with 1 if there would be conflicts.

## Undo a merge

| Situation | Command |
|---|---|
| Merge stopped with conflicts | `git merge --abort` |
| Merged locally, **not pushed** | `git reset --keep ORIG_HEAD` |
| Already pushed | `git revert -m 1 <merge commit>` |

`ORIG_HEAD` is where the branch was before the merge. `reset --keep` stops instead of deleting uncommitted changes; `--hard` would delete them.

```bash
git merge -q topic -m "Merge topic"
git reset --keep ORIG_HEAD
git log --oneline -1
```

```text
5f9ccd8 (HEAD -> main) Merge feature/search
```

**Trap:** after you revert a merge, merging the same branch again brings back nothing, because Git thinks its commits are already in. Revert the revert first, then merge the new work.

## Common mistakes

- Standing on the wrong branch. Check `git status` before you merge.
- Merging an old local `main`. Fetch first, and merge `origin/main`.
- Starting a merge with uncommitted changes. Commit or stash first, so that `--abort` can restore everything.

---

← [Pushing, renaming and deleting branches](03-push-rename-and-delete-branches.md) | [Section overview](README.md) · [Quick view](notes.md) | [Merge conflicts, step by step](05-merge-conflicts.md) →

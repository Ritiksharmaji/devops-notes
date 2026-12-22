# Moving the latest commits to a new branch

> Part of **Advanced usage and fixes** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The problem

You made three commits and then notice that you are on `main`. They should be on a feature branch.

```text
now:     A---B---C---D---E   main          (C, D, E are the feature)

wanted:  A---B               main
              \
               C---D---E     feature/cart
```

Good news: a branch is only a **name that points to a commit**. So you don't move commits. You add one name and move another.

## The commits are not pushed yet

```bash
git init -q --bare server.git
git clone -q server.git shop 2>/dev/null && cd shop
for s in "Add home page" "Add menu"; do echo "$s" >> app.txt; git add .; git commit -qm "$s"; done
git push -q origin main
for s in "Add cart" "Add total" "Add coupons"; do echo "$s" >> app.txt; git add .; git commit -qm "$s"; done
git status -sb
```

```text
## main...origin/main [ahead 3]
```

`[ahead 3]`: three commits that the server does not have. Now fix it:

```bash
git status --short                 # 1. must be empty: no unsaved changes
git switch -c feature/cart         # 2. new name on the newest commit
git branch -f main origin/main     # 3. move main back to what the server has
git log --oneline --graph --decorate --all
```

```text
Switched to a new branch 'feature/cart'
branch 'main' set up to track 'origin/main'.
* 95b8… (HEAD -> feature/cart) Add coupons
* debf… Add total
* 67c7… Add cart
* 894d… (origin/main, main) Add menu
* 0ade… Add home page
```

That's all. Why this way is safe:

- `git switch -c` takes your commits (and even unsaved changes) with you.
- `git branch -f` moves only the name `main`. It does not touch your files, because you are on another branch.

To move back by a number instead: `git branch -f main main~3`.

### The way in most tutorials

```bash
# no-run  (same result, but one step can lose work)
git branch feature/cart
git reset --hard HEAD~3
git switch feature/cart
```

> **Warning.** `git reset --hard` deletes uncommitted changes, and they are **not** in the reflog. The version above does not have this risk.

If you ran the reset without creating the branch first, the commits are still in the reflog: `git reflog`, then `git branch feature/cart <id>`.

## The target branch already exists

Copy the commits with `cherry-pick`, then move `main` back.

```bash
git switch -q main
echo "footer" > footer.txt && git add . && git commit -qm "Add footer"
echo "logo" > logo.txt && git add . && git commit -qm "Add logo"

git branch design origin/main              # a branch that existed before
git switch -q design
git cherry-pick origin/main..main          # all commits of main that are not on the server
git branch -f main origin/main
git log --oneline --graph --decorate --all
```

```text
* d2f4… (HEAD -> design) Add logo
* 64c6… Add footer
| * 95b8… (feature/cart) Add coupons
| * debf… Add total
| * 67c7… Add cart
|/  
* 894d… (origin/main, main) Add menu
* 0ade… Add home page
```

The copies have **new ids**, because their time of commit or their parent is different.

## Only some of the commits

`main` has two new commits; only the last one belongs to a feature.

```bash
git switch -q main
echo "fix" > fix.txt && git add . && git commit -qm "Fix menu"
echo "wish list" > wish.txt && git add . && git commit -qm "Start wish list"

git switch -qc feature/wish origin/main    # start from a clean point
git cherry-pick main                       # take the newest commit of main
git branch -f main main~1                  # and remove it from main
git log --oneline main -2
git log --oneline feature/wish -2
```

```text
[feature/wish cc86…] Start wish list
 1 file changed, 1 insertion(+)
 create mode 100644 wish.txt
3b89… Fix menu
3c14… Add menu
cc86… Start wish list
3c14… Add menu
```

## The commits are already pushed

Then other people may have them. Don't move `main` back on the server. Create the feature branch and **undo** the commits on `main` with new ones:

```bash
git switch -q main
echo "beta" > beta.txt && git add . && git commit -qm "Add beta page"
git push -q origin main

git branch feature/beta                    # keep the work
git revert --no-edit HEAD                  # take it out of main
git push -q origin main
git log --oneline -2
```

```text
[main 136d…] Revert "Add beta page"
 1 file changed, 1 deletion(-)
 delete mode 100644 beta.txt
136d… Revert "Add beta page"
371b… Add beta page
```

**Trap:** when you later merge `feature/beta`, Git thinks its commit is already in `main`, and the change does **not** come back. First revert the revert (`git revert <id of the revert>`) on the feature branch, then merge.

## Which way?

| Situation | Do |
|---|---|
| Not pushed, new branch | `git switch -c X`, then `git branch -f main origin/main` |
| Not pushed, branch exists | `cherry-pick` to it, then `git branch -f main origin/main` |
| Not committed at all yet | Only `git switch -c X`. The changes come with you |
| Pushed to a shared branch | New branch + `git revert` |

## Common mistakes

- **Counting wrong** in `HEAD~3`. Use `origin/main` when it is the right place, or check with `git log --oneline` first.
- **`origin/main` is old.** It is the last state you fetched. That is fine here, because your commits come after it.
- **Running `git pull` on `main`** before the fix. It adds a merge commit, and the counting gets harder.
- To prevent it: protect `main` on the server, so a direct push is refused.

---

← [Exporting a project](01-export-a-project.md) | [Section overview](README.md) · [Quick view](notes.md) | [Pack objects and storage](03-pack-objects-and-storage.md) →

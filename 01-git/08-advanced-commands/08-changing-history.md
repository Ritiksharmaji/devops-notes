# Changing history

> Part of **Advanced commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

While you work, commits are often messy: "fix", "fix again", "typo". Before you share them, you can clean them up, so a reviewer sees a few clear steps.

A commit can never be edited. Git makes a **new** commit and moves the branch to it. The commits after it must be made again too, because each one stores the id of its parent.

```text
before:  A---B---C---D    main
edit B:  A---B'--C'--D'   main      (B, C, D stay in the reflog for a while)
```

> **The golden rule: change only commits that nobody else uses.** Commits on your laptop or on your own feature branch are fine. For a shared branch such as `main`, use `git revert`, which adds a new commit instead.

## Which tool?

| I want to change | Use |
|---|---|
| The last commit (message or files) | `git commit --amend` |
| Several recent commits | `git rebase -i` |
| One older commit, no conflicts expected | `git history` (new, experimental) or a fixup commit |
| Remove a file or text from **all** history | [`git filter-repo`](09-leaked-secrets-and-filter-repo.md) |
| A commit that others already have | `git revert` |

## The last commit: --amend

```bash
git init -q shop && cd shop
echo "home" > index.html && git add . && git commit -qm "Add home page"
echo "cart" > cart.html && git add . && git commit -qm "Ad cart"
echo "total" > total.js && git add total.js

git commit -q --amend -m "Add cart"      # new message + the staged file
git show --stat --format=%s
```

```text
Add cart

 cart.html | 1 +
 total.js  | 1 +
 2 files changed, 2 insertions(+)
```

`git commit --amend --no-edit` keeps the message and only adds the staged files.

## Interactive rebase

Make a messy branch first:

```bash
git switch -qc feature/coupons
echo "coupon box" > coupon.html && git add . && git commit -qm "Add coupon box"
echo "apply()" > coupon.js && git add . && git commit -qm "wip"
echo "debug" > notes.tmp && git add . && git commit -qm "Temp notes"
echo "apply(code)" > coupon.js && git commit -qam "fix wip"
git log --oneline main..
git branch backup
```

```text
c253… fix wip
cecd… Temp notes
bd02… wip
c3a6… Add coupon box
```

`git branch backup` is a cheap safety net: a name on the old commits.

`git rebase -i main` opens a **to-do list** in your editor. The **oldest commit is at the top**, the opposite of `git log`:

```text
pick 1a2b…  # Add coupon box
pick 3c4d…  # wip
pick 5e6f…  # Temp notes
pick 7a8b…  # fix wip
```

Change the words, save and close:

```text
pick   1a2b…  # Add coupon box
reword 3c4d…  # wip                 <- ask me for a better message
fixup  7a8b…  # fix wip             <- moved up, melted into the line above
drop   5e6f…  # Temp notes          <- throw away
```

| Word | Short | Does |
|---|---|---|
| `pick` | `p` | Keep the commit |
| `reword` | `r` | Keep it, change the message |
| `edit` | `e` | Stop here, so you can change files or split it |
| `squash` | `s` | Join with the commit above, and edit both messages |
| `fixup` | `f` | Join with the commit above, drop this message |
| `drop` | `d` | Remove the commit. Deleting the line does the same |
| `exec` | `x` | Run a command here, for example the tests |
| `break` | `b` | Stop here; go on with `git rebase --continue` |

These notes must run without an editor, so here two small scripts do the typing. `GIT_SEQUENCE_EDITOR` edits the list, and `GIT_EDITOR` edits the message. In real work you leave them out.

```bash
cat > ../todo.sh <<'EOF'
awk '/ wip$/ && !/fix wip/ {sub(/^pick/,"reword"); w=$0; next}
     /Temp notes/          {sub(/^pick/,"drop"); d=$0; next}
     /fix wip/             {sub(/^pick/,"fixup"); print w; print; print d; next}
     {print}' "$1" > "$1.new" && mv "$1.new" "$1"
grep -E '^(pick|reword|fixup|drop)' "$1" >&2
EOF
GIT_SEQUENCE_EDITOR='sh ../todo.sh' \
GIT_EDITOR='sed -i.bak "1s/.*/Apply coupon code/"' \
  git rebase -q -i main
echo "--- result"
git log --oneline main..
ls; cat coupon.js
```

```text
pick c3a6… # Add coupon box
reword bd02… # wip
fixup c253… # fix wip
drop cecd… # Temp notes
[detached HEAD 2c3a…] Apply coupon code
 1 file changed, 1 insertion(+)
 create mode 100644 coupon.js
--- result
c1a9… Apply coupon code
c3a6… Add coupon box
cart.html
coupon.html
coupon.js
index.html
total.js
apply(code)
```

Four messy commits became two clear ones.

### If something goes wrong

| Situation | Command |
|---|---|
| Conflict: fix the files, `git add` them, then | `git rebase --continue` |
| Stop and go back to the start | `git rebase --abort` |
| Finished, but the result is bad | `git reset --hard ORIG_HEAD`, or use the reflog or your backup branch |

`git reset --hard` also throws away uncommitted changes, so run `git status` first.

```bash
git reset -q --hard backup       # undo the whole rebase
git log --oneline main.. | wc -l | tr -d ' '
git reset -q --hard "HEAD@{1}"   # changed my mind: back to the clean version
git log --oneline main..
```

```text
4
c1a9… Apply coupon code
c3a6… Add coupon box
```

## Fixup commits and autosquash

You find a small error in an **older** commit. Mark the correction for that commit, and let Git sort the list for you.

```bash
echo "coupon box, wider" > coupon.html
git add coupon.html
git commit -q --fixup ":/Add coupon box"
git log --oneline main..
GIT_SEQUENCE_EDITOR=true git rebase -q -i --autosquash main
echo "--- after"
git log --oneline main..
```

```text
6ef9… fixup! Add coupon box
c1a9… Apply coupon code
c3a6… Add coupon box
--- after
9e92… Apply coupon code
20e6… Add coupon box
```

`:/text` means "the newest commit whose message contains this text"; you can also give the commit id. `GIT_SEQUENCE_EDITOR=true` accepts the list as it is. To have this always on for `rebase -i`: `git config --global rebase.autoSquash true`.

## Split one commit into two

Choose `edit` for the commit. When the rebase stops, undo the commit but keep the files, then commit in parts. For the **last** commit you don't even need a rebase:

```bash
echo "a" > a.txt; echo "b" > b.txt
git add . && git commit -qm "Add two things"
git reset -q HEAD~1
git add a.txt && git commit -qm "Add a"
git add b.txt && git commit -qm "Add b"
git log --oneline -3
```

```text
83eb… Add b
8221… Add a
9e92… Apply coupon code
```

## The new way: git history

Recent Git versions have an **experimental** command for the common one-commit cases. There is no to-do list. It may still change, so don't use it in scripts.

```bash
git history drop HEAD~1
git log --oneline -3
```

```text
b63c… Add b
9e92… Apply coupon code
20e6… Add coupon box
```

| Command | Does |
|---|---|
| `git history reword <commit>` | Change one message |
| `git history fixup <commit>` | Add the staged changes to that commit |
| `git history split <commit>` | Split it, choosing the parts |
| `git history drop <commit>` | Remove it |

It does nothing at all if there would be a conflict, and it can't work on histories with merge commits. Use `git rebase` then. By default it also moves **other local branches** that contain the commit.

## After changing pushed commits

If your feature branch is already on the server, a normal push is rejected, because the histories differ. Force it, but safely:

```bash
git init -q --bare ../server.git
git remote add origin ../server.git
git push -q -u origin feature/coupons
git commit -q --amend -m "Add b, better message"
git push 2>&1 | grep rejected || true
git push --force-with-lease 2>&1 | tail -1
```

```text
 ! [rejected]        feature/coupons -> feature/coupons (non-fast-forward)
hint: Updates were rejected because the tip of your current branch is behind
 + b63c…...b26b… feature/coupons -> feature/coupons (forced update)
```

**`--force-with-lease`** refuses if the server has commits that your `origin/…` branch does not know. Plain `--force` would silently delete a teammate's work. One catch: if you (or your editor) ran `git fetch` in between, the lease is already updated, so add `--force-if-includes` too.

Tell people who use the branch. They should run `git fetch` and then `git rebase` or a reset, not a normal `git pull`.

## Common mistakes

- **Rewriting `main`.** Everybody's next pull is a mess. Use `git revert`.
- **Reading the to-do list upside down.** The oldest commit is at the top, and `squash` joins with the line **above**.
- **Running `git pull` after a rebase** because the push was rejected. That merges the old commits back in, and you have everything twice.
- **Squashing everything into one commit** when the steps were useful. One idea per commit is the goal.
- **Thinking that a rewrite hides a leaked password.** The old commits still exist in clones and on the server. Read the next topic.

---

← [Git prune and gc](07-git-prune-and-gc.md) | [Section overview](README.md) · [Quick view](notes.md) | [Leaked secrets and filter-repo](09-leaked-secrets-and-filter-repo.md) →

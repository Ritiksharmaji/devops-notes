# Git squash

> Part of **Branching and merging** (GeeksforGeeks Git tutorial). Notes are in my own words.

**Squash** means turning several commits into **one**. There is no `git squash` command. There are three ways to do it.

Why? While you work, commits like "WIP", "fix typo" and "fix again" are normal. For the reader of `main` they are noise. One commit "Add login form" is easier to read, review and revert.

```text
Before:  A --- wip --- fix --- fix again    <- feature
After:   A --- "Add login form"
```

| Way | Best for |
|---|---|
| `git merge --squash` | Putting a whole branch on `main` as one commit |
| `git rebase -i` | Cleaning up your own branch: join some, keep others |
| `git reset --soft` | Quickly joining the last N commits |

## Way 1: git merge --squash

```bash
git init -q shop && cd shop
echo "home" > index.html && git add . && git commit -qm "Add home page"
git switch -q -c feature/login
echo "form" > login.html && git add . && git commit -qm "WIP login"
echo "button" >> login.html && git commit -qam "fix"
echo "error text" >> login.html && git commit -qam "fix again"
git switch -q main
git merge --squash feature/login
git status -s
```

```text
Updating 17e2a7a..2fb075c
Fast-forward
Squash commit -- not updating HEAD
 login.html | 3 +++
 1 file changed, 3 insertions(+)
 create mode 100644 login.html
A  login.html
```

Git put the combined change in the staging area and **stopped before the commit**. You write the message:

```bash
git commit -qm "Add login form"
git log --oneline --graph --all
```

```text
* 2fb075c (feature/login) fix again
* da8e84e fix
* 170e009 WIP login
| * dea6a31 (HEAD -> main) Add login form
|/
* 17e2a7a Add home page
```

`main` has one new commit with **one parent**. It is not a merge commit, so Git doesn't know that the branch is merged:

```bash
git branch -d feature/login || true
```

```text
error: the branch 'feature/login' is not fully merged
```

Delete it with `-D`, after you checked that nothing is missing (`git diff main feature/login` prints nothing).

**Squash and merge** on GitHub does the same thing on the server. After it, **delete the branch and start a new one**. If you keep working on the old branch, its old commits show up again in the next pull request and can conflict.

## Way 2: interactive rebase

`git rebase -i` opens a **to-do list** with your commits, **oldest first**. You edit the list, save, and Git does it.

```bash
git switch -q -c feature/cart
echo "cart" > cart.html && git add . && git commit -qm "Add cart page"
echo "cart css" > cart.css && git add . && git commit -qm "Add cart style"
echo "total" >> cart.html && git commit -qam "fix cart total"
echo "vat" >> cart.html && git commit -qam "Show VAT"
git log --oneline main..
```

```text
4186c77 (HEAD -> feature/cart) Show VAT
8eb26dd fix cart total
1dea4fd Add cart style
89f3c2b Add cart page
```

```bash
# no-run  (opens your editor)
git rebase -i main
```

The editor shows this:

```text
pick 1111111 # Add cart page
pick 2222222 # Add cart style
pick 3333333 # fix cart total
pick 4444444 # Show VAT
```

We want the fix inside "Add cart page". Move its line up and change `pick` to `fixup`:

```text
pick  1111111 # Add cart page
fixup 3333333 # fix cart total
pick  2222222 # Add cart style
pick  4444444 # Show VAT
```

| Word | Short | Meaning |
|---|---|---|
| `pick` | `p` | Keep the commit |
| `reword` | `r` | Keep it, change the message |
| `edit` | `e` | Stop here so you can change it |
| `squash` | `s` | Join with the line **above**, edit both messages |
| `fixup` | `f` | Join with the line above, **drop this message** |
| `drop` | `d` | Delete the commit (removing the line does the same) |
| `exec` | `x` | Run a command, for example the tests |

The first line can't be `squash` or `fixup`, because there is nothing above it.

In these notes no editor can open, so a small script plays the editor. `GIT_SEQUENCE_EDITOR` is the program Git runs on the list. This one moves line 3 below line 1 as a `fixup`:

```bash
cat > ../edit-list.sh <<'EOF'
#!/bin/sh
awk '/^pick/ {l[++n]=$0} END {sub(/^pick/,"fixup",l[3]); print l[1]; print l[3]; print l[2]; print l[4]}' "$1" > "$1.new"
mv "$1.new" "$1"
cat "$1"
EOF
chmod +x ../edit-list.sh
GIT_SEQUENCE_EDITOR=../edit-list.sh git rebase -i main
git log --oneline main..
git show --stat --oneline HEAD~2
```

```text
pick 89f3c2b # Add cart page
fixup 8eb26dd # fix cart total
pick 1dea4fd # Add cart style
pick 4186c77 # Show VAT
Rebasing (2/4)
Rebasing (3/4)
Rebasing (4/4)
Successfully rebased and updated refs/heads/feature/cart.
538f160 (HEAD -> feature/cart) Show VAT
c419814 Add cart style
a0f2623 Add cart page
a0f2623 Add cart page
 cart.html | 2 ++
 1 file changed, 2 insertions(+)
```

Four commits became three, and the first one now contains the fix.

To join **everything** in one commit, change all lines except the first. With `sed`:

```bash
GIT_SEQUENCE_EDITOR="sed -i.bak '2,\$s/^pick/fixup/'" git rebase -i main
git log --oneline main..
```

```text
Rebasing (2/3)
Rebasing (3/3)
Successfully rebased and updated refs/heads/feature/cart.
40f3e69 (HEAD -> feature/cart) Add cart page
```

## The easy way: fixup commits

You notice a mistake in an older commit of your branch. Mark the correction for that commit, and let Git sort the list:

```bash
echo "footer" > footer.html && git add . && git commit -qm "Add footer"
echo "help" > help.html && git add . && git commit -qm "Add help page"
echo "footer 2026" > footer.html
git commit -qa --fixup HEAD~1
git log --oneline -3
GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash main
git log --oneline main..
```

```text
8f76121 (HEAD -> feature/cart) fixup! Add footer
3cd8a3a Add help page
3105d35 Add footer
Rebasing (3/4)
Rebasing (4/4)
Successfully rebased and updated refs/heads/feature/cart.
cb30c31 (HEAD -> feature/cart) Add help page
fe2553f Add footer
40f3e69 Add cart page
```

`--fixup <commit>` creates a commit named `fixup! …`. `--autosquash` moves it to the right place. Set `git config --global rebase.autoSquash true` to have it always.

## Way 3: git reset --soft

Join the last three commits:

```bash
git reset --soft HEAD~3
git commit -qm "Add cart, footer and help pages"
git log --oneline
```

```text
4cb9750 (HEAD -> feature/cart) Add cart, footer and help pages
dea6a31 (main) Add login form
17e2a7a Add home page
```

`--soft` moves the branch back but keeps all changes staged. No list, no conflicts.

## Undo a squash

The old commits are still in the reflog:

```bash
git reset --hard -q 'HEAD@{2}'
git log --oneline main..
```

```text
cb30c31 (HEAD -> feature/cart) Add help page
fe2553f Add footer
40f3e69 Add cart page
```

Check the number in `git reflog` first. And remember that `--hard` deletes uncommitted changes.

## Squash or not?

| Squash | Keep the commits |
|---|---|
| "WIP", "fix", "fix 2" | Each commit is a clean, working step |
| The branch is one small change | The branch is large; reviewers go commit by commit |
| You want one-click revert | You want `git bisect` and `git blame` to be exact |

All ways **rewrite history**, except `merge --squash`, which only adds a commit to `main`. So the golden rule from [Git rebase](07-git-rebase.md) applies: only on branches nobody else uses, then `git push --force-with-lease`.

## Common mistakes

- Forgetting `git commit` after `git merge --squash`.
- Continuing to work on a branch that was squash-merged.
- Reading the to-do list like `git log`. It is the other way round: oldest on top.

---

← [Git rebase](07-git-rebase.md) | [Section overview](README.md) · [Quick view](notes.md) | [Cherry-pick (my addition)](09-cherry-pick.md) →

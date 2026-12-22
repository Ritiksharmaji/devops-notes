# git push

> Part of **Remote repositories** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it does

`git push` uploads your commits to a remote and moves the branch there. It is the opposite of `fetch`. Only **commits** are sent: staged or unsaved edits stay with you.

```text
git push <remote> <branch>          git push origin main
git push                            uses the upstream of the current branch
```

## Practice setup

```bash
git init -q --bare server.git
git clone -q server.git asha 2>/dev/null
cd asha
echo "home" > index.html
git add .
git commit -q -m "Add home page"
git push -u origin main
```

```text
To /home/asha/work/server.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

`-u` connects the two branches, so later a plain `git push` is enough. See [Upstream branches](06-upstream-and-pushing-a-branch.md).

```bash
echo "home v2" > index.html
git commit -q -a -m "Improve home page"
git push --dry-run
git push
```

```text
To /home/asha/work/server.git
   6faa..fb6c…  main -> main
To /home/asha/work/server.git
   6faa..fb6c…  main -> main
```

The last line says: the server's `main` moved from the first hash to the second. `--dry-run` shows the same and sends nothing.

## Rejected push

Git accepts a push only if it is a **fast-forward**: your branch must contain everything the server has. Let Ravi be quicker:

```bash
git clone -q ../server.git ../ravi
cd ../ravi
git config user.name "Ravi"
echo "about" > about.html
git add .
git commit -q -m "Add about page"
git push -q

cd ../asha
echo "style" > style.css
git add .
git commit -q -m "Add styles"
git push || true
```

```text
To /home/asha/work/server.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to '/home/asha/work/server.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

```text
          C  Ravi's commit   <- main on the server
         /
 A <--- B
         \
          D  your commit     <- your main
```

If Git accepted D, Ravi's C would be lost. So bring C in first, then push:

```bash
git pull -q --rebase
git push
git log --oneline --graph
```

```text
To /home/asha/work/server.git
   4733..2a44…  main -> main
* 2a44… Add styles
* 4733… Add about page
* fb6c… Improve home page
* 6faa… Add home page
```

| Message | Meaning | Fix |
|---|---|---|
| `rejected (fetch first)` | The server has commits you never downloaded | `git pull --rebase` (or merge), then push |
| `rejected (non-fast-forward)` | You have them locally, but your branch does not include them | The same. If **you** rewrote the branch on purpose, see below |
| `rejected (stale info)` | `--force-with-lease` stopped you | Fetch, look, decide |
| `remote rejected (protected branch ...)` | A server rule | Open a pull request |

**Don't answer a rejected push with `--force`.** That deletes the other person's commits from the branch.

## Force push, the safe way

After `git commit --amend` or a rebase, your branch no longer fits the server's version, and a normal push is rejected. If the branch is **yours alone**, overwriting is right.

| Option | What it does |
|---|---|
| `--force` (`-f`) | Overwrites, whatever is there |
| **`--force-with-lease`** | Overwrites **only if** the server's branch is still where your `origin/<branch>` says |
| `--force-with-lease --force-if-includes` | Also checks that you have really worked with the newest fetched commits |

Asha fixes her own commit on a feature branch:

```bash
git switch -q -c feature/cart
echo "cart" > cart.js
git add .
git commit -q -m "Ad cart"
git push -q -u origin feature/cart
git commit -q --amend -m "Add cart"
git push 2>&1 | grep rejected || true
git push --force-with-lease
```

```text
 ! [rejected]        feature/cart -> feature/cart (non-fast-forward)
hint: Updates were rejected because the tip of your current branch is behind
To /home/asha/work/server.git
 + 4a56...1bef… feature/cart -> feature/cart (forced update)
```

`+` and `forced update` mean the old commit was replaced. Now the dangerous case. Ravi adds a commit to the same branch, and Asha does not know:

```bash
cd ../ravi
git fetch -q
git switch -q feature/cart
echo "total" >> cart.js
git commit -q -a -m "Add total"
git push -q

cd ../asha
git commit -q --amend -m "Add shopping cart"
git push --force-with-lease || true
```

```text
To /home/asha/work/server.git
 ! [rejected]        feature/cart -> feature/cart (stale info)
error: failed to push some refs to '/home/asha/work/server.git'
```

`stale info`: the server moved since her last fetch. Ravi's work is saved. With `--force` it would be gone from the branch.

**Trap:** the lease trusts your `origin/feature/cart`. If your editor runs `git fetch` in the background, that name is already updated, and the lease passes although you never looked. `--force-if-includes` closes this hole:

```bash
git fetch -q
git push --force-with-lease --force-if-includes || true
```

```text
To /home/asha/work/server.git
 ! [rejected]        feature/cart -> feature/cart (remote ref updated since checkout)
error: failed to push some refs to '/home/asha/work/server.git'
hint: Updates were rejected because the tip of the remote-tracking branch has
hint: been updated since the last checkout. If you want to integrate the
hint: remote changes, use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

Turn it on for good with `git config --global push.useForceIfIncludes true`. It then works together with `--force-with-lease`.

The right way out: accept his commit, and add her change as a normal new commit. She has no uncommitted edits, so `reset --hard` is safe here:

```bash
git reset -q --hard origin/feature/cart
echo "coupon" >> cart.js
git commit -q -a -m "Add coupon"
git push
```

```text
To /home/asha/work/server.git
   ef45..f70f…  feature/cart -> feature/cart
```

She gives up only her amended message. That commit is still in her reflog.

### Rules for force push

- Never on `main` or another shared branch. Protect it on the server.
- On your own feature branch: fine, with `--force-with-lease`.
- Tell a colleague who also uses the branch.

**Overwrote something?** The old commit still exists in the clone of the person who made it, and in the reflog of anyone who fetched it. Push it again from there: `git push origin <hash>:refs/heads/rescue`.

## Other forms

| Command | What it does |
|---|---|
| `git push origin HEAD` | Push the current branch under the same name |
| `git push origin local:other` | Push `local` to a branch with another name |
| `git push origin --delete old` | Delete a branch **on the server** |
| `git push origin v1.0` | Push one tag |
| `git push --follow-tags` | Commits plus the annotated tags that belong to them |
| `git push --all origin` | All branches. Rarely what you want |
| `git push --mirror` | Everything, and **deletes** what you don't have. Only for moving a repo |

Tags are not pushed by default.

```bash
git tag v1.0
git push origin v1.0
git push origin HEAD:refs/heads/backup/cart
git push origin --delete backup/cart
```

```text
To /home/asha/work/server.git
 * [new tag]         v1.0 -> v1.0
To /home/asha/work/server.git
 * [new branch]      HEAD -> backup/cart
To /home/asha/work/server.git
 - [deleted]         backup/cart
```

## Before you push

1. `git status`: is everything committed?
2. `git log --oneline @{u}..`: which commits will go out? (`@{u}` = the upstream branch)
3. Any secret, debug code or huge file? After the push it is public to all who can read the repo.

GitHub blocks files larger than 100 MB. Use Git LFS, or don't keep them in Git.

## Common errors

| Message | Fix |
|---|---|
| `src refspec main does not match any` | No commit yet, or your branch has another name: `git branch` |
| `No configured push destination` | `git remote add origin <url>` |
| `The current branch X has no upstream branch` | `git push -u origin X` |
| `Authentication failed` | Token or SSH key, not a password. See [Advanced usage and fixes](../09-advanced-usage-and-fixes/README.md) |

---

← [git fetch and git pull](04-git-fetch-and-pull.md) | [Section overview](README.md) · [Quick view](notes.md) | [Upstream branches and pushing a branch](06-upstream-and-pushing-a-branch.md) →

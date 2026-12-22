# Upstream branches and pushing a branch

> Part of **Remote repositories** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What an upstream branch is

The **upstream** (or tracking branch) is the server branch that your local branch is connected to. For `main` it is usually `origin/main`.

With an upstream set:

- `git push` and `git pull` need no arguments.
- `git status` can say "ahead 2, behind 1".
- `@{u}` works as a short name: `git log @{u}..` lists what is not pushed.

A new local branch has **no** upstream, because the server has never heard of it.

**Same word, two meanings:** a *remote* called `upstream` is, by habit, the original project of a fork. This page is about the upstream *branch*.

## Push a new branch

```bash
git init -q --bare server.git
git clone -q server.git shop 2>/dev/null
cd shop
echo "home" > index.html
git add .
git commit -q -m "Add home page"
git push -q -u origin main

git switch -c feature/cart
echo "cart" > cart.js
git add .
git commit -q -m "Add cart"
git push || true
```

```text
Switched to a new branch 'feature/cart'
fatal: The current branch feature/cart has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin feature/cart

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.
```

Git tells you the command. `-u` is short for `--set-upstream`:

```bash
git push -u origin feature/cart
```

```text
To /home/asha/work/server.git
 * [new branch]      feature/cart -> feature/cart
branch 'feature/cart' set up to track 'origin/feature/cart'.
```

Two things happened: the branch was created on the server, and yours is connected to it. From now on `git push` is enough.

On GitHub the output also has a link to open a pull request.

## Never type -u again

```bash
git config push.autoSetupRemote true      # add --global for all repos (Git 2.37+)
git switch -q -c feature/pay
echo "pay" > pay.js
git add .
git commit -q -m "Add payment"
git push
```

```text
To /home/asha/work/server.git
 * [new branch]      feature/pay -> feature/pay
branch 'feature/pay' set up to track 'origin/feature/pay'.
```

Now the first plain `git push` creates the server branch and sets the upstream. This is one of the best settings to turn on.

## See the connections

```bash
git branch -vv
```

```text
  feature/cart 3382… [origin/feature/cart] Add cart
* feature/pay  b339… [origin/feature/pay] Add payment
  main         95d9… [origin/main] Add home page
```

The name in square brackets is the upstream. For scripts:

```bash
git rev-parse --abbrev-ref '@{u}'
git for-each-ref --format='%(refname:short) -> %(upstream:short)' refs/heads
```

```text
origin/feature/pay
feature/cart -> origin/feature/cart
feature/pay -> origin/feature/pay
main -> origin/main
```

## Set, change or remove it without pushing

| Goal | Command |
|---|---|
| Set or change, current branch | `git branch -u origin/feature/pay` |
| Another branch | `git branch -u origin/main main` |
| Remove | `git branch --unset-upstream` |
| Start a branch with an upstream | `git switch -c fix --track origin/main` |
| Start without one | `git switch -c fix --no-track origin/main` |

```bash
git branch --unset-upstream
git branch -vv | grep pay
git branch -u origin/feature/pay
```

```text
* feature/pay  b339… Add payment
branch 'feature/pay' set up to track 'origin/feature/pay'.
```

The branch must already exist on the server, and you must have fetched it. Otherwise:

```bash
git branch -u origin/nothing || true
```

```text
fatal: the requested upstream branch 'origin/nothing' does not exist
hint:
hint: If you are planning on basing your work on an upstream
hint: branch that already exists at the remote, you may need to
hint: run "git fetch" to retrieve it.
hint:
hint: If you are planning to push out a new local branch that
hint: will track its remote counterpart, you may want to use
hint: "git push -u" to set the upstream config as you push.
hint: Disable this message with "git config set advice.setUpstreamFailure false"
```

## A trap: the branch that tracks main

If you create a branch **from a remote-tracking branch**, Git sets that one as the upstream:

```bash
git switch -c fix/typo origin/main
echo "home!" > index.html
git commit -q -a -m "Fix typo"
git push || true
```

```text
Switched to a new branch 'fix/typo'
branch 'fix/typo' set up to track 'origin/main'.
fatal: The upstream branch of your current branch does not match
the name of your current branch.  To push to the upstream branch
on the remote, use

    git push origin HEAD:main

To push to the branch of the same name on the remote, use

    git push origin HEAD

To choose either option permanently, see push.default in 'git help config'.

To avoid automatically configuring an upstream branch when its name
won't match the local branch, see option 'simple' of branch.autoSetupMerge
in 'git help config'.
```

The upstream is `origin/main`, but the local name is `fix/typo`. Git's default, `push.default = simple`, pushes only when both names are the same, so it stops you from pushing straight to `main`. The fix:

```bash
git push -u origin HEAD
```

```text
To /home/asha/work/server.git
 * [new branch]      HEAD -> fix/typo
branch 'fix/typo' set up to track 'origin/fix/typo'.
```

`HEAD` means "the current branch, same name". Good, because you don't have to type long names.

| `push.default` | Plain `git push` sends |
|---|---|
| `simple` (default) | The current branch to its upstream, only if the names match |
| `current` | The current branch to the same name, upstream or not |
| `upstream` | The current branch to its upstream, whatever its name |
| `matching` | All branches that exist on both sides. The old default, before Git 2.0 |
| `nothing` | Nothing without an explicit branch |

## Get a branch from the server

A colleague pushed `feature/search`. Fetch, then switch:

```bash
git push -q origin main:feature/search       # pretend a colleague did this
git fetch -q
git switch feature/search
```

```text
Switched to a new branch 'feature/search'
branch 'feature/search' set up to track 'origin/feature/search'.
```

Git found `origin/feature/search`, made a local branch and connected it. If two remotes have the same branch name, say which: `git switch -c feature/search --track origin/feature/search`.

## When the server branch is deleted

After a pull request is merged, the branch is often deleted on the server.

```bash
git push -q origin --delete feature/search
git switch -q main
git branch -vv | grep search
git branch -d feature/search
```

```text
  feature/search 95d9… [origin/feature/search: gone] Add home page
Deleted branch feature/search (was 95d9…).
```

**`gone`** marks local branches whose upstream no longer exists. You usually see it after `git fetch --prune`. Such a branch can be deleted when its work is merged; more in [Branching and merging](../05-branching-and-merging/README.md).

## The daily flow

```bash
# no-run  (template)
git switch main
git pull --ff-only
git switch -c feature/x
# ... edit, git add, git commit ...
git push -u origin HEAD
# ... open a pull request ...
```

## Common mistakes

- `git push origin main` while you stand on a feature branch: it pushes your local `main`, not the feature.
- Spelling the server branch differently from the local one. It works with `local:other`, but confuses everybody.
- Pushing before committing: "Everything up-to-date".

---

← [git push](05-git-push.md) | [Section overview](README.md) · [Quick view](notes.md)

# Git features

> Part of **Introduction to Git** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Overview

| Feature | What it gives you |
|---|---|
| **Free and open source** | GPL version 2, no licence cost, no owner who can close it |
| **Distributed** | Full history on each machine; work offline |
| **Fast** | Most commands only read your disk |
| **Cheap branches** | A branch is a small pointer; create one per task |
| **Strong merging** | Joins parallel work, asks you only for real conflicts |
| **Staging area** | You choose what goes in each commit |
| **Integrity** | Every object is named by its hash |
| **History tools** | `log`, `blame`, `bisect`, `reflog` |
| **Cross-platform** | macOS, Linux, Windows |
| **Automation** | Hooks, and support in every CI/CD tool |

The rest of this page shows the ones that need an example.

## Cheap branches

```bash
git init -q demo && cd demo
echo "home" > index.html && git add . && git commit -qm "Home page"
git branch feature-login
git branch feature-cart
cat .git/refs/heads/feature-cart
wc -c < .git/refs/heads/feature-cart      # bytes: 40 characters + line end
```

```text
932e4346cba3cfd38c50032ccba9dd5705194add
      41
```

A new branch is one line with a commit hash, so it takes a moment, even in a huge project. (Some repositories use the newer *reftable* format, and Git may also pack refs into one file, so don't write scripts that read these files. Use `git rev-parse <branch>`.)

Teams use names by purpose:

| Kind | Example | Life |
|---|---|---|
| Main | `main` | Forever, always works |
| Feature | `feature/cart` | Days, then merged and deleted |
| Bug fix | `fix/login-error` | Hours or days |
| Release | `release/2.4` | Until the release is out |
| Hotfix | `hotfix/payment` | Very short |

These are only habits. Git treats all branches the same.

## Merging

Two people work on different files, and Git joins the work alone:

```bash
git switch -q feature-login
echo "login" > login.html && git add . && git commit -qm "Login page"
git switch -q feature-cart
echo "cart" > cart.html && git add . && git commit -qm "Cart page"
git switch -q main
git merge -q feature-login                    # fast-forward
git merge -q --no-edit feature-cart           # real merge
git log --graph --format='%s'
```

```text
*   Merge branch 'feature-cart'
|\
| * Cart page
* | Login page
|/
* Home page
```

- **Fast-forward**: `main` had no new commits, so its pointer only moved forward.
- **Three-way merge**: both sides had new commits, so Git made a **merge commit** with two parents.

Details in [Branching and merging](../05-branching-and-merging/README.md).

## Integrity, but not secrecy

`git fsck` checks that the objects are complete and correct:

```bash
git fsck --full && echo "repository is healthy"
```

```text
repository is healthy
```

Be careful with the word "secure". Hashes show **accidental damage and changed history**. They do **not**:

- hide your code: objects are compressed, not encrypted;
- prove who wrote a commit: anybody can type any name into `user.name`. For proof, use [signed commits](../02-installation-and-setup/README.md).

## A safety net

After a commit, it is hard to really lose work. The **reflog** remembers where `HEAD` was:

```bash
git reset -q --hard HEAD~1     # moves main back: the cart merge seems gone
ls
git reset -q --hard 'HEAD@{1}' # the reflog knows the old place
ls
```

```text
index.html
login.html
cart.html
index.html
login.html
```

Warning: `reset --hard` also deletes **uncommitted** changes, and the reflog can't return those. Commit or stash first. See [History and debugging](../07-history-and-debugging/README.md).

## Where Git is weak

- **Big binary files** (video, design files): each version is stored, and every clone downloads them. Use Git LFS or other storage.
- **Many concepts at first**: staging, remote-tracking branches, rebase.
- **No access rights per folder.** Who can read the repo can read all of it. Rules live in the hosting tool.
- **Empty folders** are not tracked.

## Common mistakes

- Working on `main` for everything, because "branches are complicated". They cost nothing here.
- Trusting the author name on a commit as proof.
- Using Git as storage for backups, build output or databases.

---

← [Introduction to Git](02-introduction-to-git.md) | [Section overview](README.md) · [Quick view](notes.md) | [What is a Git repository?](04-git-repositories.md) →

---

← [Introduction to Git](02-introduction-to-git.md) | [Section overview](README.md) · [Quick view](notes.md) | [What is a Git repository?](04-git-repositories.md) →

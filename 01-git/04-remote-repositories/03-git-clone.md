# git clone

> Part of **Remote repositories** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it does

`git clone` copies a whole repository to your computer: all files, commits, branches and tags. In one step it

1. creates a folder and runs `git init` in it,
2. adds the remote `origin`,
3. fetches everything,
4. creates a local branch for the server's default branch and checks it out.

You do it **once** per project. Later you use `git pull`.

```bash
# no-run  (needs network and your own address)
git clone git@github.com:yourname/shop.git
git clone https://github.com/yourname/shop.git
```

## Practice server

A server with six commits on `main` and one more branch:

```bash
git init -q --bare server.git
git init -q seed
cd seed
for i in 1 2 3 4 5 6; do
  echo "version $i" > app.txt
  git add app.txt
  git commit -q -m "Version $i"
done
git tag v1.0
git switch -q -c feature/cart
echo "cart" > cart.txt
git add cart.txt
git commit -q -m "Add cart"
git push -q ../server.git main feature/cart v1.0
cd ..
```

## A normal clone

```bash
git clone server.git shop
cd shop
git branch -a
git log --oneline | wc -l | tr -d ' '
cd ..
```

```text
Cloning into 'shop'...
done.
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/feature/cart
  remotes/origin/main
6
```

There is only **one local** branch. The others exist as `origin/...`. To work on one:

```bash
cd shop
git switch feature/cart
cd ..
```

```text
Switched to a new branch 'feature/cart'
branch 'feature/cart' set up to track 'origin/feature/cart'.
```

Git made a local `feature/cart` from `origin/feature/cart`. You don't need a new clone per branch.

## Folder name and branch

```bash
git clone -q server.git my-shop                        # another folder name
git clone -q -b feature/cart server.git shop-cart      # start on this branch
git -C shop-cart branch -a
```

```text
* feature/cart
  remotes/origin/HEAD -> origin/main
  remotes/origin/feature/cart
  remotes/origin/main
```

`-b` only chooses which branch is **checked out**. All branches are still downloaded. It also accepts a tag; then you are on a detached HEAD.

`git clone <url> .` clones into the current folder, which must be empty.

## Smaller clones

| Option | What you get | Good for |
|---|---|---|
| `--single-branch` | Full history of one branch | One long-lived branch of a big repo |
| `--depth 1` | Only the newest commit of one branch (**shallow**) | CI jobs, a quick build |
| `--filter=blob:none` | All commits, but old file contents only when needed (**partial**) | Daily work in a big repo |
| `--sparse` | All history, but only top-level files on disk at first | Monorepos |
| `--revision=<ref>` | Only the history of one ref or commit, detached (Git 2.49+) | CI on an exact commit |

```bash
git clone -q --single-branch server.git one
git -C one branch -r

git clone -q --depth 1 "file://$PWD/server.git" shallow
git -C shallow log --oneline
git -C shallow branch -r
```

```text
  origin/HEAD -> origin/main
  origin/main
9227… Version 6
  origin/HEAD -> origin/main
  origin/main
```

For a server on the same disk, `--depth` needs a `file://` address. With a plain path Git copies everything and ignores the option. Real servers don't have this problem.

`--depth` turns on `--single-branch` too. Add `--no-single-branch` to get the tips of all branches.

A shallow clone is limited: `git log`, `git blame` and `git describe` see only a part, and merging may fail because the common ancestor is missing. Get the rest later:

```bash
cd shallow
git fetch -q --unshallow
git log --oneline | wc -l | tr -d ' '
git remote set-branches origin '*'
git fetch -q
git branch -r
cd ..
```

```text
6
  origin/HEAD -> origin/main
  origin/feature/cart
  origin/main
```

In GitHub Actions, `actions/checkout` makes a shallow clone with depth 1. If a job needs tags or history, set `fetch-depth: 0`.

More for big projects: [Advanced usage](../09-advanced-usage-and-fixes/README.md).

## Bare and mirror

| | `git clone` | `--bare` | `--mirror` |
|---|---|---|---|
| Working files | Yes | No | No |
| Copies | Branches as `origin/*`, tags | Branches and tags as its own | **Every** ref, such as notes and pull-request refs |
| Updates with a fetch | Yes | No fetch setting by default | Yes, and it overwrites its own refs |
| Use | Work | Start a new server repo | Backup, or moving to another host |

```bash
git clone -q --bare server.git copy.git
git -C copy.git branch
git clone -q --mirror server.git backup.git
git -C backup.git remote update
git -C backup.git config remote.origin.fetch
```

```text
  feature/cart
* main
+refs/*:refs/*
```

Move a project to a new host, with all branches and tags:

```bash
# no-run  (OVERWRITES and deletes refs in the target; use it only on a new, empty repo)
git clone --mirror git@old-host.example:team/shop.git
cd shop.git
git push --mirror git@new-host.example:team/shop.git
```

It moves Git data only. Issues, pull requests and CI settings belong to the website, not to Git.

## Address types

| Type | Example |
|---|---|
| SSH, short form | `git@github.com:yourname/shop.git` |
| SSH, full form | `ssh://git@host.example:2222/team/shop.git` |
| HTTPS | `https://github.com/yourname/shop.git` |
| Local path | `../server.git`, `/srv/git/shop.git` |
| `git://` | Old, no encryption and no login. GitHub has switched it off |

Submodules are not filled by default. Use `git clone --recurse-submodules <url>`.

## Clone, fork or download?

| | What you get |
|---|---|
| **Clone** | A full local repo, connected to the server |
| **Fork** | A copy **on the server**, under your account. Then you clone it |
| **Download ZIP** | Only the files, with no history |

## Common mistakes

- Cloning inside another repository. Check with `git status` first.
- A password or token in the URL. It ends up in `.git/config`.
- Cloning again to "get updates". Use `git pull`.
- Running code from an unknown repo right after the clone. Cloning is fairly safe; `npm install` or a build script runs their code.

---

← [What origin and origin/main mean](02-origin-and-origin-main.md) | [Section overview](README.md) · [Quick view](notes.md) | [git fetch and git pull](04-git-fetch-and-pull.md) →

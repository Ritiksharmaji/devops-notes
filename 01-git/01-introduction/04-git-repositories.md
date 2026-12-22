# What is a Git repository?

> Part of **Introduction to Git** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

A **repository** is a folder whose history is tracked by Git. It has two parts: your files (the working tree), and a hidden **`.git`** folder that holds everything Git knows.

Delete `.git`, and you have a normal folder with no history. Copy `.git`, and you have the full project.

You get one in two ways:

| Command | When |
|---|---|
| `git init` | You start a new project, or add Git to an existing folder |
| `git clone <url>` | The project already exists somewhere |

## What is inside .git

```bash
git init -q app && cd app
echo "hi" > a.txt && git add a.txt && git commit -qm "First"
ls -F .git
```

```text
COMMIT_EDITMSG
config
description
HEAD
hooks/
index
info/
logs/
objects/
refs/
```

| Entry | Holds |
|---|---|
| `HEAD` | Where you are now, usually a branch name |
| `config` | Settings of this repo only: remotes, upstreams |
| `objects/` | All blobs, trees, commits and tags |
| `refs/` | Pointers: `refs/heads` (branches), `refs/tags`, `refs/remotes` |
| `index` | The staging area |
| `logs/` | The reflog |
| `hooks/` | Scripts that Git runs at certain moments |
| `info/exclude` | Ignore rules only for you, in this repo |
| `COMMIT_EDITMSG` | The last commit message |
| `description` | Used only by the old GitWeb page |

```bash
cat .git/HEAD
git rev-parse --show-toplevel      # root of the working tree
git rev-parse --git-dir
git count-objects                  # 1 blob + 1 tree + 1 commit
```

```text
ref: refs/heads/main
/home/asha/work/app
.git
3 objects, 12 kilobytes
```

`git rev-parse` is the safe way to find these paths. In a linked worktree or a submodule, `.git` is a small **file** that points to the real folder.

## Bare and non-bare

| | Non-bare | Bare |
|---|---|---|
| Working files | Yes | **No**, only the content of `.git` |
| Made with | `git init` | `git init --bare` |
| Folder name (habit) | `app/` | `app.git/` |
| Use | Your computer | A server that people push to |

```bash
cd ..
git clone -q --bare app app.git
ls -F app.git
git -C app.git rev-parse --is-bare-repository
```

```text
config
description
HEAD
hooks/
info/
objects/
packed-refs
refs/
true
```

Why are servers bare? A push changes a branch. If somebody has that branch checked out, their files would suddenly not match it. So Git refuses:

```bash
git clone -q app copy && cd copy
echo "more" >> a.txt && git commit -qam "Second"
git push origin main 2>&1 | grep -E "refusing|rejected" || true
```

```text
remote: error: refusing to update checked out branch: refs/heads/main
 ! [remote rejected] main -> main (branch is currently checked out)
```

The same push to the bare repo works:

```bash
git remote set-url origin ../app.git
git push origin main 2>&1 | tail -1
cd ..
```

```text
   28c25b2..7e3d8b8  main -> main
```

## Local and remote

A **remote** is a short name for another copy of the repo, usually `origin`.

```text
 working tree <-> local repo  --- git push --->   remote repo
                      ^       <-- git fetch ---
```

| Command | What it does |
|---|---|
| `git fetch` | Downloads new commits. Your files stay the same |
| `git pull` | `fetch`, then integrates (merge or rebase) in your branch |
| `git push` | Uploads your commits |

More in [Remote repositories](../04-remote-repositories/README.md).

## One big repo or many?

| Monorepo | Many repos |
|---|---|
| One change can touch API and web together | Each team has its own access and release |
| One place to search | Smaller, faster clones |
| CI must build only what changed | Shared code needs versions and packages |

## Common mistakes

- **A repo inside a repo.** Running `git init` in a sub-folder, or in your home folder. Check with `git rev-parse --show-toplevel` before you start. The outer repo doesn't track the inner files. It stores only a link to a commit.
- **Deleting `.git` to "fix" a problem.** All local history, branches and stashes go with it. If the commits are not pushed, they are lost. Look at [Common problems](../09-advanced-usage-and-fixes/README.md) first.
- **Publishing `.git` on a web server.** If `https://site/.git/` can be read, anybody can rebuild your source code. Deploy only the build output.
- Pushing to a non-bare repo.

---

← [Git features](03-git-features.md) | [Section overview](README.md) · [Quick view](notes.md) | [.gitignore](05-gitignore.md) →

---

← [Git features](03-git-features.md) | [Section overview](README.md) · [Quick view](notes.md) | [.gitignore](05-gitignore.md) →

# Setting up a repository

> Part of **Repositories and basic commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What a repository is

A **repository** (repo) is a project folder plus its full history. The history lives in a hidden folder named **`.git`** inside the project.

```text
shop/                 <- working tree: the files you edit
├── index.html
└── .git/             <- the repository: every commit, branch and setting
```

Delete `.git` and you still have the current files, but **all local history is gone**.

| Kind | Where | Has files to edit? |
|---|---|---|
| **Local repository** | Your computer | Yes |
| **Remote repository** | GitHub, GitLab, a company server | Usually **bare**: only history, no working files |

Git is distributed, so your local repo is a complete one. You can commit, branch and read history with no internet.

## Two ways to get one

| You have | Command |
|---|---|
| A folder on your computer that is not in Git yet | `git init` |
| A project that already exists on a server | `git clone <url>` (see [Remote repositories](../04-remote-repositories/README.md)) |

After `git clone` you don't need `git init`: the clone is already a repository, connected to its server.

## Before the first commit

Git writes your name and email into every commit. Check that they are set once per computer:

```bash
git config user.name
git config user.email
```

```text
Asha Verma
asha@example.com
```

Empty? See [Installation and setup](../02-installation-and-setup/README.md).

## git init

```bash
mkdir shop
cd shop
git init
```

```text
Initialized empty Git repository in /home/asha/work/shop/.git/
```

That is all: a `.git` folder now exists. No file is tracked yet, and nothing is sent anywhere.

```bash
ls -A
ls .git
```

```text
.git
config
description
HEAD
hooks
info
objects
refs
```

| Inside `.git` | What it holds |
|---|---|
| `HEAD` | Which branch you are on |
| `config` | Settings of this repo only, such as its remotes |
| `objects/` | The contents: files, folders and commits |
| `refs/` | Names (branches, tags) that point to commits |
| `hooks/` | Scripts Git can run on events |
| `info/exclude` | Ignore rules that stay on your computer |
| `index` | The staging area. Appears after the first `git add` |

Look, but don't edit these by hand. Use commands.

### The first commit

```bash
echo "# Shop" > README.md
echo "node_modules/" > .gitignore
git add README.md .gitignore
git commit -m "Initial commit"
```

```text
[main (root-commit) 12a3…] Initial commit
 2 files changed, 2 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md
```

Create `.gitignore` **before** the first `git add .`, so that `node_modules`, build output and `.env` never enter the history.

### Options of git init

| Command | Result |
|---|---|
| `git init` | Repo in the current folder |
| `git init api` | Creates the folder `api` and makes it a repo |
| `git init -b main` | Names the first branch `main` |
| `git init -q` | Prints only errors |
| `git init --bare server.git` | Bare repo, for sharing |
| `git init --shared` | Group members on one Unix machine may write to it |
| `git init --template=<dir>` | Copies your own files (for example hooks) into `.git` |

With no setting, Git 2.x still calls the first branch `master` (Git 3.0 will change this to `main`). Set `main` once for all new repos:

```bash
git config --global init.defaultBranch main
```

### Running git init twice

It is safe. Git says so and does not touch your commits.

```bash
git init
git log --oneline
```

```text
Reinitialized existing Git repository in /home/asha/work/shop/.git/
12a3… Initial commit
```

### Undo git init

Did you run it in the wrong folder, such as your home folder? Remove the `.git` folder there.

```bash
# no-run  (DESTROYS the history of this repo; check the path with "git rev-parse --show-toplevel" first)
rm -rf .git
```

## Which repo am I in?

```bash
mkdir -p src/pages
cd src/pages
git rev-parse --show-toplevel
cd ../..
```

```text
/home/asha/work/shop
```

Git looks for `.git` in the current folder, then in each parent. So commands work from any sub-folder. If it finds none:

```bash
cd ..
git status || true
cd shop
```

```text
fatal: not a git repository (or any of the parent directories): .git
```

## Bare repositories

A **bare** repo has no working files, only what is normally inside `.git`. It is the meeting point that people push to. By convention its name ends in `.git`.

```bash
git init --bare ../server.git
ls ../server.git
```

```text
Initialized empty Git repository in /home/asha/work/server.git/
config
description
HEAD
hooks
info
objects
refs
```

Why not push to a normal repo? Someone may be editing files there. A push would move the branch under them, so Git refuses to update the checked-out branch by default.

In these notes a local bare repo plays the part of GitHub, so you can practise everything offline.

## Connect a remote

```bash
git remote add origin ../server.git
git push -u origin main
```

```text
To ../server.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

With GitHub it is the same, only the address changes. First create an **empty** repo on the site: no README, no licence. Otherwise the two histories have different first commits and the push is rejected.

```bash
# no-run  (needs a GitHub account)
git remote add origin git@github.com:yourname/shop.git
git push -u origin main
```

## git init or git clone?

| | `git init` | `git clone <url>` |
|---|---|---|
| Starts from | A folder, empty or not | An existing repository |
| History | None yet | All of it |
| Remote | You add it | `origin` is set up for you |

## Common mistakes

- **A repo inside a repo.** Running `git init` in a sub-folder of a project hides that folder's files from the outer repo. Remove the inner `.git`, or use [submodules](../08-advanced-commands/README.md) if you mean it.
- **`git init` after `git clone`.** Not needed.
- **`git add .` with no `.gitignore`.** Thousands of `node_modules` files, or a secret, get committed.
- **Copying a project without the hidden `.git` folder.** The copy has no history.

---

[Section overview](README.md) · [Quick view](notes.md) | [States of a file](02-states-of-a-file.md) →

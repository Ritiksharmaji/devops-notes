# git remote

> Part of **Remote repositories** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What a remote is

A **remote** is a short name for the address of another copy of your repository, usually on GitHub, GitLab or a company server.

```text
 your computer                          server
 +----------------+    git push  --->  +--------------+
 |  shop/ (repo)  |                    |  shop.git    |
 +----------------+  <---  git fetch   +--------------+
        origin = git@github.com:yourname/shop.git
```

`git remote` only manages these names. It does not move commits; `fetch`, `pull` and `push` do that. The names are stored in your own `.git/config` and are not shared with others.

## Practice setup

A bare repo on your disk works exactly like a server. Every topic in this section uses this trick, so no account is needed.

```bash
git init -q --bare server.git
git init -q shop
cd shop
echo "home" > index.html
git add .
git commit -q -m "Add home page"
```

## Add and list

```bash
git remote add origin ../server.git
git remote
git remote -v
```

```text
origin
origin    ../server.git (fetch)
origin    ../server.git (push)
```

`-v` shows the address, once for fetching and once for pushing. They are normally the same.

```bash
git push -q -u origin main
git remote show origin
```

```text
* remote origin
  Fetch URL: ../server.git
  Push  URL: ../server.git
  HEAD branch: main
  Remote branch:
    main tracked
  Local branch configured for 'git pull':
    main merges with remote main
  Local ref configured for 'git push':
    main pushes to main (up to date)
```

`show` contacts the server and lists its branches, and which local branch is connected to which.

## Which address: SSH or HTTPS?

| | SSH | HTTPS |
|---|---|---|
| Looks like | `git@github.com:yourname/shop.git` | `https://github.com/yourname/shop.git` |
| You prove who you are with | An SSH key | A token, usually kept by a **credential manager** |
| Good when | You work daily on your own computer | SSH is blocked by a firewall, or for a public read-only clone |

GitHub does not accept your account password for Git. Setup is in [Installation and setup](../02-installation-and-setup/README.md).

**Never** put a token in the address (`https://TOKEN@github.com/...`). It is saved as plain text in `.git/config` and in your shell history.

## Change, rename, remove

```bash
git init -q --bare ../new-server.git
git remote set-url origin ../new-server.git   # the project moved, or HTTPS -> SSH
git remote get-url origin
git remote rename origin company
git branch -r
git remote remove company
git remote -v
git branch -r
```

```text
../new-server.git
  company/main
```

- `rename` also renames the remote-tracking branches, from `origin/main` to `company/main`.
- `remove` deletes only the name and its tracking branches **on your side**. The server is not touched.

## More than one remote

Common with a **fork** (your own copy of someone's project):

| Remote | Points to | You do |
|---|---|---|
| `origin` | Your fork | Push your branches |
| `upstream` | The original project | Fetch new work |

```bash
git remote add origin ../server.git
git remote add upstream ../new-server.git
git push -q upstream main
git fetch --all
git branch -r
```

```text
Fetching origin
From ../server
 * [new branch]      main       -> origin/main
Fetching upstream
  origin/HEAD -> origin/main
  origin/main
  upstream/HEAD -> upstream/main
  upstream/main
```

More on forks in [Collaboration](../11-collaboration-and-practice/README.md).

## Clean old branch names: prune

When a colleague deletes a branch on the server, your `origin/that-branch` stays until you prune.

```bash
git push -q origin main:old-idea
git -C ../server.git branch -D old-idea
git branch -r
git fetch --prune
echo "-- after prune"
git branch -r
```

```text
Deleted branch old-idea (was 9a37…).
  origin/HEAD -> origin/main
  origin/main
  origin/old-idea
  upstream/HEAD -> upstream/main
  upstream/main
From ../server
 - [deleted]         (none)     -> origin/old-idea
-- after prune
  origin/HEAD -> origin/main
  origin/main
  upstream/HEAD -> upstream/main
  upstream/main
```

Your **local** branches are never removed by this. To do it on every fetch: `git config --global fetch.prune true`.

## Command table

| Command | Job |
|---|---|
| `git remote -v` | List with addresses |
| `git remote add <name> <url>` | New remote |
| `git remote show <name>` | Details from the server |
| `git remote get-url <name>` | Print the address |
| `git remote set-url <name> <url>` | Change the address |
| `git remote rename <old> <new>` | Rename |
| `git remote remove <name>` | Forget it |
| `git remote prune <name>` | Remove dead tracking branches (`git fetch --prune` also fetches) |

## Common errors

| Message | Reason | Fix |
|---|---|---|
| `remote origin already exists` | You cloned, or added it before | `git remote set-url origin <url>` |
| `'origin' does not appear to be a git repository` | No remote with that name | `git remote -v`, then `add` |
| `Repository not found` (GitHub) | Wrong address, **or** no access to a private repo | Check the spelling and which account you use |
| `Permission denied (publickey)` | The server does not know your SSH key | `ssh -T git@github.com` to test |

---

[Section overview](README.md) · [Quick view](notes.md) | [What origin and origin/main mean](02-origin-and-origin-main.md) →

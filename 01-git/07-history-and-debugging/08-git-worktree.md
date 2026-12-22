# Git worktree (my addition)

> Part of **History and debugging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The problem

You are deep in a feature, files are half finished, and someone needs a hotfix on `main` **now**. You could stash and switch, but then `node_modules`, the running dev server and your editor all change too.

**`git worktree`** gives you a second folder for the same repository, with another branch checked out. You just `cd` there.

```text
shop/            branch feature/cart   <- keep working here
shop-hotfix/     branch hotfix/price   <- fix here
      \               /
       one shared .git   (commits, branches, stash, config)
```

## Try it

```bash
git init -q shop && cd shop
echo "price = 100" > app.txt && git add . && git commit -qm "First version"
git switch -q -c feature/cart
echo "half finished" > cart.txt

git worktree add -b hotfix/price ../shop-hotfix main
git worktree list
```

```text
Preparing worktree (new branch 'hotfix/price')
HEAD is now at 1b8454a First version
/home/asha/work/shop        1b8454a [feature/cart]
/home/asha/work/shop-hotfix 1b8454a [hotfix/price]
```

Fix and commit there. Your unfinished file is not touched:

```bash
cd ../shop-hotfix
ls
echo "price = 90" > app.txt && git commit -qam "Fix price"
cd ../shop
git status -s
git log --oneline --all
```

```text
app.txt
?? cart.txt
c42d947 (hotfix/price) Fix price
1b8454a (HEAD -> feature/cart, main) First version
```

The new commit is visible in the first folder **at once**, without push or fetch. It is one repository.

## Clean up

```bash
git worktree remove ../shop-hotfix
git worktree list
git branch
```

```text
/home/asha/work/shop 1b8454a [feature/cart]
* feature/cart
  hotfix/price
  main
```

Removing the worktree deletes the folder, **not the branch**. If it has changes that aren't committed, Git refuses unless you add `--force` (then they are lost).

If you deleted the folder by hand, tell Git with `git worktree prune`.

## Commands

| Command | Meaning |
|---|---|
| `git worktree add ../x feature` | Folder for an existing branch |
| `git worktree add -b new ../x main` | New branch from `main` |
| `git worktree add --detach ../x v1.0` | Look at a tag, no branch |
| `git worktree list` | All of them |
| `git worktree move ../x ../y` | Move the folder |
| `git worktree lock ../x` | Don't prune it (for example on a USB disk) |
| `git worktree remove ../x` | Delete it |

## One branch, one worktree

The same branch can't be open twice, because the two folders would fight over it:

```bash
git worktree add ../shop-2 feature/cart || true
```

```text
Preparing worktree (checking out 'feature/cart')
fatal: 'feature/cart' is already used by worktree at '/home/asha/work/shop'
```

If you want the same state twice, use a new branch or `--detach`.

## What is shared?

| Shared | Own per worktree |
|---|---|
| Commits, branches, tags | Files on disk |
| Stash list | Index |
| Config, hooks, remotes | `HEAD` and its reflog |

In a linked worktree, `.git` is a small **file** that points to the main repository:

```bash
git worktree add -q --detach ../shop-old main
cat ../shop-old/.git
git worktree remove ../shop-old
```

```text
gitdir: /home/asha/work/shop/.git/worktrees/shop-old
```

## Worktree, stash or second clone?

| | Stash + switch | Worktree | Second clone |
|---|---|---|---|
| Speed | Fast | Fast | Slow for big projects |
| Both branches open together | No | **Yes** | Yes |
| Disk | Nothing extra | Only the files | Files **and** full history |
| Commits visible in both | – | Yes | Only after push and fetch |

Good uses: a hotfix, reviewing a pull request while your work stays open, comparing two versions side by side, a long test run in one folder, or several AI coding agents working at the same time, each in its own folder.

## Common mistakes

- Putting the worktree **inside** the project folder. It shows up as untracked. Put it next to the project, or in an ignored folder.
- Expecting `.env` and `node_modules` to be there. Files that aren't in Git are not copied. Run `npm ci` and copy `.env`.
- Two dev servers on the same port. Change one.
- Deleting the folder with `rm -rf` and wondering why the branch is "already used". Run `git worktree prune`.

---

← [The working tree and the index in depth](07-working-tree-and-index.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git bisect (my addition)](09-git-bisect.md) →

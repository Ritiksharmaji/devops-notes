# What is a branch?

> Part of **Branching and merging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The short answer

A **branch** is a **name that points to one commit**. That is all. When you commit on a branch, Git moves the name forward to the new commit.

```text
A --- B --- C          <- main
             \
              D --- E  <- feature
```

- `main` points to `C`. `feature` points to `E`.
- Each commit remembers its **parent**, so from `E` Git can walk back: E, D, C, B, A.
- "The commits on `feature`" means every commit you can reach by walking back from `E`. `A`, `B` and `C` belong to both branches.

No files are copied when you create a branch. That is why branches in Git are fast and cheap, and why you should use one for every piece of work.

## Why use branches

| Without branches | With branches |
|---|---|
| Half-finished work sits in the main code | `main` stays working all the time |
| An urgent fix must wait for your feature | Switch to `main`, fix, switch back |
| Two people overwrite each other | Everyone works on their own line |
| Nobody can review before it is live | A branch can be reviewed first (pull request) |

## See it for yourself

```bash
git init -q shop && cd shop
echo "<h1>Shop</h1>" > index.html
git add . && git commit -qm "Add home page"
git branch cart
git log --oneline
git branch
```

```text
e530a8c (HEAD -> main, cart) Add home page
  cart
* main
```

Two branches, one commit: both names point to the same place. (Your hashes will be different from mine in all these notes.) The `*` marks the branch you are on.

A branch really is a tiny file with a commit hash in it:

```bash
cat .git/refs/heads/main
cat .git/refs/heads/cart
cat .git/HEAD
```

```text
e530a8ce1833c72afe427bf50f40fee86feaf862
e530a8ce1833c72afe427bf50f40fee86feaf862
ref: refs/heads/main
```

Looking inside `.git` is fine for learning, but **don't edit these files**. Git may also pack many branches into one file (`.git/packed-refs`), or use a different storage format. Use `git branch` and `git rev-parse main` in real work.

## HEAD: where you are now

**HEAD** is a pointer to your current position. Normally it points to a **branch**, and the branch points to a commit:

```text
HEAD -> main -> C
```

When you commit, Git makes the new commit with the old one as parent, then moves the **branch that HEAD points to**. Other branches don't move:

```bash
git switch cart
echo "<h1>Cart</h1>" > cart.html
git add . && git commit -qm "Add cart page"
git log --oneline --graph --all
```

```text
Switched to branch 'cart'
* 7d5a509 (HEAD -> cart) Add cart page
* e530a8c (main) Add home page
```

`cart` moved one step. `main` stayed. `HEAD -> cart` shows you are on `cart`. (In a terminal Git prints these names by itself. In a pipe or file, add `--decorate`.)

Your folder follows HEAD: Git rewrites the files when you switch.

```bash
ls
git switch -q main
ls
```

```text
cart.html
index.html
index.html
```

`cart.html` is not lost. It is stored in the commit on `cart`.

## Detached HEAD

If you go to a **commit** instead of a branch, HEAD points straight at that commit. This is called **detached HEAD**. It is not an error. It is useful to look at or build an old version.

```text
HEAD -> A        main -> C        (HEAD is on no branch)
```

```bash
git switch --detach cart
git status
```

```text
HEAD is now at 7d5a509 Add cart page
HEAD detached at refs/heads/cart
nothing to commit, working tree clean
```

You can even commit here, but **no branch moves with you**. When you leave, nothing points to those commits, and after some weeks Git may delete them:

```bash
echo "test" > try.txt
git add . && git commit -qm "Experiment"
git switch main
```

```text
Warning: you are leaving 1 commit behind, not connected to
any of your branches:

  1f6fca5 Experiment

Switched to branch 'main'
```

Git warns you and prints the hash. To keep the work, give it a name:

```bash
git branch experiment "$(git rev-parse 'HEAD@{1}')"
git log --oneline --graph --all
```

```text
* 1f6fca5 (experiment) Experiment
* 7d5a509 (cart) Add cart page
* e530a8c (HEAD -> main) Add home page
```

`HEAD@{1}` means "where HEAD was one move ago" (see the reflog topic in [History and debugging](../07-history-and-debugging/README.md)). Normally you just copy the hash from the warning.

The better way is to make the branch **before** you leave: `git switch -c experiment`.

## Kinds of branches

| Kind | Example | What it is |
|---|---|---|
| **Local branch** | `cart` | Yours. Moves when you commit |
| **Remote-tracking branch** | `origin/cart` | Your last known position of the server's branch. Moves on `fetch`, `pull` and `push`, never by committing |
| **Upstream** of a branch | `cart` follows `origin/cart` | The remote branch that `git pull` and `git status` compare with |

Teams also name branches by purpose: `feature/…`, `fix/…`, `release/…`, `hotfix/…`. To Git they are all the same thing.

`main` is not special to Git either. It is only the default name. Older repositories use `master`.

## Common mistakes

- Thinking a branch is a copy of the folder. It is one pointer.
- Working in detached HEAD for hours without noticing. `git status` tells you: "HEAD detached at …".
- Thinking `origin/main` is live. It is only as fresh as your last `git fetch`.
- Keeping one branch for months. The longer it lives, the harder the merge.

---

[Section overview](README.md) · [Quick view](notes.md) | [Creating and switching branches](02-create-and-switch-branches.md) →

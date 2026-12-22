# Git fork

> Part of **Branching and merging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What is a fork?

A **fork** is your own copy of someone else's repository **on the hosting site** (GitHub, GitLab, Bitbucket). The original is called **upstream**.

There is no `git fork` command. Forking is a feature of the website. For Git, a fork is simply another remote repository.

Why it exists: you can't push to a stranger's repository. With a fork you have a place where you **can** push, and from there you ask the owner to take your change with a **pull request**.

```text
 GitHub:   octo/shop  (upstream)  --- Fork --->  asha/shop  (origin)
                ^                                   |   ^
                |  pull request                clone|   | push
                +-----------------------------------+   |
 Your computer:                                  shop/ -+
```

## Fork, clone or branch?

| | Clone | Branch | Fork |
|---|---|---|---|
| What | Copy on **your computer** | A pointer **inside** one repository | Copy on **the server**, in your account |
| Made with | `git clone` | `git switch -c` | The Fork button, or `gh repo fork` |
| Push rights to the original needed? | No, to read public ones | Yes, to push the branch | **No** |
| Typical use | Always the first step | Daily teamwork | Open source, or your own version of a project |

In a company team everyone normally has write access, so you use branches in one repository and no forks.

## Make a fork on GitHub

1. Open the repository and click **Fork**.
2. Choose the owner (you). Leave **Copy the default branch only** on, unless you need the others.
3. Click **Create fork**.

Or with the GitHub CLI, which can also clone it and add the `upstream` remote:

```bash
# no-run  (needs a GitHub account)
gh auth login
gh repo fork octo/shop --clone
```

## Practise it locally

Two bare repositories play the two GitHub repositories:

```bash
git init -q seed && cd seed
echo "# Shop" > README.md && git add . && git commit -qm "First version"
cd ..
git clone -q --bare seed upstream.git
git clone -q --bare upstream.git fork.git

git clone -q fork.git shop && cd shop
git remote add upstream ../upstream.git
git remote -v
```

```text
origin	/home/asha/work/fork.git (fetch)
origin	/home/asha/work/fork.git (push)
upstream	../upstream.git (fetch)
upstream	../upstream.git (push)
```

By habit **origin** is your fork and **upstream** is the original. These are only names.

To make a push to the original impossible by mistake:

```bash
git remote set-url --push upstream DISABLED
git remote -v | grep upstream
```

```text
upstream	../upstream.git (fetch)
upstream	DISABLED (push)
```

## Keep the fork up to date

A fork does **not** update itself. The owner adds something:

```bash
cd ../seed && echo "Install: npm ci" >> README.md
git commit -qam "Add install step" && git push -q ../upstream.git main
```

You bring it to your computer, then to your fork:

```bash
cd ../shop
git fetch upstream
git switch -q main
git merge --ff-only upstream/main
git push origin main
```

```text
From ../upstream
 * [new branch]      main       -> upstream/main
Updating 93e01f0..22ff20d
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)
To /home/asha/work/fork.git
   93e01f0..22ff20d  main -> main
```

`--ff-only` works as long as you **never commit on your fork's `main`**. Always work on a branch.

Without the command line: the **Sync fork** button on GitHub, or `gh repo sync yourname/shop -b main`.

The whole way to a pull request is in [Collaboration and practice](../11-collaboration-and-practice/README.md).

## Good to know on GitHub

- A fork of a **public** repository is public, and you can't change that separately. A fork of a **private** one is private.
- If you delete your fork, commits you pushed to it can still be reachable through the original. So a password pushed to a fork is leaked: **change it**.
- If a private repository is deleted, its private forks are deleted too. If a public one is deleted, the forks stay.
- Read the **license** before you use forked code in your own product.

## Common mistakes

- Cloning the original, working for hours, and then getting "permission denied" on push. Fork it, then `git remote rename origin upstream` and `git remote add origin <your fork>`. No work is lost.
- Opening the pull request from the fork's `main`.
- Forking only to read or run the code. A clone is enough.

---

← [Cherry-pick (my addition)](09-cherry-pick.md) | [Section overview](README.md) · [Quick view](notes.md)

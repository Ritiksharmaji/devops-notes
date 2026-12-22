# Introduction to Git

> Part of **Introduction to Git** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

**Git** is a free, open-source, **distributed** version control system. Linus Torvalds started it in 2005 for the Linux kernel, after the kernel team lost the free use of their old tool, BitKeeper. It had to be fast, safe against damaged data, and good at thousands of parallel branches.

Git is a program on your computer. **GitHub is a website** that hosts Git repositories: see [Git vs GitHub](07-git-vs-github.md).

## The three areas

A file change moves through three places:

```text
 working tree  --git add-->  staging area  --git commit-->  repository
 (files you edit)            (the index: what              (.git: saved
                              the next commit gets)         commits)
       ^                                                        |
       +--------------------- git switch / git restore ---------+
```

- **Working tree**: the normal files in your folder.
- **Staging area**, also called the **index**: a list of exactly what goes in the next commit.
- **Repository**: the `.git` folder with all commits.

So a tracked file is **modified** (changed, not staged), **staged**, or **committed**.

```bash
git init -q shop && cd shop
echo "tea 10" > prices.txt
git status -s                 # ?? = Git doesn't know this file
git add prices.txt
git status -s                 # A  = staged as a new file
git commit -qm "Add prices"
echo "coffee 20" >> prices.txt
git status -s                 # " M" = modified, not staged
```

```text
?? prices.txt
A  prices.txt
 M prices.txt
```

Why a staging area? You changed five files, but two belong to a bug fix and three to a new feature. Stage two, commit, stage three, commit. The history stays clear. More in [Repositories and basics](../03-repositories-and-basics/README.md).

## Git stores snapshots

Many older tools store a list of **changes per file**. Git thinks in **snapshots**: each commit points to the state of the whole project.

```text
              commit 1     commit 2     commit 3
 prices.txt     A     -->    A2   -->     A2 (same object, reused)
 logo.svg       B     -->    B    -->     B2
```

A file that did not change is not stored again. The new snapshot points to the same stored object. Git calculates a diff when you ask for one. (On disk, Git later packs similar objects together to save space. That is only compression; the model is still snapshots.)

## The four object types

Everything in the repository is one of four **objects**:

| Object | Holds |
|---|---|
| **blob** | The content of one file, without its name |
| **tree** | One folder: names, modes, and links to blobs and other trees |
| **commit** | One tree (the snapshot), parent commit(s), author, committer, message |
| **tag** | An annotated tag: a name, message and a link to an object |

Look at them with `git cat-file -p` (print):

```bash
git add prices.txt && git commit -qm "Add coffee"
echo "--- commit"; git cat-file -p HEAD
echo "--- its tree"; git cat-file -p 'HEAD^{tree}'
echo "--- the blob"; git cat-file -p HEAD:prices.txt
```

```text
--- commit
tree 48eb1287b1d8d8677fe26c004018af3059f14ab3
parent 5a25bebf422d952faf0db1723808c5e7b01f1c5c
author Asha Verma <asha@example.com> 1797955787 +0530
committer Asha Verma <asha@example.com> 1797955787 +0530

Add coffee
--- its tree
100644 blob eaaf4e46d6c2ae0fe461fb3630047f83fe43d6a8	prices.txt
--- the blob
tea 10
coffee 20
```

(The commit hash, parent and times will differ for you. The blob hash is the same, because it depends only on the content.)

```text
 main --> commit 2 --> tree --> blob "tea 10, coffee 20"
             |
          parent
             v
          commit 1 --> tree --> blob "tea 10"
```

A **branch** is only a small pointer to a commit. That is why branches are cheap.

## The hash is the name

The name of an object is the **hash** of its content: 40 hex characters (SHA-1) by default. SHA-256 repositories exist too, with 64 characters.

```bash
echo "hello" | git hash-object --stdin
echo "hello" | git hash-object --stdin
echo "hello!" | git hash-object --stdin
```

```text
ce013625030ba8dba906f756967f9e9ca394464a
ce013625030ba8dba906f756967f9e9ca394464a
4effa19f4f75f846c3229b9dbdbad14eff362f32
```

The same content gives the same name. One extra character gives a totally different name. Two results follow:

- **Damage is noticed.** If a stored object changes, its hash no longer fits. `git fsck` checks this.
- **Commits can't be edited.** A commit holds its parent's hash. Changing an old commit gives it, and every commit after it, a new hash. Commands like `--amend` and `rebase` really make **new** commits.

You rarely type the full hash. A short unique start is enough, usually 7 characters or more.

## Daily commands in one view

| Goal | Command |
|---|---|
| Start a repo / copy one | `git init` / `git clone <url>` |
| See the state | `git status`, `git diff` |
| Save | `git add <file>`, `git commit -m "..."` |
| History | `git log --oneline --graph` |
| New branch | `git switch -c <name>` |
| Join a branch | `git merge <name>` |
| Share | `git push`, `git pull` |

## Common mistakes

- Believing `git commit` sends code to GitHub. It is local. `git push` sends it.
- Editing a file after `git add` and expecting the new edit in the commit. Git staged the older content; add again.
- Changing files inside `.git` by hand. Use commands.
- Thinking that "deleted" means gone. A secret that was once committed stays in the history, even after you delete the file.

---

← [Version control systems](01-version-control-systems.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git features](03-git-features.md) →

---

← [Version control systems](01-version-control-systems.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git features](03-git-features.md) →

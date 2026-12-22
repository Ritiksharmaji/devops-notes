# States of a file

> Part of **Repositories and basic commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The big idea

Git does not save a file the moment you press Ctrl+S. A change passes through **three areas**:

```text
 working tree          staging area (index)        repository (.git)
 you edit here         what the next commit        commits, saved
                       will contain                for good
      |                        |                         |
      |------- git add ------->|------ git commit ------>|
      |<-- git restore --------|                         |
      |                        |<- git restore --staged -|
```

`git restore <file>` copies staging → working tree. `git restore --staged <file>` copies the last commit → staging.

## The states

First question: does Git know the file?

| | Meaning |
|---|---|
| **Untracked** | New file. Git sees it but does not save it |
| **Ignored** | Untracked, and matched by `.gitignore`. Git stays quiet about it |
| **Tracked** | It was in the last commit, or it is staged |

A tracked file is then in one of these states:

| State | Working tree | Staging area |
|---|---|---|
| **Unmodified** (committed) | Same as the last commit | Same as the last commit |
| **Modified** | Changed | Old version |
| **Staged** | Same as staging | New version, ready to commit |

```text
 Untracked --git add--> Staged --git commit--> Unmodified
                          ^                        |
                          |                      edit
                       git add                     |
                          +------- Modified <------+
```

## Walk one file through all states

`git status --short` prints two letters: the **left** one is the staging area, the **right** one is the working tree.

```bash
git init -q states
cd states
echo "price = 10" > cart.txt
git status --short
```

```text
?? cart.txt
```

`??` = **untracked**. Now stage it:

```bash
git add cart.txt
git status --short
```

```text
A  cart.txt
```

`A` on the left = **staged**, a new file. Commit it:

```bash
git commit -q -m "Add cart"
git status --short
git status
```

```text
On branch main
nothing to commit, working tree clean
```

The short form printed nothing: the file is **unmodified**. Edit it:

```bash
echo "tax = 2" >> cart.txt
git status --short
```

```text
 M cart.txt
```

` M` with a space on the left = **modified**, not staged.

## One file can be in two states

Stage the change, then edit again.

```bash
git add cart.txt
echo "discount = 1" >> cart.txt
git status --short
```

```text
MM cart.txt
```

`MM`: one change is staged, another is not. `git add` took a **copy** of the file at that moment. A commit now would save the tax line but not the discount line. Look at each part:

```bash
echo "--- staged:"
git diff --staged | grep '^[+]' | tail -1
echo "--- not staged:"
git diff | grep '^[+]' | tail -1
```

```text
--- staged:
+tax = 2
--- not staged:
+discount = 1
```

To include both, run `git add cart.txt` again before the commit.

## Leaving Git: untrack a file

| You want | Command |
|---|---|
| Delete the file and stage the deletion | `git rm file` |
| Stop tracking it, but **keep it on disk** | `git rm --cached file` |
| Stop seeing an untracked file | Add it to `.gitignore` |

```bash
git add cart.txt
git commit -q -m "Add tax and discount"
echo "SECRET=demo" > .env
git add .env
git commit -q -m "Add env by mistake"

echo ".env" >> .gitignore
git rm --cached .env
git add .gitignore
git commit -q -m "Stop tracking .env"
ls -A
git status --short --ignored
```

```text
rm '.env'
.env
.git
.gitignore
cart.txt
!! .env
```

`!!` = **ignored**. The file is on disk but no longer tracked.

Two warnings:

- `.gitignore` has **no effect on tracked files**. You must also run `git rm --cached`.
- The secret is **still in the old commit**. A real one must be changed (rotated) at once. Cleaning the history is in [Advanced commands](../08-advanced-commands/README.md).

When teammates pull that commit, Git deletes their tracked copy of the file. Warn them first.

## Common mistakes

- Thinking that saving the file, or `git add`, is a commit. A commit needs `git commit`.
- Editing after `git add` and forgetting to add again.
- Adding a tracked file to `.gitignore` and wondering why it still shows up.
- Believing "tracked" means "uploaded". Nothing leaves your computer before `git push`.

---

← [Setting up a repository](01-setting-up-a-repository.md) | [Section overview](README.md) · [Quick view](notes.md) | [git add and all its types](03-git-add.md) →

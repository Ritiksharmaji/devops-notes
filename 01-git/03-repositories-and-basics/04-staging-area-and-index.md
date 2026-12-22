# Staging area and the index

> Part of **Repositories and basic commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Three names, one thing

**Staging area**, **index** and **cache** all mean the same place: the list of files for the **next commit**. That is why options are called `--staged` or `--cached`. The command `git stage` also exists; it is just another name for `git add`.

On disk it is one file, `.git/index`.

## Why it exists

Other tools commit whatever changed. Git lets you **prepare** the commit first:

- Split mixed work into small, clear commits.
- Leave debug lines or a local config change out.
- Review the exact content before saving it: `git diff --staged`.

## What is in it

A common idea is "the index is empty after a commit". Not so. It always holds the **complete list of tracked files**. After a commit it is simply equal to that commit.

```bash
git init -q shop
cd shop
echo "home" > index.html
echo "about" > about.html
git add .
git commit -q -m "Add pages"
git status --short
git ls-files --stage
```

```text
100644 09e1… 0    about.html
100644 5e72… 0    index.html
```

Status is clean, yet the index has two entries. The columns: file mode, **hash of the content**, stage number, path. The stage number is 0, except during a merge conflict, when 1, 2 and 3 hold the base, our and their versions.

Now see what `git add` really does:

```bash
echo "home v2" > index.html
git ls-files --stage index.html
git add index.html
git ls-files --stage index.html
git cat-file -p :index.html
```

```text
100644 5e72… 0    index.html
100644 b33f… 0    index.html
home v2
```

`git add` stored the new content in `.git/objects` and put its hash in the index. `:index.html` means "the version in the index".

This has a useful side effect: **content that was staged once can often be recovered**, even if you never committed it. See [Undoing changes](../06-changes-and-undo/README.md).

## Three versions of each file

```text
 HEAD (last commit)      index (staged)         working tree
      "home"               "home v2"              "home v2"
         \___ git diff --staged ___/ \___ git diff ___/
          \_____________ git diff HEAD ______________/
```

| Command | Compares |
|---|---|
| `git diff` | Index → working tree: what is **not** staged |
| `git diff --staged` | HEAD → index: what **will be** committed |
| `git diff HEAD` | HEAD → working tree: both together |

```bash
git diff --staged
```

```text
diff --git a/index.html b/index.html
index 5e72..b33f… 100644
--- a/index.html
+++ b/index.html
@@ -1 +1 @@
-home
+home v2
```

## Staging commands

| Goal | Command |
|---|---|
| Stage a file | `git add <file>` |
| Stage everything | `git add -A` |
| Stage part of a file | `git add -p <file>` |
| Stage a deletion | `git rm <file>`, or delete it and `git add <file>` |
| Unstage, keep the edit | `git restore --staged <file>` |
| Unstage part of a file | `git restore --staged -p <file>` |
| Remove from the index, keep on disk | `git rm --cached <file>` |
| List the index | `git ls-files --stage` |

### Stage a deletion, and take it back

```bash
git rm about.html
git status --short
git restore --staged about.html
git status --short
git restore about.html
git status --short
```

```text
rm 'about.html'
D  about.html
M  index.html
 D about.html
M  index.html
M  index.html
```

The first `restore` brought it back into the index, the second one back to disk. In one step: `git restore --staged --worktree about.html`.

### Unstage

```bash
git restore --staged index.html
git status --short
cat index.html
```

```text
 M index.html
home v2
```

The edit is safe. Unstaging never changes your file.

`git rm --cached index.html` is **not** the same. It stages the **deletion** of the file, so the next commit removes it from the project:

```bash
git rm --cached -q index.html
git status --short
git restore --staged index.html
```

```text
D  index.html
?? index.html
```

Use `restore --staged` to unstage, and `rm --cached` to stop tracking.

## Skipping the staging area

```bash
git commit -a -q -m "Update home page"
git log --oneline
```

```text
8f9d… Update home page
87cf… Add pages
```

`-a` stages every **tracked** changed file and commits. Fast for small work, but new files are left out and you skip the review.

## When the index is locked

```text
fatal: Unable to create '.../.git/index.lock': File exists.
```

Git locks the index while it writes. Usually another Git process is running, often your editor. If none is, an old one crashed and left the file. The fix is in [Advanced usage and fixes](../09-advanced-usage-and-fixes/README.md).

## Common mistakes

- Using `git rm --cached` to unstage an edit.
- Reading `git diff`, seeing nothing, and thinking there are no changes. They may be staged: try `git diff --staged`.
- Deleting `.git/index` as a "fix" without knowing that everything staged is lost.

---

← [git add and all its types](03-git-add.md) | [Section overview](README.md) · [Quick view](notes.md) | [git commit](05-git-commit.md) →

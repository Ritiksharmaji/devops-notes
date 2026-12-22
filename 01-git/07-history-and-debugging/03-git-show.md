# Git show

> Part of **History and debugging** (GeeksforGeeks Git tutorial). Notes are in my own words.

`git show` prints **one object** in a readable way. For a commit that means the message and the diff. `git log` is for many commits, `git show` for a closer look at one.

```bash
git init -q shop && cd shop
printf 'price = 100\nname = pen\n' > item.txt && git add . && git commit -qm "Add item"
printf 'price = 90\nname = pen\n' > item.txt
echo "todo" > notes.txt
git add . && git commit -qm "Lower price, add notes"
git tag -a v1.0 -m "First release"
git show
```

```text
commit 51eaf9ab94000f0fd3e1f369f9b0a94196b5dbf5 (HEAD -> main, tag: v1.0)
Author: Asha Verma <asha@example.com>
Date:   Tue Dec 22 21:45:39 2026 +0530

    Lower price, add notes

diff --git a/item.txt b/item.txt
index 0709247..7f8b1ea 100644
--- a/item.txt
+++ b/item.txt
@@ -1,2 +1,2 @@
-price = 100
+price = 90
 name = pen
diff --git a/notes.txt b/notes.txt
new file mode 100644
index 0000000..258cd57
--- /dev/null
+++ b/notes.txt
@@ -0,0 +1 @@
+todo
```

Without an argument it shows `HEAD`. Lines with `-` were removed, lines with `+` were added.

## What you can show

| Command | Shows |
|---|---|
| `git show <commit>` | Message and diff |
| `git show main` | The last commit of a branch |
| `git show v1.0` | The tag's text, then its commit |
| `git show HEAD~1:item.txt` | The **file** as it was in that commit |
| `git show HEAD:src/` | The list of files in a folder |
| `git show :item.txt` | The file in the **staging area** |

## The most useful trick: a file from the past

You don't need to switch branches to see an old version:

```bash
git show HEAD~1:item.txt
git show HEAD~1:item.txt > /dev/null && git show HEAD~1:item.txt > old-item.txt
diff old-item.txt item.txt || true
```

```text
price = 100
name = pen
1c1
< price = 100
---
> price = 90
```

The part before `:` is any commit or branch, the part after it is the path **from the top of the repository**. Inside a sub-folder, write `HEAD:./file` for a path from where you are.

To put the old version back in place, use `git restore --source=HEAD~1 item.txt`.

## Less output

```bash
rm old-item.txt
git show --stat --oneline
echo "---"
git show --name-status --format="%h %an: %s"
echo "---"
git show HEAD --oneline -- item.txt
echo "---"
git show -s --format="%h %s" v1.0^{commit}
```

```text
51eaf9a (HEAD -> main, tag: v1.0) Lower price, add notes
 item.txt  | 2 +-
 notes.txt | 1 +
 2 files changed, 2 insertions(+), 1 deletion(-)
---
51eaf9a Asha Verma: Lower price, add notes

M	item.txt
A	notes.txt
---
51eaf9a (HEAD -> main, tag: v1.0) Lower price, add notes
diff --git a/item.txt b/item.txt
index 0709247..7f8b1ea 100644
--- a/item.txt
+++ b/item.txt
@@ -1,2 +1,2 @@
-price = 100
+price = 90
 name = pen
---
51eaf9a Lower price, add notes
```

| Option | Effect |
|---|---|
| `--stat` | Files and line counts |
| `--name-only`, `--name-status` | Only file names |
| `-s` (`--no-patch`) | No diff |
| `--format="…"` | The same codes as `git log` |
| `-- file` | Only this file's diff |
| `-w` | Ignore changes in spaces |
| `--word-diff` | Show changed words |

An annotated tag is its own object. `v1.0^{commit}` means "the commit behind it".

## Names for commits

These work in `show` and everywhere else:

| Name | Meaning |
|---|---|
| `HEAD~1`, `HEAD~3` | One / three commits back, always along the **first parent** |
| `HEAD^` | First parent (same as `HEAD~1`) |
| `HEAD^2` | **Second** parent of a merge commit |
| `main@{1}` | Where `main` was one move ago (reflog) |
| `main@{yesterday}` | Where it was yesterday, in **your** repository |
| `:/Lower` | Newest commit whose message matches "Lower" |
| `@` | Short for `HEAD` |

```text
        A --- B --- M  <- HEAD        HEAD^1 = B     HEAD~1 = B
         \         /                  HEAD^2 = D     HEAD~2 = A
          C ----- D                   HEAD^2~1 = C
```

```bash
git show -s --oneline ':/Lower'
git rev-parse --short HEAD~1
```

```text
51eaf9a (HEAD -> main, tag: v1.0) Lower price, add notes
c77bddc
```

## Merge commits

`git show <merge>` often shows no diff, only the message. It uses a "combined" view that lists only places where the result differs from **both** parents, so mostly solved conflicts. To see everything the merge brought in:

```bash
git switch -q -c feature HEAD~1
echo "f" > feature.txt && git add . && git commit -qm "Add feature"
git switch -q main
git merge -q feature -m "Merge feature"
git show --oneline --stat --diff-merges=first-parent
```

```text
57d859e (HEAD -> main) Merge feature
 feature.txt | 1 +
 1 file changed, 1 insertion(+)
```

## Look inside Git's storage

`git cat-file` is the low-level brother:

```bash
git cat-file -t HEAD
git cat-file -p HEAD~1
git cat-file -p HEAD~1:item.txt
```

```text
commit
tree 1fdad75945a3d3281d09a1867594d97581dd0411
parent c77bddcf403faac6ca2ca0bcb3ee33d94caf23bc
author Asha Verma <asha@example.com> 1797956139 +0530
committer Asha Verma <asha@example.com> 1797956139 +0530

Lower price, add notes
price = 90
name = pen
```

A commit is a small text: a **tree** (the list of files), its parents, author, committer and the message. The diff is **not stored**; Git calculates it when you ask.

## Common mistakes

- `git show item.txt`. Git looks for a commit with that name. You need `HEAD:item.txt`.
- Mixing up `HEAD~2` (two steps back) and `HEAD^2` (second parent).
- On Windows `cmd`, `^` is a special character. Use `HEAD~1`, or quotes.

---

← [Customizing the output of git log](02-customize-git-log.md) | [Section overview](README.md) · [Quick view](notes.md) | [Refs and the reflog](04-refs-and-reflog.md) →

# git diff

> Part of **Changes and undo** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it does

`git status` says **which** files changed. `git diff` shows **which lines**. It only reads, it never changes anything.

## The comparisons you need

```text
 last commit (HEAD)        staging area          working tree
        |------ --staged ------>|------ (none) ------>|
        |---------------- git diff HEAD ------------->|
```

| Command | Compares | Question |
|---|---|---|
| `git diff` | Staging → working tree | What have I not staged? |
| `git diff --staged` (or `--cached`) | HEAD → staging | What will I commit? |
| `git diff HEAD` | HEAD → working tree | Everything since the last commit |
| `git diff A B` | Commit A → commit B | How do two versions differ? |
| `git diff main...feature` | Common ancestor → `feature` | What does the branch add? |

## Read the output

```bash
git init -q shop
cd shop
printf 'const price = 10;\nconst tax = 2;\nconsole.log(price + tax);\n' > cart.js
echo "# Shop" > README.md
git add .
git commit -q -m "Start"

printf 'const price = 12;\nconst tax = 2;\nconsole.log(price + tax);\n' > cart.js
git diff
```

```text
diff --git a/cart.js b/cart.js
index 8cff..7eea… 100644
--- a/cart.js
+++ b/cart.js
@@ -1,3 +1,3 @@
-const price = 10;
+const price = 12;
 const tax = 2;
 console.log(price + tax);
```

| Line | Meaning |
|---|---|
| `--- a/cart.js` | Old version |
| `+++ b/cart.js` | New version |
| `@@ -1,3 +1,3 @@` | A **hunk**: old file from line 1, 3 lines; new file from line 1, 3 lines |
| `-` / `+` | Removed / added line |
| Starts with a space | Unchanged, shown for context |

A changed line is one `-` and one `+`. Git has no "changed" sign.

In a terminal, a long diff opens in a pager: space = next page, `/text` = search, `q` = quit.

## Staged and not staged

```bash
git add cart.js
echo "Run: node cart.js" >> README.md
echo "not staged: $(git diff --name-only)"
echo "staged:     $(git diff --staged --name-only)"
echo "both:       $(git diff HEAD --name-only | tr '\n' ' ')"
```

```text
not staged: README.md
staged:     cart.js
both:       README.md cart.js
```

An **untracked** file is in none of them, because Git has no old version. Use `git add -N <file>` to make it appear in `git diff`.

## Shorter views

```bash
git diff HEAD --stat
git diff HEAD --name-status
git diff --staged --word-diff
```

```text
 README.md | 1 +
 cart.js   | 2 +-
 2 files changed, 2 insertions(+), 1 deletion(-)
M    README.md
M    cart.js
diff --git a/cart.js b/cart.js
index 8cff..7eea… 100644
--- a/cart.js
+++ b/cart.js
@@ -1,3 +1,3 @@
const price = [-10;-]{+12;+}
const tax = 2;
console.log(price + tax);
```

`--word-diff` marks the changed **words**. It is great for text and long lines.

| Option | Shows |
|---|---|
| `--stat` | Files and number of lines |
| `--name-only` | File names |
| `--name-status` | Names with `M`, `A`, `D`, `R` |
| `--word-diff` (`--color-words`) | Changed words |
| `-w` | Ignores white space, good after re-indenting |
| `-U0` / `-U10` | 0 or 10 context lines, not 3 |
| `--check` | White space errors and forgotten conflict markers |
| `--diff-filter=D` | Only deleted files (`A`, `M`, `R` ...) |
| `--exit-code` / `--quiet` | Exit code 1 if there is a difference, for scripts |

## Only some files

Put paths after `--`, so that Git can't mix up a file name with a branch name.

```bash
git diff HEAD -- cart.js | tail -4
echo "== without README"
git diff HEAD --name-only -- . ':!README.md'
```

```text
-const price = 10;
+const price = 12;
 const tax = 2;
 console.log(price + tax);
== without README
cart.js
```

`':!path'` **excludes** a path. Very useful for `':!package-lock.json'`.

## Compare branches: two dots and three dots

```bash
git commit -q -a -m "Raise price"
git switch -q -c feature
echo "coupon" > coupon.js
git add .
git commit -q -m "Add coupon"
git switch -q main
echo "MIT" > LICENSE
git add .
git commit -q -m "Add license"

echo "== main..feature"
git diff --name-status main..feature
echo "== main...feature"
git diff --name-status main...feature
```

```text
== main..feature
D    LICENSE
A    coupon.js
== main...feature
A    coupon.js
```

```text
        F  feature   (adds coupon.js)
       /
 A--- B
       \
        L  main      (adds LICENSE)
```

- `main..feature` (same as `main feature`) compares the **two tips**. `LICENSE` looks deleted, only because `feature` does not have it yet.
- `main...feature` compares **B → F**: only what the branch did. This is what a pull request shows.

Careful: in `git log` the dots mean something else. There, `main..feature` is a list of commits that are in `feature` but not in `main`.

## Compare commits

```bash
git diff --stat HEAD~2 HEAD
git diff HEAD~2 HEAD -- cart.js | grep '^[+-]const'
```

```text
 LICENSE   | 1 +
 README.md | 1 +
 cart.js   | 2 +-
 3 files changed, 3 insertions(+), 1 deletion(-)
-const price = 10;
+const price = 12;
```

For one single commit, `git show <hash>` is shorter.

Two files that are not in Git at all:

```bash
echo a > ../one.txt
echo b > ../two.txt
git diff --no-index ../one.txt ../two.txt | tail -2 || true
```

```text
-a
+b
```

## Common mistakes

- "`git diff` is empty, so nothing changed." The change may be staged, untracked or not saved.
- Two dots when you want to review a branch. Use three.
- Committing without `git diff --staged`. It takes ten seconds and catches debug lines and secrets.
- A whole file shown as changed: usually line endings (CRLF and LF) or a formatter. Test with `git diff -w --stat`.

---

[Section overview](README.md) · [Quick view](notes.md) | [Renaming and moving files](02-rename-and-move-files.md) →

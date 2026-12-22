# Git log

> Part of **History and debugging** (GeeksforGeeks Git tutorial). Notes are in my own words.

`git log` shows the commits you can reach from where you are, newest first. The full history is rarely what you want, so the skill is **filtering**.

## A practice repository

The dates are set by hand, so that the date filters have something to find:

```bash
git init -q shop && cd shop
save() { git add -A; GIT_AUTHOR_DATE="$1" GIT_COMMITTER_DATE="$1" git commit -q --author="$2" -m "$3"; }
ASHA="Asha Verma <asha@example.com>"; RAVI="Ravi Nair <ravi@example.com>"
echo "home" > index.html;             save "2026-10-05T10:00:00+0530" "$ASHA" "Add home page"
mkdir src; echo "total = 0" > src/cart.js; save "2026-10-20T11:00:00+0530" "$RAVI" "Add cart"
echo "total = price" > src/cart.js;   save "2026-11-03T09:30:00+0530" "$RAVI" "Fix cart total"
git switch -q -c search
echo "find()" > src/search.js;        save "2026-11-10T15:00:00+0530" "$ASHA" "Add search"
git switch -q main
echo "home v2" > index.html;          save "2026-11-12T12:00:00+0530" "$ASHA" "New home text"
git merge -q search -m "Merge search"
git log -2
```

```text
commit d9ae2312bb9ac0fb81bbcf63d7cc25d563c9544a (HEAD -> main)
Merge: 54ea447 14c5987
Author: Asha Verma <asha@example.com>
Date:   Tue Dec 22 21:45:33 2026 +0530

    Merge search

commit 54ea4478a3b500db7085433c4d146bdb9570456c
Author: Asha Verma <asha@example.com>
Date:   Thu Nov 12 12:00:00 2026 +0530

    New home text
```

| Line | Meaning |
|---|---|
| `commit …` | The full hash, the commit's identity |
| `Merge: a b` | Only on merge commits: the two parents |
| `Author` | Who wrote the change |
| `Date` | When it was **written** (author date) |

In a terminal the output opens in a pager: `Space` next page, `/word` search, `n` next hit, `q` quit. `git --no-pager log` prints directly.

## Short views

```bash
git log --oneline --graph --all
```

```text
*   d9ae231 (HEAD -> main) Merge search
|\
| * 14c5987 (search) Add search
* | 54ea447 New home text
|/
* d429347 Fix cart total
* 5fd0fe5 Add cart
* 1a64c76 Add home page
```

This is the one to remember. `--graph` draws the branches, `--all` includes every branch, not only the current one.

## What changed

```bash
git log -1 --stat --oneline search
git log -1 -p --oneline search
```

```text
14c5987 (search) Add search
 src/search.js | 1 +
 1 file changed, 1 insertion(+)
14c5987 (search) Add search
diff --git a/src/search.js b/src/search.js
new file mode 100644
index 0000000..5d1939f
--- /dev/null
+++ b/src/search.js
@@ -0,0 +1 @@
+find()
```

| Option | Shows |
|---|---|
| `--stat` | Files and number of lines |
| `--name-only` / `--name-status` | File names / with `A`, `M`, `D`, `R` |
| `-p` | The full diff |
| `-p --word-diff` | Changed words instead of lines |

Merge commits show no diff by default. Add `-m --first-parent` to see what a merge brought in.

## Filters

```bash
echo "--- by author";  git log --oneline --author=Ravi
echo "--- by date";    git log --oneline --since=2026-11-01 --until=2026-11-11
echo "--- by message"; git log --oneline -i --grep=fix
echo "--- by file";    git log --oneline -- src/cart.js
```

```text
--- by author
d429347 Fix cart total
5fd0fe5 Add cart
--- by date
14c5987 (search) Add search
d429347 Fix cart total
--- by message
d429347 Fix cart total
--- by file
d429347 Fix cart total
5fd0fe5 Add cart
```

| Filter | Finds |
|---|---|
| `-5` or `-n 5` | The last five |
| `--author=Ravi` | Author name or email contains this |
| `--since="2 weeks ago"` / `--until=…` | By date (it uses the **committer** date) |
| `--grep=text` | In the commit **message** (`-i`: any case) |
| `-S text` / `-G regex` | In the **code** that was changed |
| `-- path` | Commits that touched the file or folder |
| `--merges` / `--no-merges` | Only merges / no merges |
| `--first-parent` | Only the main line, not inside merged branches |

You can combine them. Two `--grep` options mean "or"; add `--all-match` for "and".

The `--` before a path tells Git "from here on only files". You need it if the file is deleted, or if a branch has the same name.

## One file through renames

`git log -- file` stops at a rename. `--follow` goes on (for one file only):

```bash
git mv src/cart.js src/basket.js
git commit -qm "Rename cart to basket"
echo "--- normal";  git log --oneline -- src/basket.js
echo "--- follow";  git log --oneline --follow -- src/basket.js
```

```text
--- normal
35e3407 (HEAD -> main) Rename cart to basket
--- follow
35e3407 (HEAD -> main) Rename cart to basket
d429347 Fix cart total
5fd0fe5 Add cart
```

The history of only some lines, or of one function:

```bash
git log --oneline -L1,1:src/basket.js | head -12
```

```text
d429347 Fix cart total
diff --git a/src/cart.js b/src/cart.js
index 0cd9610..04b64e4 100644
--- a/src/cart.js
+++ b/src/cart.js
@@ -1,1 +1,1 @@
-total = 0
+total = price
5fd0fe5 Add cart
diff --git a/src/cart.js b/src/cart.js
new file mode 100644
index 0000000..0cd9610
```

## Ranges: what is in one branch but not the other?

```bash
git switch -q -c pay HEAD~1
echo "pay()" > src/pay.js && git add . && git commit -qm "Add payment"
echo "--- main..pay";  git log --oneline main..pay
echo "--- pay..main";  git log --oneline pay..main
echo "--- main...pay"; git log --oneline --left-right main...pay
```

```text
--- main..pay
e131cef (HEAD -> pay) Add payment
--- pay..main
35e3407 (main) Rename cart to basket
--- main...pay
< 35e3407 (main) Rename cart to basket
> e131cef (HEAD -> pay) Add payment
```

| Range | Meaning |
|---|---|
| `main..pay` | In `pay`, not in `main` ("what will I add?") |
| `pay..main` | In `main`, not in `pay` ("what am I missing?") |
| `main...pay` | In one of them, but not in both |
| `origin/main..HEAD` | My commits that are **not pushed** |
| `v1.0..v1.1` | Everything between two releases |

## A summary by person

```bash
git shortlog -sn --no-merges main
```

```text
     4	Asha Verma
     2	Ravi Nair
```

## Common mistakes

- Searching for code with `--grep`. That looks only in messages. Use `-S`.
- Not finding a commit because it is on another branch. Add `--all`.
- Forgetting `git fetch` before looking at `origin/main`.

---

[Section overview](README.md) · [Quick view](notes.md) | [Customizing the output of git log](02-customize-git-log.md) →

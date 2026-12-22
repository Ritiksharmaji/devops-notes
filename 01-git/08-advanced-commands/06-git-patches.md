# Patches in Git

> Part of **Advanced commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

A **patch** is a text file that describes a change: which lines go away and which are added. You can send it by email or chat, and the other person can apply it **without access to your repository**.

Pull requests replaced patches for most teams. You still meet them:

- Projects such as the Linux kernel and Git itself work with patches by email.
- You can't push (no access, no network), but you can send a file.
- You want to move unfinished changes to another machine.
- Tools like `patch-package` keep small fixes for npm packages as patches.

## Two kinds of patch file

| | Diff patch | Mail patch |
|---|---|---|
| Made by | `git diff > x.patch` | `git format-patch` |
| Contains | Only the changes | Changes + **author, date, message** |
| Applied by | `git apply` | `git am` |
| Result | Changed files, no commit | **Real commits** |
| Use for | Unfinished work, quick help | Finished commits |

## Setup

Asha has the project. Ravi has a copy of it and no permission to push.

```bash
git init -q asha && cd asha
printf 'milk 40\nbread 30\neggs 60\n' > prices.txt
git add . && git commit -qm "Add price list"
cd ..
git clone -q asha ravi
cd ravi
git config user.name "Ravi Nair"
git config user.email "ravi@example.com"
```

## git diff and git apply: only the changes

```bash
sed -i.bak 's/bread 30/bread 35/' prices.txt && rm prices.txt.bak
git diff > ../bread.patch
cat ../bread.patch
```

```text
diff --git a/prices.txt b/prices.txt
index 3e8b…..8617… 100644
--- a/prices.txt
+++ b/prices.txt
@@ -1,3 +1,3 @@
 milk 40
-bread 30
+bread 35
 eggs 60
```

How to read it: `---` is the old file, `+++` the new one. `@@ -1,3 +1,3 @@` says "3 lines from line 1, before and after". `-` lines are removed, `+` lines are added, and the others are context that helps Git find the place.

Asha checks it first, then applies it:

```bash
cd ../asha
git apply --stat ../bread.patch      # what would change?
git apply --check ../bread.patch     # does it fit? silent means yes
git apply ../bread.patch
git status --short
```

```text
prices.txt |    2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
 M prices.txt
```

`git apply` changed the file but made no commit. Useful options:

| Option | Meaning |
|---|---|
| `--index` | Also stage the change |
| `-R` | Reverse: undo the patch |
| `--3way` | If it does not fit, do a merge and leave conflict markers |
| `--reject` | Apply what fits, write the rest to `.rej` files |

Undo it with `-R`:

```bash
git apply -R ../bread.patch
git status --short | wc -l | tr -d ' '
```

```text
0
```

`git diff` does not include **untracked** files, and staged changes need `git diff --cached`. For everything since the last commit, run `git add -A` and then `git diff --cached --binary > work.patch`. `--binary` is needed for images.

## git format-patch and git am: whole commits

Ravi makes two real commits on a branch:

```bash
cd ../ravi
git switch -qc more-prices
git commit -qam "Raise bread price"
echo "butter 55" >> prices.txt
git commit -qam "Add butter"
git format-patch main -o ../outbox
sed -n 2,5p ../outbox/0001-*.patch | grep -v '^Date'
```

```text
../outbox/0001-Raise-bread-price.patch
../outbox/0002-Add-butter.patch
From: Ravi Nair <ravi@example.com>
Subject: [PATCH 1/2] Raise bread price
```

One file per commit, numbered in order. `main` means "all commits that `main` does not have".

| Command | Which commits |
|---|---|
| `git format-patch main` | Everything after `main` |
| `git format-patch -1` | Only the last commit |
| `git format-patch -1 <commit>` | One given commit |
| `git format-patch v1.0..v1.1` | A range |
| `git format-patch main --stdout > all.patch` | All in one file |
| `git format-patch main --cover-letter` | Adds a `0000` file for an introduction |

Asha applies them with **`git am`** (from "apply mailbox"):

```bash
cd ../asha
git switch -qc review-ravi
git am ../outbox/*.patch
git log --format='%an | %cn | %s'
```

```text
Applying: Raise bread price
Applying: Add butter
Ravi Nair | Asha Verma | Add butter
Ravi Nair | Asha Verma | Raise bread price
Asha Verma | Asha Verma | Add price list
```

Ravi is still the **author**; Asha is the **committer**, because she applied it. The commit ids are different from Ravi's, since the committer and the time are part of the id.

Add `-s` (`git am -s`) to put your own `Signed-off-by:` line in each message. Some projects require it.

## When a patch does not fit

Asha's `main` has a different bread price now:

```bash
git switch -q main
sed -i.bak 's/bread 30/bread 32/' prices.txt && rm prices.txt.bak
git commit -qam "Small bread increase"
git am --3way ../outbox/0001-*.patch || true
git diff
```

```text
Applying: Raise bread price
Using index info to reconstruct a base tree...
M	prices.txt
Falling back to patching base and 3-way merge...
Auto-merging prices.txt
CONFLICT (content): Merge conflict in prices.txt
error: Failed to merge in the changes.
hint: Use 'git am --show-current-patch=diff' to see the failed patch
hint: When you have resolved this problem, run "git am --continue".
hint: If you prefer to skip this patch, run "git am --skip" instead.
hint: To restore the original branch and stop patching, run "git am --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
Patch failed at 0001 Raise bread price
diff --cc prices.txt
index 222a…,8617…..0000…
--- a/prices.txt
+++ b/prices.txt
@@@ -1,3 -1,3 +1,7 @@@
  milk 40
++<<<<<<< HEAD
 +bread 32
++=======
+ bread 35
++>>>>>>> Raise bread price
  eggs 60
```

`git am` stopped in the middle, like a rebase. With `--3way` you get normal conflict markers. Without it, `git am` only says that the patch does not apply.

```bash
printf 'milk 40\nbread 35\neggs 60\n' > prices.txt
git add prices.txt
git am --continue
git log --oneline
```

```text
Applying: Raise bread price
53d5… Raise bread price
1af2… Small bread increase
20c9… Add price list
```

| To | Run |
|---|---|
| Continue after you fixed and staged the files | `git am --continue` |
| Leave this patch out | `git am --skip` |
| Stop, and go back to the state before `git am` | `git am --abort` |

`--3way` works only if your repository has the older version of the file that the patch was made from. The `index 1234..5678` line in the patch names it.

## Patch or cherry-pick?

If both branches are in the **same** repository, or you can fetch the other one, use `git cherry-pick <commit>`. It does the same work without files. Patches are for when no connection exists. To send patches by email, see `git send-email` in [Advanced usage and fixes](../09-advanced-usage-and-fixes/README.md).

## Common mistakes

- **Using `git apply` on `format-patch` files.** It works, but you lose the author and the message. Use `git am`.
- **Copying a patch through a chat or an email body.** Spaces and line endings change, and then you see `corrupt patch` or `patch does not apply`. Send it as an attached file.
- **Colour codes in the file.** With `color.ui=always`, `git diff > file` contains colour characters. Use `--no-color`.
- **Applying in the wrong place.** Run it from the top folder of the repository.
- **Applying a stranger's patch without reading it.** It can change build scripts too. Look at `--stat`, then at the text.

---

← [Git hooks](05-git-hooks.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git prune and gc](07-git-prune-and-gc.md) →

# Cherry-pick (my addition)

> Part of **Branching and merging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it does

`git cherry-pick <commit>` copies the **change of one commit** to the branch you are on. It makes a new commit with the same message and author, but a new hash.

```text
A --- B --- C --- D       <- main
 \
  R --- C'                <- release/1.0

git switch release/1.0
git cherry-pick C
```

The classic use: a bug is fixed on `main`, and the version customers use needs **only that fix**, not the unfinished features around it (a **backport**).

## Try it

```bash
git init -q shop && cd shop
echo "price = 100" > price.txt && git add . && git commit -qm "Version 1.0"
git branch release/1.0
echo "beta" > new-ui.txt && git add . && git commit -qm "Start new UI"
echo "price = 90" > price.txt && git commit -qam "Fix wrong price"
echo "beta 2" >> new-ui.txt && git commit -qam "More new UI"
git log --oneline
```

```text
f2188ca (HEAD -> main) More new UI
d84c7a1 Fix wrong price
38a971c Start new UI
2a896e7 (release/1.0) Version 1.0
```

```bash
FIX=$(git log --format=%h --grep="Fix wrong price")
git switch -q release/1.0
git cherry-pick -x "$FIX"
git log -1 --format='%h %s%n%n%b'
ls && cat price.txt
```

```text
[release/1.0 cff5ab1] Fix wrong price
 Date: Tue Dec 22 21:45:28 2026 +0530
 1 file changed, 1 insertion(+), 1 deletion(-)
cff5ab1 Fix wrong price

(cherry picked from commit d84c7a113253ab9c8e98d57c0251b83529f4a5af)

price.txt
price = 90
```

The fix is here, the new UI is not. `-x` adds the line "cherry picked from commit …", so others can see where it came from. Use it only when the original commit is public.

## Options

| Command | Meaning |
|---|---|
| `git cherry-pick A B` | Two commits, in this order |
| `git cherry-pick A..D` | All after `A` up to `D` (**without `A`**) |
| `git cherry-pick A^..D` | The same, **with `A`** |
| `-x` | Note the original hash in the message |
| `-n` (`--no-commit`) | Only change files and staging area; you commit |
| `-e` | Edit the message |
| `-m 1` | Pick a **merge commit**, compared with parent 1 |
| `--continue` / `--skip` / `--abort` | After a conflict |

## Conflicts

The change must fit the target branch. If the lines are different there, you get a normal conflict:

```bash
echo "price = 95 EUR" > price.txt && git commit -qam "Price in EUR"
git switch -q main
echo "price = 85" > price.txt && git commit -qam "Lower price"
git switch -q release/1.0
git cherry-pick main || true
cat price.txt
```

```text
Auto-merging price.txt
CONFLICT (content): Merge conflict in price.txt
error: could not apply 7fe549c... Lower price
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git cherry-pick --continue".
hint: You can instead skip this commit with "git cherry-pick --skip".
hint: To abort and get back to the state before "git cherry-pick",
hint: run "git cherry-pick --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
<<<<<<< HEAD
price = 95 EUR
=======
price = 85
>>>>>>> 7fe549c (Lower price)
```

Solve the file, then `git add` and continue:

```bash
echo "price = 85 EUR" > price.txt
git add price.txt
git cherry-pick --continue
git log --oneline -3
```

```text
[release/1.0 cf8d759] Lower price
 Date: Tue Dec 22 21:45:29 2026 +0530
 1 file changed, 1 insertion(+), 1 deletion(-)
cf8d759 (HEAD -> release/1.0) Lower price
6317e1f Price in EUR
cff5ab1 Fix wrong price
```

## Which commits are missing here?

`git cherry` compares **changes**, not hashes. `-` means the change is already here, `+` means it is not:

```bash
git cherry -v release/1.0 main
```

```text
+ 38a971cd7e6fe298d556f13526cef0d1da593c79 Start new UI
- d84c7a113253ab9c8e98d57c0251b83529f4a5af Fix wrong price
+ f2188ca57a20d0e68e38d5ba700744f84a6b1437 More new UI
+ 7fe549c1ffeee8ce61583afce45669b2c4dd0c7f Lower price
```

"Lower price" shows `+`: we changed it while solving the conflict, so for Git it is a different change.

## Another use: wrong branch

You committed on `main`, but it belongs to a feature branch, and you have **not pushed**:

```bash
git switch -q main
echo "chat" > chat.txt && git add . && git commit -qm "Add chat"
git switch -q -c feature/chat main~1
git cherry-pick main
git branch -f main main~1
git log --oneline --graph --all -4
```

```text
 1 file changed, 1 insertion(+)
 create mode 100644 chat.txt
* 8307d78 (HEAD -> feature/chat) Add chat
* 7fe549c (main) Lower price
* f2188ca More new UI
* d84c7a1 Fix wrong price
```

`git branch -f` moves `main` back by one. Check with `git log main` first that the last commit is really the one you copied.

## Cherry-pick, merge or rebase?

| | Takes | Use it for |
|---|---|---|
| **merge** | The whole branch | Finished features |
| **rebase** | All commits of your branch, moved | Refreshing your own branch |
| **cherry-pick** | The commits you choose, copied | Backports, rescue |

## Common mistakes

- Moving features between branches by cherry-pick every week. The same change then exists under many hashes and conflicts later. Merge instead.
- Picking a fix without the earlier commit it depends on. It applies, but the code doesn't work. Run the tests.
- Fixing only the release branch and forgetting `main`: the bug comes back in the next version. Fix `main` first, then cherry-pick.

---

← [Git squash](08-git-squash.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git fork](10-git-fork.md) →

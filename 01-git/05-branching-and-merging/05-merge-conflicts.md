# Merge conflicts, step by step

> Part of **Branching and merging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## When does a conflict happen?

Git merges most changes alone. It stops and asks you only when it **can't know** which version is right:

- Both branches changed the **same lines** (or lines right next to each other).
- One branch **changed** a file, the other **deleted** it.
- Both added a file with the **same name** and different content.

A conflict is not an error and nothing is broken. Git did everything it could and waits for your decision.

## Make one

```bash
git init -q shop && cd shop
printf 'name: Shop\ncurrency: INR\ndelivery: 50\n' > config.txt
git add . && git commit -qm "Add config"

git switch -q -c feature/free-delivery
printf 'name: Shop\ncurrency: INR\ndelivery: 0\n' > config.txt
git commit -qam "Make delivery free"

git switch -q main
printf 'name: Shop\ncurrency: INR\ndelivery: 80\n' > config.txt
git commit -qam "Raise delivery price"

git merge feature/free-delivery || true
```

```text
Auto-merging config.txt
CONFLICT (content): Merge conflict in config.txt
Automatic merge failed; fix conflicts and then commit the result.
```

## Step 1: see what is wrong

```bash
git status
```

```text
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   config.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

Only the files under "Unmerged paths" need you. Files that merged cleanly are already staged.

## Step 2: read the markers

```bash
cat config.txt
```

```text
name: Shop
currency: INR
<<<<<<< HEAD
delivery: 80
=======
delivery: 0
>>>>>>> feature/free-delivery
```

| Part | Meaning |
|---|---|
| `<<<<<<< HEAD` to `=======` | **Ours**: the branch you are on (`main`) |
| `=======` to `>>>>>>> …` | **Theirs**: the branch you merge in |

You see two results, but not what it was **before**. The `zdiff3` style adds the original in the middle, and it makes decisions much easier:

```bash
git config --global merge.conflictStyle zdiff3
git checkout --conflict=zdiff3 config.txt
cat config.txt
```

```text
Recreated 1 merge conflict
name: Shop
currency: INR
<<<<<<< ours
delivery: 80
||||||| base
delivery: 50
=======
delivery: 0
>>>>>>> theirs
```

Now it is clear: it was 50, we raised it to 80, they made it 0. (`git checkout --conflict` writes the markers again. It **drops any fixing you did** in that file.)

Ask *why* each side changed it:

```bash
git log --merge --oneline --left-right
```

```text
< 180796d (HEAD -> main) Raise delivery price
> 06a1667 (feature/free-delivery) Make delivery free
```

`<` is a commit from our side, `>` from theirs. If you don't know the answer, **ask the author**. Guessing is how bugs are made.

## Step 3: edit the file

Delete all three kinds of markers and leave the text you want. It can be ours, theirs, both, or something new:

```bash
printf 'name: Shop\ncurrency: INR\ndelivery: 80\nfree_delivery_from: 500\n' > config.txt
```

To take one side for the whole file:

| Command | Takes |
|---|---|
| `git restore --ours config.txt` | The current branch's version |
| `git restore --theirs config.txt` | The other branch's version |

Editors help too: VS Code shows "Accept Current / Incoming / Both" above each conflict and has a merge editor. `git mergetool` opens the tool you configured.

## Step 4: check, stage, commit

```bash
git diff --check
grep -rnE '^(<<<<<<<|>>>>>>>)' . --exclude-dir=.git || echo "no markers left"
git add config.txt
git status
git commit -m "Merge feature/free-delivery: free above 500"
git log --oneline --graph
```

```text
no markers left
On branch main
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
	modified:   config.txt

[main ee209c9] Merge feature/free-delivery: free above 500
*   ee209c9 (HEAD -> main) Merge feature/free-delivery: free above 500
|\
| * 06a1667 (feature/free-delivery) Make delivery free
* | 180796d Raise delivery price
|/
* 43d057d Add config
```

`git add` here means "this file is solved". Git does **not** check that you removed the markers, so do it yourself. Then **run the tests**: a merge without conflicts can still be wrong, for example when one branch renames a function and the other adds a new call to the old name.

`git merge --continue` does the same as `git commit` at this point.

## Way out: abort

Not sure? Go back to the moment before the merge:

```bash
git switch -q -c other HEAD~1
echo 'name: Mega Shop' > config.txt && git commit -qam "Shorter config"
git merge main || true
git merge --abort
git status -sb
```

```text
Auto-merging config.txt
CONFLICT (content): Merge conflict in config.txt
Automatic merge failed; fix conflicts and then commit the result.
## other
```

Everything is as it was. Commit or stash your own changes **before** a merge, because abort can't always rebuild them.

## Changed here, deleted there

There are no markers in this case. You decide if the file lives:

```bash
git switch -q main
echo "old notes" > notes.txt && git add . && git commit -qm "Add notes"
git switch -q -c cleanup
git rm -q notes.txt && git commit -qm "Remove notes"
git switch -q main
echo "more notes" >> notes.txt && git commit -qam "Extend notes"
git merge cleanup || true
git status -s
```

```text
CONFLICT (modify/delete): notes.txt deleted in cleanup and modified in HEAD.  Version HEAD of notes.txt left in tree.
Automatic merge failed; fix conflicts and then commit the result.
UD notes.txt
```

`UD` = updated by us, deleted by them. Keep it with `git add notes.txt`, or delete it with `git rm notes.txt`, then commit:

```bash
git rm -q notes.txt
git commit -qm "Merge cleanup: notes are gone"
```

## Solve the same conflict only once

**rerere** ("reuse recorded resolution") remembers how you solved a conflict and does it again next time. Very useful with long branches and rebase:

```bash
git config --global rerere.enabled true
```

It still leaves the file unstaged, so you can check it before `git add`.

## Conflicts during rebase and cherry-pick

The steps are the same, but the last command differs, and in a **rebase "ours" and "theirs" are swapped**: "ours" is the branch you rebase onto, "theirs" is **your own** commit. See [Git rebase](07-git-rebase.md).

| During | Finish | Give up |
|---|---|---|
| merge | `git merge --continue` | `git merge --abort` |
| rebase | `git rebase --continue` | `git rebase --abort` |
| cherry-pick | `git cherry-pick --continue` | `git cherry-pick --abort` |
| revert | `git revert --continue` | `git revert --abort` |

## Conflicts in generated files

Don't solve `package-lock.json` by hand. Fix `package.json`, take one side of the lock file, and run `npm install` to make it again. The same idea works for other lock files.

## Fewer conflicts

- Keep branches **small and short**: days, not months.
- Bring `main` into your branch often.
- Don't mix a reformat of the whole file with a real change.
- Use one formatter (Prettier, google-java-format) for the whole team.
- Tell each other when two people work in the same file.

## Common mistakes

- Committing the `<<<<<<<` markers.
- Choosing "ours" for the whole file and silently deleting a colleague's work.
- Panicking and cloning again. `git merge --abort` is enough.

---

← [Git merge](04-git-merge.md) | [Section overview](README.md) · [Quick view](notes.md) | [Merge strategies](06-merge-strategies.md) →

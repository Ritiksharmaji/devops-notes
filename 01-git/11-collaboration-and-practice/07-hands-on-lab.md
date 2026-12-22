# Hands-on lab: one feature, two people (my addition)

> Part of **Collaboration and practice** (GeeksforGeeks Git tutorial). Notes are in my own words.

**Time:** about one hour. **You need:** Git and a terminal. No account, no internet.

You play two developers, **Asha** and **Ravi**, with a server on your own disk. Best: open two terminals, one for each. You will go through everything a real team does: branches, a review, a conflict, a hotfix, a release, a mistake, and a rescue.

```text
lab/
  server.git     the "GitHub": a bare repository
  asha/          Asha's computer
  ravi/          Ravi's computer
```

Type the commands yourself, and **guess the output before you press Enter**. That is where the learning is.

| Part | Minutes | You practise |
|---|---|---|
| 1. Server and clones | 5 | bare repository, clone, identity |
| 2. First commit, protect main | 8 | push, hook |
| 3. A feature branch | 10 | branch, commits, pull request view |
| 4. Review and clean up | 10 | fixup, autosquash, force-with-lease |
| 5. A conflict | 10 | rebase, solving |
| 6. Release and hotfix | 7 | tag, cherry-pick |
| 7. Find and undo a bug | 5 | bisect, revert |
| 8. Rescue and clean up | 5 | reflog, prune |

## Part 1: server and clones

```bash
mkdir lab && cd lab
git init -q --bare server.git
git clone -q server.git asha 2>/dev/null
git clone -q server.git ravi 2>/dev/null
git -C asha config user.name "Asha Verma"
git -C asha config user.email asha@example.com
git -C ravi config user.name "Ravi Nair"
git -C ravi config user.email ravi@example.com
git -C asha remote -v
git -C ravi config user.name
```

```text
origin	/home/asha/work/lab/server.git (fetch)
origin	/home/asha/work/lab/server.git (push)
Ravi Nair
```

`git -C folder` runs a command in another folder. The names are set only for these two clones, so your real settings stay as they are.

## Part 2: first commit, then protect main

**Asha** starts the project, a small shell script that calculates a price:

```bash
cd asha
cat > price.sh <<'EOF'
#!/bin/sh
# usage: price.sh <price> <quantity>
price=$1
qty=$2
echo $((price * qty))
EOF
echo "# Price tool" > README.md
printf '*.log\n.env\n' > .gitignore
sh price.sh 100 3
git add . && git commit -qm "Add price tool"
git push -u origin main
```

```text
300
To /home/asha/work/lab/server.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

From now on nobody may commit directly to `main`. The server gets a rule:

```bash
cat > ../server.git/hooks/update <<'EOF'
#!/bin/sh
[ "$1" = "refs/heads/main" ] || exit 0
if [ -n "$(git rev-list --first-parent --no-merges "$2..$3")" ]; then
  echo "main is protected: please use a branch"
  exit 1
fi
EOF
chmod +x ../server.git/hooks/update
```

**Ravi** gets the project and tries it:

```bash
cd ../ravi
git pull -q
echo "test" >> README.md && git commit -qam "Direct commit"
git push || true
git reset -q --hard origin/main
```

```text
remote: main is protected: please use a branch
remote: error: hook declined to update refs/heads/main
To /home/asha/work/lab/server.git
 ! [remote rejected] main -> main (hook declined)
error: failed to push some refs to '/home/asha/work/lab/server.git'
```

**Check:** why was `reset --hard` fine here?

<details><summary>Answer</summary>

The commit was only a test, it was never on the server, and Ravi had no other changes. With real work he would make a branch first.

</details>

## Part 3: Asha builds a feature

The task: a discount as a third argument.

```bash
cd ../asha
git switch -c feature/discount
cat > price.sh <<'EOF'
#!/bin/sh
# usage: price.sh <price> <quantity> [discount in percent]
price=$1
qty=$2
discount=${3:-0}
echo $((price * qty * (100 - discount) / 100))
EOF
sh price.sh 100 3 10
git commit -qam "Add discount in percent"
echo "Example: sh price.sh 100 3 10" >> README.md
git commit -qam "Document the discount"
git push -q -u origin feature/discount
git log --oneline --graph --all
```

```text
Switched to a new branch 'feature/discount'
270
* cc98b6a (HEAD -> feature/discount, origin/feature/discount) Document the discount
* 05e9853 Add discount in percent
* f8e0d74 (origin/main, main) Add price tool
```

(Try `git add -p` instead of `-a` for one of the commits. It asks you about every part of the change.)

This is the "pull request":

```bash
git log --oneline main..HEAD
git diff main...HEAD -- price.sh
```

```text
cc98b6a (HEAD -> feature/discount, origin/feature/discount) Document the discount
05e9853 Add discount in percent
diff --git a/price.sh b/price.sh
index 9aa9578..996dbd3 100644
--- a/price.sh
+++ b/price.sh
@@ -1,5 +1,6 @@
 #!/bin/sh
-# usage: price.sh <price> <quantity>
+# usage: price.sh <price> <quantity> [discount in percent]
 price=$1
 qty=$2
-echo $((price * qty))
+discount=${3:-0}
+echo $((price * qty * (100 - discount) / 100))
```

## Part 4: review and clean up

**Ravi** looks at the branch on his computer. A worktree keeps his own folder as it is:

```bash
cd ../ravi
git fetch -q
git worktree add -q --detach ../review origin/feature/discount
sh ../review/price.sh 100 3 150
git worktree remove ../review
```

```text
-150
```

A discount of 150% gives a **negative price**. Ravi writes: "Please refuse values over 100."

**Asha** fixes it. The change belongs to her first commit, so she makes a fixup:

```bash
cd ../asha
cat > price.sh <<'EOF'
#!/bin/sh
# usage: price.sh <price> <quantity> [discount in percent]
price=$1
qty=$2
discount=${3:-0}
if [ "$discount" -gt 100 ]; then echo "discount too high" >&2; exit 1; fi
echo $((price * qty * (100 - discount) / 100))
EOF
sh price.sh 100 3 150 || echo "refused"
git commit -qa --fixup HEAD~1
git log --oneline main..
GIT_SEQUENCE_EDITOR=true git rebase -q -i --autosquash main
git log --oneline main..
```

```text
discount too high
refused
c14d41e (HEAD -> feature/discount) fixup! Add discount in percent
cc98b6a (origin/feature/discount) Document the discount
05e9853 Add discount in percent
53eacce (HEAD -> feature/discount) Document the discount
7cce380 Add discount in percent
```

Three commits are two again. History was rewritten, so a normal push fails:

```bash
git push 2>&1 | grep '! .rejected' || true
git push --force-with-lease 2>&1 | tail -1
```

```text
 ! [rejected]        feature/discount -> feature/discount (non-fast-forward)
 + cc98b6a...53eacce feature/discount -> feature/discount (forced update)
```

Ravi says yes. Asha merges with a merge commit, which the server accepts, and cleans up:

```bash
git switch -q main
git merge --no-ff feature/discount -m "Merge feature/discount"
git push -q
git push -q origin --delete feature/discount
git branch -d feature/discount
git log --oneline --graph
```

```text
Merge made by the 'ort' strategy.
 README.md | 1 +
 price.sh  | 6 ++++--
 2 files changed, 5 insertions(+), 2 deletions(-)
Deleted branch feature/discount (was 53eacce).
*   1d61be4 (HEAD -> main, origin/main) Merge feature/discount
|\
| * 53eacce Document the discount
| * 7cce380 Add discount in percent
|/
* f8e0d74 Add price tool
```

## Part 5: a conflict

Before the merge, **Ravi** had started his own feature: a currency. His `main` is still old:

```bash
cd ../ravi
git switch -q -c feature/currency
cat > price.sh <<'EOF'
#!/bin/sh
# usage: price.sh <price> <quantity>
price=$1
qty=$2
echo "$((price * qty)) INR"
EOF
git commit -qam "Show the currency"
git fetch -q
git log --oneline --graph --all
```

```text
* 20fd616 (HEAD -> feature/currency) Show the currency
| * 1d61be4 (origin/main, origin/HEAD) Merge feature/discount
|/|
| * 53eacce Document the discount
| * 7cce380 Add discount in percent
|/
| * cc98b6a (origin/feature/discount) Document the discount
| * 05e9853 Add discount in percent
|/
* f8e0d74 (main) Add price tool
```

`origin/feature/discount` still shows Asha's old commits: it is deleted on the server, but Ravi has not pruned yet.

He puts his work on the new `main`:

```bash
git rebase origin/main 2>&1 | grep CONFLICT || true
git diff
```

```text
CONFLICT (content): Merge conflict in price.sh
diff --cc price.sh
index 8ec85c9,db28478..0000000
--- a/price.sh
+++ b/price.sh
@@@ -1,7 -1,5 +1,11 @@@
  #!/bin/sh
 -# usage: price.sh <price> <quantity>
 +# usage: price.sh <price> <quantity> [discount in percent]
  price=$1
  qty=$2
++<<<<<<< HEAD
 +discount=${3:-0}
 +if [ "$discount" -gt 100 ]; then echo "discount too high" >&2; exit 1; fi
 +echo $((price * qty * (100 - discount) / 100))
++=======
+ echo "$((price * qty)) INR"
++>>>>>>> 20fd616 (Show the currency)
```

Remember: in a rebase, `HEAD` is **main** (Asha's version), and the lower part is **Ravi's** commit. The right answer needs **both**: discount and currency.

```bash
cat > price.sh <<'EOF'
#!/bin/sh
# usage: price.sh <price> <quantity> [discount in percent]
price=$1
qty=$2
discount=${3:-0}
if [ "$discount" -gt 100 ]; then echo "discount too high" >&2; exit 1; fi
echo "$((price * qty * (100 - discount) / 100)) INR"
EOF
sh price.sh 100 3 10
git add price.sh
git rebase --continue 2>&1 | tail -1
git diff origin/main --stat
```

```text
270 INR
Successfully rebased and updated refs/heads/feature/currency.
 price.sh | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

**Test first, then `git add`.** Now push, merge and clean up:

```bash
git push -q -u origin feature/currency
git switch -q main && git pull -q --ff-only
git merge -q --no-ff feature/currency -m "Merge feature/currency"
git push -q
git push -q origin --delete feature/currency
git branch -d feature/currency
git log --oneline --graph --first-parent
```

```text
Deleted branch feature/currency (was 578abdf).
* 89b43fe (HEAD -> main, origin/main, origin/HEAD) Merge feature/currency
* 1d61be4 Merge feature/discount
* f8e0d74 Add price tool
```

`--first-parent` shows one line per feature.

## Part 6: release and hotfix

**Asha** releases version 1.0, and work goes on:

```bash
cd ../asha
git pull -q --prune
git tag -a v1.0 -m "Discount and currency"
git push -q origin v1.0

git switch -q -c feature/help
awk '/^price=/ {print "if [ $# -lt 1 ]; then echo \"usage: price.sh price qty\"; exit 1; fi"} {print}' price.sh > new.sh && mv new.sh price.sh
sh price.sh || true
printf 'Prices are in INR.\n' >> README.md
git commit -qam "Show help without arguments"
git switch -q main
git merge -q --no-ff feature/help -m "Merge feature/help"
git push -q && git branch -q -d feature/help
git describe --tags
```

```text
usage: price.sh price qty
v1.0-2-gb3e15b9
```

A customer with v1.0 reports: "The README has no license." The fix goes to `main` first, then **only the fix** to the release:

```bash
git switch -q -c fix/license
echo "MIT License" > LICENSE && git add . && git commit -qm "Add the license"
git switch -q main && git merge -q --no-ff fix/license -m "Merge fix/license"
git push -q

git switch -q -c release/1.0 v1.0
git cherry-pick -x fix/license
git tag -a v1.0.1 -m "Add license"
git push -q origin release/1.0 v1.0.1
git log --oneline -3
git branch -q -D fix/license
```

```text
[release/1.0 b7e65ae] Add the license
 Date: Tue Dec 22 21:46:56 2026 +0530
 1 file changed, 1 insertion(+)
 create mode 100644 LICENSE
b7e65ae (HEAD -> release/1.0, tag: v1.0.1, origin/release/1.0) Add the license
89b43fe (tag: v1.0) Merge feature/currency
578abdf Show the currency
```

**Check:** is the help text in v1.0.1? Find out without switching:

```bash
git show v1.0.1:price.sh | grep usage: 
```

```text
# usage: price.sh <price> <quantity> [discount in percent]
```

Only the comment from the start of the file. The new help line is not there. Good.

## Part 7: find and undo a bug

**Ravi** merges a "small clean-up" that breaks the discount, and then more work follows:

```bash
cd ../ravi
git switch -q main && git pull -q
git switch -q -c cleanup
sed -i.bak 's/(100 - discount)/(100 + discount)/' price.sh && rm price.sh.bak
git commit -qam "Clean up the formula"
git switch -q main && git merge -q --no-ff cleanup -m "Merge cleanup"
for i in 1 2 3; do
  git switch -q -c "docs-$i" && echo "Note $i" >> README.md && git commit -qam "Add note $i"
  git switch -q main && git merge -q --no-ff "docs-$i" -m "Merge docs-$i"
done
git push -q
sh price.sh 100 1 10
```

```text
110 INR
```

It should be 90. **Asha** lets Git search. The test stays outside the repository:

```bash
cd ../asha
git switch -q main && git pull -q
cat > ../test.sh <<'EOF'
#!/bin/sh
[ "$(sh price.sh 100 1 10)" = "90 INR" ]
EOF
git bisect start --first-parent HEAD v1.0 > /dev/null
git bisect run sh ../test.sh | grep -A4 "is the first"
BAD=$(git rev-parse refs/bisect/bad)
git bisect reset 2>&1 | tail -1
```

```text
9eada2f1b9662ca7dadcc4b2c37a1e9d41b31d0f is the first 'bad' commit
commit 9eada2f1b9662ca7dadcc4b2c37a1e9d41b31d0f
Merge: 85c5e6e a1bcf9a
Author: Ravi Nair <ravi@example.com>
Date:   Tue Dec 22 21:47:00 2026 +0530
Your branch is up to date with 'origin/main'.
```

With `--first-parent` the answer is the **merge**, so the whole clean-up can be undone at once:

```bash
git switch -q -c fix/discount
git revert --no-edit -m 1 "$BAD" | head -1
sh ../test.sh && echo "test is green"
git switch -q main && git merge -q --no-ff fix/discount -m "Merge fix/discount"
git push -q
```

```text
[fix/discount 505d280] Revert "Merge cleanup"
test is green
```

**Check:** why `revert` and not `reset`?

<details><summary>Answer</summary>

The commits are on the shared `main`. `reset` would need a force push and would delete the notes that came later. `revert` adds a commit and leaves the rest alone.

</details>

## Part 8: rescue and clean up

**Ravi** has an idea, and deletes it by mistake:

```bash
cd ../ravi
git switch -q -c idea
echo "Free delivery above 500" > idea.txt && git add . && git commit -qm "Write down an idea"
git switch -q main
git branch -q -D idea
```

Get it back. Try it alone first!

<details><summary>Hint</summary>

`git reflog` lists where HEAD was. Look for "commit: Write down an idea".

</details>

```bash
git reflog -3
LOST=$(git reflog --grep-reflog="Write down an idea" --format=%h -1)
git branch idea "$LOST"
git log --oneline -1 idea
```

```text
ffca68d (HEAD -> main, origin/main, origin/HEAD) HEAD@{0}: checkout: moving from idea to main
d28dd3a HEAD@{1}: commit: Write down an idea
ffca68d (HEAD -> main, origin/main, origin/HEAD) HEAD@{2}: checkout: moving from main to idea
d28dd3a (idea) Write down an idea
```

Then put both computers in order:

```bash
git pull -q --prune
git branch --merged main --format='%(refname:short)' | grep -vx main | xargs git branch -q -d
git branch -a
git fsck --no-progress --no-dangling && echo "healthy"
git shortlog -sn --no-merges main
```

```text
  idea
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
  remotes/origin/release/1.0
healthy
     6	Asha Verma
     5	Ravi Nair
```

## Finished: can you do this without looking?

- [ ] Set up a server and two clones
- [ ] Explain why the direct push was refused
- [ ] Change an older commit with `--fixup` and `--autosquash`
- [ ] Say when `--force-with-lease` is allowed
- [ ] Solve a rebase conflict, and say which side is "ours"
- [ ] Bring one fix to an old release
- [ ] Find a bad commit with `bisect run`
- [ ] Undo a merge on a shared branch
- [ ] Bring back a deleted branch

**More practice:** do the lab again on GitHub with a real private or public test repository, real pull requests, and a ruleset in place of the hook. Then solve part 5 with `merge` instead of `rebase`, and compare the two graphs.

To delete everything, leave the folder and remove `lab`:

```bash
# no-run  (deletes the lab folder)
cd ../.. && rm -rf lab
```

---

← [Git interview questions (my addition)](06-interview-questions.md) | [Section overview](README.md) · [Quick view](notes.md)

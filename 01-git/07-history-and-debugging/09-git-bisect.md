# Git bisect (my addition)

> Part of **History and debugging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The idea

Something worked last month and is broken today. In between are 200 commits. Which one broke it?

**`git bisect`** finds it with a **binary search**. You name one good and one bad commit. Git checks out the middle one, you test it, and half of the commits are out. 200 commits need about 8 tests, 1000 about 10.

```text
good                    ?                     bad
 1   2   3   4   5   6   7   8   9  10  11  12
                     test: good -> the bug is in 7..12
```

## A project with a bug

Twelve commits. One of them breaks the total:

```bash
git init -q shop && cd shop
for i in $(seq 1 12); do
  if [ "$i" -lt 8 ]; then echo 'echo $(( $1 * $2 ))' > total.sh; else echo 'echo $(( $1 + $2 ))' > total.sh; fi
  echo "change $i" >> notes.txt
  git add . && git commit -qm "Change $i"
done
echo "3 x 4 = $(sh total.sh 3 4)"
git log --oneline | wc -l
```

```text
3 x 4 = 7
      12
```

It should be 12.

## By hand

```bash
git bisect start
git bisect bad
git bisect good HEAD~11
sh total.sh 3 4
```

```text
status: waiting for both 'good' and 'bad' commits
status: waiting for 'good' commit(s), 'bad' commit known
Bisecting: 5 revisions left to test after this (roughly 3 steps)
[3e507f0b925e54aceb02c654084236bbee6f17ce] Change 6
12
```

Git is now on a commit in the middle (detached HEAD). The answer is 12, so it is good. Say so, and Git gives the next one:

```bash
git bisect good
sh total.sh 3 4
```

```text
Bisecting: 2 revisions left to test after this (roughly 2 steps)
[146a6be98a4c7082d4e3839cd40e9f17799fecf4] Change 9
7
```

7 is wrong, so this one is bad. Go on:

```bash
git bisect bad
sh total.sh 3 4
```

```text
Bisecting: 0 revisions left to test after this (roughly 1 step)
[683f26f547983b226aedcdc0f8366f99c60c6f29] Change 8
7
```

```bash
git bisect bad
sh total.sh 3 4
```

```text
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[e9d15d83ef975fd0f6417519cd5a1212197b1f44] Change 7
12
```

12, so the last one is good:

```bash
git bisect good
```

```text
683f26f547983b226aedcdc0f8366f99c60c6f29 is the first 'bad' commit
commit 683f26f547983b226aedcdc0f8366f99c60c6f29
Author: Asha Verma <asha@example.com>
Date:   Tue Dec 22 21:45:58 2026 +0530

    Change 8

 notes.txt | 1 +
 total.sh  | 2 +-
 2 files changed, 2 insertions(+), 1 deletion(-)
```

Commit 8 it is, found in four tests. **Always end with `reset`**, which takes you back to your branch:

```bash
git bisect reset
```

```text
Previous HEAD position was e9d15d8 Change 7
Switched to branch 'main'
```

## Automatic: git bisect run

If a command can tell good from bad, Git does everything alone:

| Exit code | Meaning |
|---|---|
| `0` | Good |
| `1`–`127`, but not 125 | Bad |
| `125` | Can't be tested, **skip** |
| Above 127 | Stop the bisect |

Put the test **outside** the repository (or leave it untracked), so it doesn't change when Git moves between commits:

```bash
cat > ../test.sh <<'EOF'
#!/bin/sh
[ "$(sh total.sh 3 4)" = "12" ]
EOF
chmod +x ../test.sh
git bisect start HEAD HEAD~11
git bisect run ../test.sh | grep -A5 "is the first"
git bisect reset
```

```text
Bisecting: 5 revisions left to test after this (roughly 3 steps)
[3e507f0b925e54aceb02c654084236bbee6f17ce] Change 6
683f26f547983b226aedcdc0f8366f99c60c6f29 is the first 'bad' commit
commit 683f26f547983b226aedcdc0f8366f99c60c6f29
Author: Asha Verma <asha@example.com>
Date:   Tue Dec 22 21:45:58 2026 +0530

    Change 8
Previous HEAD position was e9d15d8 Change 7
Switched to branch 'main'
```

In a real project the command could be `npm test -- cart.test.js`. If each commit must be built first:

```bash
# file: ../check-build.sh
#!/bin/sh
npm ci --silent && npm run build || exit 125
npm test -- cart.test.js
```

`exit 125` skips commits that don't build. Without it, a build error would count as "bad" and lead you to the wrong commit.

## Commands

| Command | Meaning |
|---|---|
| `git bisect start <bad> <good>` | Start with both ends |
| `git bisect good` / `bad` | Judge the current commit |
| `git bisect skip` | Can't test this one |
| `git bisect log` | What you said so far |
| `git bisect replay file` | Do it again from a saved (and corrected) log |
| `git bisect visualize --oneline` | The commits that are left |
| `git bisect start -- src/` | Only commits that touched `src/` |
| `git bisect start --first-parent` | Only the main line: which **merge** broke it? |
| `git bisect reset` | End, go back |

Looking for a commit that **fixed** something? "good" and "bad" sound wrong then. Use `old` and `new`, or your own words: `git bisect start --term-old=broken --term-new=fixed`.

## After you found it

`git show <commit>` shows the change. Often it is small and the cause is clear. Then fix it on a normal branch, and **keep the test**, so that the bug can't come back.

This is also a reason for small commits that all work. If every commit builds and does one thing, bisect points to a few lines. If the found commit has 3,000 lines, you have won little.

## Common mistakes

- Forgetting `git bisect reset` and committing in detached HEAD.
- Saying "good" by mistake. Save `git bisect log > ../log.txt`, delete the wrong line, then `git bisect reset` and `git bisect replay ../log.txt`.
- A "good" commit that you never tested. Test both ends first.
- A flaky test. One wrong answer sends the search to the wrong half.

---

← [Git worktree (my addition)](08-git-worktree.md) | [Section overview](README.md) · [Quick view](notes.md) | [Debugging Git itself](10-debugging-git.md) →

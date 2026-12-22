# Searching for errors with Git

> Part of **History and debugging** (GeeksforGeeks Git tutorial). Notes are in my own words.

A bug report arrives: "The discount is wrong since last week." Git can answer four questions: **Where** is this code? **When** did it change? **Who** changed it, and **why**? And how do I **take it back**?

## Which tool for which question

| Question | Tool |
|---|---|
| Where is this text now? | `git grep text` |
| Where was it in an old version? | `git grep text v1.0` |
| Which commit added or removed this text? | `git log -S"text"` |
| Which commit changed a line that matches? | `git log -G"regex"` |
| Which commit **message** mentions it? | `git log --grep=text` |
| Who changed this line last? | `git blame -L 10,20 file` |
| The full history of these lines? | `git log -L 10,20:file` |
| Which commit broke it? | `git bisect` |

## A project to search in

```bash
git init -q shop && cd shop && mkdir src
printf 'const DISCOUNT = 10;\nfunction price(p) {\n  return p - DISCOUNT;\n}\n' > src/price.js
echo 'console.log("start");' > src/main.js
git add . && git commit -qm "Add price with discount"
printf 'const DISCOUNT = 10;\nfunction price(p) {\n  return p - DISCOUNT * 2;\n}\n' > src/price.js
git commit -qam "Double the discount for the sale"
printf 'function price(p) {\n  return p;\n}\n' > src/price.js
git commit -qam "Clean up price code"
echo '// TODO: remove debug output' >> src/main.js
git commit -qam "Add a note"
git log --oneline
```

```text
cb18f28 (HEAD -> main) Add a note
128cf37 Clean up price code
ce132f6 Double the discount for the sale
88f5d09 Add price with discount
```

## git grep: search the files

It searches only tracked files, so `node_modules` and build output don't disturb you:

```bash
git grep -n price
echo "--- names only"; git grep -l price
echo "--- TODO or FIXME"; git grep -nE "TODO|FIXME"
echo "--- in an old commit"; git grep -n DISCOUNT HEAD~2
```

```text
src/price.js:1:function price(p) {
--- names only
src/price.js
--- TODO or FIXME
src/main.js:2:// TODO: remove debug output
--- in an old commit
HEAD~2:src/price.js:1:const DISCOUNT = 10;
HEAD~2:src/price.js:3:  return p - DISCOUNT * 2;
```

| Option | Meaning |
|---|---|
| `-n` | Line numbers |
| `-i` | Any case |
| `-w` | Whole words |
| `-l` / `-c` | File names / count |
| `-p` | Show the function it is in |
| `-e A --and -e B` | Both on one line |
| `-- '*.js'` | Only these files |

No match gives exit code 1, which is handy in scripts.

## git log -S: when did it appear or disappear?

`DISCOUNT` is gone. Who removed it? Blame can't help, because the line is not there any more:

```bash
git log --oneline -S"DISCOUNT" -- src/price.js
```

```text
128cf37 Clean up price code
88f5d09 Add price with discount
```

`-S` ("pickaxe") lists commits where the **number** of matches changed. The first is the removal, the last one the birth.

But the middle commit, `DISCOUNT * 2`, is not in the list: the word appears as often as before. `-G` finds every commit whose diff has a matching line:

```bash
git log --oneline -G"DISCOUNT" -- src/price.js
```

```text
128cf37 Clean up price code
ce132f6 Double the discount for the sale
88f5d09 Add price with discount
```

| | `-S"text"` | `-G"regex"` |
|---|---|---|
| Matches | Count of the text changed | A changed line matches |
| Finds moved lines inside a file | No | Yes |
| Input | Plain text (`--pickaxe-regex` for regex) | Regular expression |
| Best for | "Who added or removed this?" | "Who touched this?" |

Add `-p` to see the change, `--all` to search every branch:

```bash
git log -1 -p --format="%h %an: %s" -S"DISCOUNT" -- src/price.js | grep -E '^[0-9a-f]{7} |^[-+] *(const|return)'
```

```text
128cf37 Asha Verma: Clean up price code
-const DISCOUNT = 10;
-  return p - DISCOUNT * 2;
+  return p;
```

## Find a deleted file

```bash
git rm -q src/main.js && git commit -qm "Remove main"
git log --oneline --diff-filter=D --name-only
```

```text
6253b49 (HEAD -> main) Remove main
src/main.js
```

Bring it back from the commit **before** the deletion:

```bash
C=$(git log -1 --format=%h --diff-filter=D -- src/main.js)
git restore --source="$C^" src/main.js
ls src
```

```text
main.js
price.js
```

`--diff-filter` letters: `A` added, `D` deleted, `M` modified, `R` renamed.

## A way of working

1. **Repeat the bug.** Write a small test if you can.
2. `git grep` for the error text or the name.
3. `git blame -w` on the lines, then `git show` the commit.
4. Nothing there? `git log -S` for things that are missing.
5. No idea where? `git bisect run` with the test.
6. Fix it. If the bad commit stands alone, `git revert <commit>` is the fastest safe way.

## Error messages from Git, and where to go

| Message or problem | What to do |
|---|---|
| Wrong file staged | `git restore --staged file` |
| Forgot a file, or a typo in the last message | `git commit --amend` (before push) |
| Pushed a bad commit | `git revert <commit>` |
| Committed a **password** | **Change the password first**, then clean the history with `git filter-repo` |
| Deleted a branch | `git branch name <hash>` from the reflog |
| `not a git repository` | Wrong folder: `git rev-parse --show-toplevel` |
| `pathspec 'x' did not match` | Typing mistake, or the branch isn't fetched yet |
| `refusing to merge unrelated histories` | Two repositories with separate starts. Check the remote address first |
| `index.lock: File exists` | Another Git is running. If not, delete the lock file |
| `failed to push … non-fast-forward` | `git pull --rebase`, then push |

Fixes in detail: [Changes and undo](../06-changes-and-undo/README.md) and [Advanced usage and fixes](../09-advanced-usage-and-fixes/README.md).

**Prevent errors:** a `pre-commit` hook can run the linter, and `git diff --check` finds spaces at line ends and forgotten conflict markers. See hooks in [Advanced commands](../08-advanced-commands/README.md).

## Common mistakes

- `--grep` for code. It searches messages.
- Searching only the current branch. Add `--all`.
- Forgetting quotes around text with spaces or special characters: `-S"p - DISCOUNT"`.

---

← [Debugging Git itself](10-debugging-git.md) | [Section overview](README.md) · [Quick view](notes.md)

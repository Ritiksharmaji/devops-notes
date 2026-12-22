# Git blame

> Part of **History and debugging** (GeeksforGeeks Git tutorial). Notes are in my own words.

`git blame <file>` shows for **every line** which commit changed it last, who did it, and when. The name sounds bad, but the real question is not "who is guilty?" but "**why** is this line here?"

```bash
git init -q shop && cd shop
cat > cart.js <<'EOF'
function total(items) {
  let sum = 0;
  for (const i of items) sum += i.price;
  return sum;
}
EOF
git add . && git commit -qm "Add cart total"
sed -i.bak 's/sum += i.price/sum += i.price * i.qty/' cart.js && rm cart.js.bak
git commit -qam "Fix: count the quantity too" --author="Ravi Nair <ravi@example.com>"
git blame cart.js
```

```text
^3c6287f (Asha Verma 2026-12-22 21:45:47 +0530 1) function total(items) {
^3c6287f (Asha Verma 2026-12-22 21:45:47 +0530 2)   let sum = 0;
0b28d17e (Ravi Nair  2026-12-22 21:45:47 +0530 3)   for (const i of items) sum += i.price * i.qty;
^3c6287f (Asha Verma 2026-12-22 21:45:47 +0530 4)   return sum;
^3c6287f (Asha Verma 2026-12-22 21:45:47 +0530 5) }
```

| Part | Meaning |
|---|---|
| `^…` hash | A `^` marks the first commit of the repository (a "boundary") |
| Name and date | Author and author date |
| Number | The line number today |

Now go from the line to the reason:

```bash
git show -s --format='%h %an%n%s' "$(git blame -s -L3,3 cart.js | cut -d' ' -f1)"
```

```text
0b28d17 Ravi Nair
Fix: count the quantity too
```

This step, `blame` and then `show`, is the whole point. A good commit message or a linked pull request answers the question.

## Options

| Option | Meaning |
|---|---|
| `-L 10,20` | Only these lines |
| `-L 10,+5` | Five lines from line 10 |
| `-L :total` | Only the function `total` |
| `-w` | Ignore changes in spaces |
| `-M` | Find lines **moved** inside the file |
| `-C` | Also lines copied from other files changed in the same commit (`-C -C -C`: from any commit) |
| `-s` | Hide name and date |
| `-e` | Show the email |
| `--date=short` | Shorter date |
| `git blame v1.0 -- cart.js` | Blame an old version |

```bash
git blame -L :total --date=short cart.js | head -3
```

```text
^3c6287f (Asha Verma 2026-12-22 1) function total(items) {
^3c6287f (Asha Verma 2026-12-22 2)   let sum = 0;
0b28d17e (Ravi Nair  2026-12-22 3)   for (const i of items) sum += i.price * i.qty;
```

## When a reformat hides the truth

Someone ran a formatter. Now every line belongs to that commit:

```bash
sed -i.bak 's/^  /    /' cart.js && rm cart.js.bak
git commit -qam "Format: 4 spaces" --author="Format Bot <bot@example.com>"
echo "--- normal"; git blame -s -L3,3 cart.js; git blame -L2,3 --date=short cart.js
echo "--- with -w"; git blame -w -L2,3 --date=short cart.js
```

```text
--- normal
d2469de 3)     for (const i of items) sum += i.price * i.qty;
d2469de (Format Bot 2026-12-22 2)     let sum = 0;
d2469de (Format Bot 2026-12-22 3)     for (const i of items) sum += i.price * i.qty;
--- with -w
^3c6287f (Asha Verma 2026-12-22 2)     let sum = 0;
0b28d17e (Ravi Nair  2026-12-22 3)     for (const i of items) sum += i.price * i.qty;
```

`-w` looks through changes in spaces. For bigger reformats, put the commit in an ignore file and share it with the team:

```bash
git rev-parse HEAD > .git-blame-ignore-revs
git config blame.ignoreRevsFile .git-blame-ignore-revs
git blame -L3,3 --date=short cart.js
```

```text
0b28d17 (Ravi Nair 2026-12-22 3)     for (const i of items) sum += i.price * i.qty;
```

GitHub reads a file with exactly this name automatically. Commit it, so everyone has it. In local Git each person must set the config once. Use full hashes in the file.

## Go further back

Blame shows only the **last** change. To see the one before, blame the parent:

```bash
C=$(git blame -s -w -L3,3 cart.js | cut -d' ' -f1 | tr -d '^')
git blame -L3,3 --date=short "$C^" -- cart.js
```

```text
^3c6287f (Asha Verma 2026-12-22 3)   for (const i of items) sum += i.price;
```

Or see the complete story of some lines:

```bash
git log --format='%h %an: %s' -s -L3,3:cart.js
```

```text
d2469de Format Bot: Format: 4 spaces
0b28d17 Ravi Nair: Fix: count the quantity too
3c6287f Asha Verma: Add cart total
```

## What blame can't show

**Deleted lines.** They are not in the file, so they have no blame. Use `git log -S"the text" -- cart.js` to find the commit that removed them (see [Searching for errors](11-searching-for-errors.md)).

## In your tools

- **GitHub:** open a file and click **Blame**. A button next to each block goes to the version before that change.
- **VS Code:** blame can be shown in the status bar or in the editor (`git.blame.editorDecoration.enabled`). The GitLens extension does more.
- **IntelliJ IDEA:** right-click the line numbers, **Annotate with Git Blame**.

## Common mistakes

- Blaming the person. The last one to touch a line may only have moved it.
- Stopping at a commit called "Format" or "Move files". Use `-w`, `-M`, `-C`.
- Mixing a reformat with a real change in one commit. It makes blame useless for everyone.

---

← [Recovering lost commits](05-recovering-lost-commits.md) | [Section overview](README.md) · [Quick view](notes.md) | [The working tree and the index in depth](07-working-tree-and-index.md) →

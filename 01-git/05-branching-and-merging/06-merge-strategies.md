# Merge strategies

> Part of **Branching and merging** (GeeksforGeeks Git tutorial). Notes are in my own words.

A **merge strategy** is the method Git uses to combine branches. Git picks a good one by itself, so you rarely type it. But the names come up in interviews, and `ours` and `-X theirs` are easy to confuse.

## The list

| Strategy | Used for | How to call it |
|---|---|---|
| **fast-forward** | No merge needed; the pointer moves | Automatic (not a real strategy) |
| **ort** | Two branches. **Default since Git 2.34** | `-s ort` |
| **recursive** | The older default. Now only another name for `ort` | `-s recursive` |
| **resolve** | Two branches, simple three-way merge without rename detection | `-s resolve` |
| **octopus** | **More than two** branches at once, without conflicts | Automatic with several names |
| **ours** | Record a merge but **ignore the other side** | `-s ours` |
| **subtree** | The other project lives in a sub-folder | `-s subtree` |

"ort" stands for *Ostensibly Recursive's Twin*. It does the same job as `recursive`, but faster and with better rename handling. If two branches have more than one common ancestor, it first merges those ancestors into one virtual base.

**Squash** is often listed as a strategy. It is really an option of `git merge` and a button on GitHub: see [Git squash](08-git-squash.md).

## ort finds renames

One branch renames a file, the other edits it. The edit lands in the renamed file:

```bash
git init -q shop && cd shop
printf 'line 1\nline 2\nline 3\nline 4\n' > readme.txt
git add . && git commit -qm "Start"
git switch -q -c rename
git mv readme.txt guide.txt && git commit -qm "Rename readme to guide"
git switch -q main
echo "line 5" >> readme.txt && git commit -qam "Add line 5"
git merge rename -m "Merge rename"
ls && tail -1 guide.txt
```

```text
Merge made by the 'ort' strategy.
 readme.txt => guide.txt | 0
 1 file changed, 0 insertions(+), 0 deletions(-)
 rename readme.txt => guide.txt (100%)
guide.txt
line 5
```

## Octopus: many branches at once

```bash
for n in css js docs; do
  git switch -q -c "add-$n" main
  echo "$n" > "$n.txt" && git add . && git commit -qm "Add $n"
done
git switch -q main
git merge add-css add-js add-docs -m "Merge three small branches"
git log --oneline --graph -4
```

```text
Fast-forwarding to: add-css
Trying simple merge with add-js
Trying simple merge with add-docs
Merge made by the 'octopus' strategy.
 css.txt  | 1 +
 docs.txt | 1 +
 js.txt   | 1 +
 3 files changed, 3 insertions(+)
 create mode 100644 css.txt
 create mode 100644 docs.txt
 create mode 100644 js.txt
*-.   9669efb (HEAD -> main) Merge three small branches
|\ \
| | * a3fd02b (add-docs) Add docs
| * | 616722a (add-js) Add js
| |/
* / 672d8a2 (add-css) Add css
|/
```

One merge commit with four parents. It is only for simple cases: if there is a conflict that needs you, octopus refuses. Merge the branches one by one then.

## -X ours is not -s ours

This is the important part.

| | `-X ours` (an **option** of ort) | `-s ours` (a **strategy**) |
|---|---|---|
| Changes without conflict | **Both** sides are merged | Other side is **thrown away** |
| Conflicting parts | Our version wins | Our version (everything is ours) |
| Use | "In doubt, mine" | "This branch is finished; mark it merged, take nothing" |

```bash
echo "color: blue" > theme.txt && git add . && git commit -qm "Add theme"
git switch -q -c red
echo "color: red" > theme.txt
echo "new page" > page.txt
git add . && git commit -qm "Red theme and a new page"
git switch -q main
echo "color: green" > theme.txt && git commit -qam "Green theme"

git switch -q -c try-X main
git merge -q -X ours red -m "Merge with -X ours"
echo "-X ours:"; cat theme.txt; ls page.txt

git switch -q -c try-s main
git merge -q -s ours red -m "Merge with -s ours"
echo "-s ours:"; cat theme.txt; ls page.txt || true
```

```text
Auto-merging theme.txt
-X ours:
color: green
page.txt
-s ours:
color: green
ls: page.txt: No such file or directory
```

With `-X ours` the new page arrived. With `-s ours` it did not, yet Git now believes `red` is merged and will never offer that page again.

`-X theirs` exists too: the other side wins in conflicts. `-s theirs` does **not** exist.

## Useful -X options

| Option | Effect |
|---|---|
| `-X ours` / `-X theirs` | Choose a side in conflicts only |
| `-X ignore-space-change` | Don't conflict because of spaces |
| `-X find-renames=70%` | How similar files must be to count as a rename |

`-X ours` hides conflicts from you. It is fine for generated files, risky for code.

## Common mistakes

- Using `-s ours` when you meant `-X ours`. You lose the other branch's work without any message.
- Saying in an interview that `recursive` is the default. It was; now it is `ort`.
- Forcing a side instead of asking the other developer.

---

← [Merge conflicts, step by step](05-merge-conflicts.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git rebase](07-git-rebase.md) →

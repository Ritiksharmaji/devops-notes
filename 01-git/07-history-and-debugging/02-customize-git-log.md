# Customizing the output of git log

> Part of **History and debugging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Ready-made formats

```bash
git init -q shop && cd shop
echo "a" > a.txt && git add . && git commit -qm "Add home page" -m "First page of the shop.
Only static text for now."
echo "b" > b.txt && git add . && git commit -qm "Add cart"
git tag v1.0
for f in short full fuller; do echo "=== $f"; git log -1 --format=$f; done
```

```text
=== short
commit 063e84dfdbe8ddb5d0d2240fe173ea53e60daa59 (HEAD -> main, tag: v1.0)
Author: Asha Verma <asha@example.com>

    Add cart
=== full
commit 063e84dfdbe8ddb5d0d2240fe173ea53e60daa59 (HEAD -> main, tag: v1.0)
Author: Asha Verma <asha@example.com>
Commit: Asha Verma <asha@example.com>

    Add cart
=== fuller
commit 063e84dfdbe8ddb5d0d2240fe173ea53e60daa59 (HEAD -> main, tag: v1.0)
Author:     Asha Verma <asha@example.com>
AuthorDate: Tue Dec 22 21:45:36 2026 +0530
Commit:     Asha Verma <asha@example.com>
CommitDate: Tue Dec 22 21:45:36 2026 +0530

    Add cart
```

| Format | Shows |
|---|---|
| `oneline` | Hash and title (`--oneline` also shortens the hash) |
| `short` | Author and title |
| `medium` | The default: author, date, message |
| `full` | Author **and** committer |
| `fuller` | The same with both dates |

**Author** is the person who wrote the change. **Committer** is the one who created this commit. They differ after a rebase, a cherry-pick, or a merge made on GitHub.

## Your own format

`--format="…"` (or `--pretty=format:"…"`) takes text with `%` codes:

```bash
git log --format="%h | %an | %as | %s"
```

```text
063e84d | Asha Verma | 2026-12-22 | Add cart
9f7352e | Asha Verma | 2026-12-22 | Add home page
```

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| `%h` / `%H` | Short / full hash | `%s` | Title |
| `%p` | Parent hashes | `%b` | Body |
| `%an` / `%ae` | Author name / email | `%B` | Title and body |
| `%cn` / `%ce` | Committer name / email | `%d` | Branches and tags, in brackets |
| `%as` | Author date, `2026-12-22` | `%D` | The same without brackets |
| `%ar` | "3 days ago" | `%n` | New line |
| `%ad` | Date in the `--date` style | `%x09` | Tab |

Small difference: `--format="…"` ends every line with a newline. `--pretty=format:"…"` puts newlines only **between** commits, so the last one is missing. That matters in scripts that read line by line.

## Colours and columns

`%C(yellow)` starts a colour and `%C(reset)` ends it. `%<(12)` makes the next field 12 wide, and `%<(12,trunc)` also cuts longer text:

```bash
git log --format="%C(yellow)%h%C(reset) %<(10)%an %<(14,trunc)%s %C(green)%as%C(reset)"
```

```text
063e84d Asha Verma Add cart       2026-12-22
9f7352e Asha Verma Add home page  2026-12-22
```

Git colours only a terminal, so there are no colour codes when you write to a file. Use `%C(auto)` to let Git choose its usual colours for hash and names.

## Date styles

```bash
for d in iso short relative format:'%d %b %Y %H:%M'; do git log -1 --date="$d" --format="%ad"; done
```

```text
2026-12-22 21:45:36 +0530
2026-12-22
1 second ago
22 Dec 2026 21:45
```

Set a favourite with `git config --global log.date iso`.

## Order

| Option | Order |
|---|---|
| (default) | Newest first, by commit date |
| `--reverse` | Oldest first |
| `--topo-order` | Don't mix commits of parallel branches |
| `--author-date-order` | By author date |

`--reverse` is applied **after** the limit: `git log -3 --reverse` is the last three commits, turned around. It is not the first three.

## Save it as an alias

```bash
git config --global alias.lg "log --graph --all --format='%C(auto)%h%d %s %C(dim)(%an, %as)%C(reset)'"
git lg
```

```text
* 063e84d (HEAD -> main, tag: v1.0) Add cart (Asha Verma, 2026-12-22)
* 9f7352e Add home page (Asha Verma, 2026-12-22)
```

Or as a named format, which works with `log` and `show`:

```bash
git config --global pretty.line "%h %as %an: %s"
git log --format=line
git show -s --format=line HEAD
```

```text
063e84d 2026-12-22 Asha Verma: Add cart
9f7352e 2026-12-22 Asha Verma: Add home page
063e84d 2026-12-22 Asha Verma: Add cart
```

## Use it in scripts

**Release notes** between two tags:

```bash
echo "c" > c.txt && git add . && git commit -qm "Add search"
echo "d" > d.txt && git add . && git commit -qm "Add payment"
git tag v1.1
echo "## v1.1"
git log --no-merges --reverse --format="- %s (%h)" v1.0..v1.1
```

```text
## v1.1
- Add search (37f0fa6)
- Add payment (9b84987)
```

**Commits per day:**

```bash
git log --format=%as | sort | uniq -c
```

```text
   4 2026-12-22
```

**A version string** for your build:

```bash
echo "e" > e.txt && git add . && git commit -qm "Add footer"
git describe --tags
```

```text
v1.1-1-gaee76bb
```

It reads: one commit after tag `v1.1`, at hash `g…` (`g` stands for git).

## Common mistakes

- Reading plain `git log` output in a script. It can change with the user's settings. Use `--format`.
- Using `|` or `,` as a separator when titles can contain it. `%x00` or `%x09` is safer.
- Showing the committer date and wondering why all commits have the same time. A rebase creates new commits. Use the author date (`%ad`, `%as`).

---

← [Git log](01-git-log.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git show](03-git-show.md) →

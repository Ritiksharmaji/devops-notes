# Mercurial, and Git vs Mercurial

> Part of **Other tools and CI/CD** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

**Mercurial** is a **distributed** version control system, like Git. The command is `hg`, the chemical sign for mercury. It appeared in the same month as Git, in April 2005, and for the same reason: the Linux kernel needed a new tool. The kernel took Git.

Mercurial wants to be **simple and safe**: fewer concepts, and commands that don't change history by default. It is still developed, but Git is the standard today. Bitbucket, once its best-known host, dropped it in 2020. You will meet Mercurial mainly in older or very large company projects.

## The same work in both

```bash
# no-run  (needs Mercurial: brew install mercurial, or apt install mercurial)
hg init shop && cd shop
echo "tea" > items.txt
hg add items.txt
hg commit -m "First item" -u "Asha Verma <asha@example.com>"
echo "coffee" >> items.txt
hg status                  # M items.txt
hg diff
hg commit -m "Add coffee"  # no "add" again: there is no staging area
hg log
hg push                    # to the default path
```

| Task | Mercurial | Git |
|---|---|---|
| New repo / copy | `hg init` / `hg clone` | `git init` / `git clone` |
| Track a new file | `hg add` | `git add` |
| Commit all changes | `hg commit` | `git commit -a` |
| Commit a part | `hg commit --interactive` | `git add -p`, `git commit` |
| Go to a version | `hg update <rev>` | `git switch` |
| Download only | `hg pull` | `git fetch` |
| Download and update | `hg pull -u` | `git pull` (roughly) |
| Undo local edits | `hg revert <file>` | `git restore <file>` |
| Reverse a commit | `hg backout <rev>` | `git revert <commit>` |
| Move commits | `hg rebase` (extension) | `git rebase` |
| Who wrote this line | `hg annotate` | `git blame` |
| Ignore file | `.hgignore` | `.gitignore` |
| Own settings | `~/.hgrc` | `~/.gitconfig` |

**A trap:** `hg pull` is `git fetch`, and `hg fetch` (an old extension) is like `git pull`. The names are the wrong way round.

## The real differences

| | Mercurial | Git |
|---|---|---|
| **Staging area** | None. A commit takes all changes of tracked files | Yes |
| **Branch** | A **named branch** is written in the commit for ever. **Bookmarks** are moving pointers, like Git branches | A moving pointer; can be deleted without a trace |
| **Changing history** | Off by default; you turn on extensions | Built in: `amend`, `rebase` |
| **Safety** | **Phases**: `public`, `draft`, `secret`. Commits that were shared become public, and Mercurial refuses to rewrite them | Nothing stops you locally; the server can refuse |
| **Version names** | A local number (`5`) and a hash. The number differs between clones | Only the hash |
| **Commands** | Fewer, more regular | More, more powerful, harder at first |
| **Hosting and tools** | Few | Everywhere |

```text
 Git:       edit --> add --> commit --> push
 Mercurial: edit ----------> commit --> push
```

## Which one?

| Choose | When |
|---|---|
| **Git** | Any new project: hosting, CI, editors and new colleagues all expect it |
| **Mercurial** | The project already uses it, and the team is happy |

## Move from Mercurial to Git

`hg-fast-export` (from the project *fast-export*) reads a Mercurial repo and writes the commits into a new Git repo:

```bash
# no-run  (needs Mercurial and hg-fast-export)
git init shop-git && cd shop-git
git config core.ignoreCase false
hg-fast-export.sh -r ../shop
git switch main 2>/dev/null || git switch master
```

Check authors, branches and tags before you delete the old repo. Rewrite `.hgignore` as `.gitignore`: Mercurial uses **regular expressions** by default there, Git uses simple patterns.

## Common mistakes

- Looking for the staging area in Mercurial. Everything that changed goes into the commit.
- Using the local number (`rev 5`) in a chat. It can be another commit in your colleague's clone. Send the hash.
- Making a named branch for each small task. The names stay for ever; use bookmarks.

---

← [Bitbucket](01-bitbucket.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git vs SVN](03-git-vs-svn.md) →

---

← [Bitbucket](01-bitbucket.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git vs SVN](03-git-vs-svn.md) →

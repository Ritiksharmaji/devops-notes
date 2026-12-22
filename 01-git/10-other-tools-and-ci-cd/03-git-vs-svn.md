# Git vs SVN

> Part of **Other tools and CI/CD** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What SVN is

**Subversion** (SVN) is a **centralized** version control system, started in 2000 and now an Apache project. One server has the history. You **check out** a folder, edit, and commit **directly to the server**.

```text
 SVN:  working copy ---- svn commit ----> server (r1, r2, r3 ...)

 Git:  working tree -> staging -> local repo ---- git push ----> remote repo
```

Many companies still have old SVN repositories, so it is good to know the basics.

## Comparison

| | Git | SVN |
|---|---|---|
| Type | Distributed | Centralized |
| History is | In every clone | On the server |
| Commit | Local, then push | Goes to the server at once |
| Without network | Almost everything works | You can edit and see your own changes; no commit, no log |
| Version name | Hash, `a1b2c3d` | One number for the whole repo, `r1042` |
| Branch | A pointer | A **copy of a folder** on the server, by habit in `branches/` |
| Tag | A fixed pointer | Also a folder copy, in `tags/`; nothing stops changes |
| Staging area | Yes | No (changelists help a little) |
| Get only one folder | Sparse checkout + partial clone | Simple: check out that folder |
| Access rights | Per repo, by the host | Can be per **folder** |
| Lock a file | Only with Git LFS | Built in: `svn lock` |
| Big binary files | Weak without LFS | Better: you download one version |
| Empty folders | Not tracked | Tracked |
| Damage check | Hash of all content | Checksums per file |

## The same work

```bash
# no-run  (needs Subversion and a server)
svn checkout https://svn.example.com/shop/trunk shop
cd shop
svn status
svn add new.txt
svn update                              # get changes from others first
svn commit -m "Add new.txt"             # now everybody has it

svn copy ^/shop/trunk ^/shop/branches/cart -m "Create branch"
svn switch ^/shop/branches/cart
```

| SVN | Git |
|---|---|
| `svn checkout` | `git clone` |
| `svn update` | `git pull` |
| `svn commit` | `git commit` + `git push` |
| `svn status`, `svn diff`, `svn log`, `svn blame` | The same words |
| `svn revert file` | `git restore file` |
| `svn switch` | `git switch` |
| `svn merge -c -1042` | `git revert <commit>` |

**Trap:** `svn revert` throws away local edits. `git revert` makes a new commit that undoes an old one.

## Why offline commits change your habits

In SVN, a commit is public, so people wait until everything is ready and make big commits. In Git, you commit small steps, clean them up, and then share:

```bash
git init -q --bare server.git
git clone -q server.git work 2>/dev/null && cd work
echo 1 > a.txt && git add . && git commit -qm "Start" && git push -q origin main
echo 2 >> a.txt && git commit -qam "Try an idea"
echo 3 >> a.txt && git commit -qam "Fix the idea"
echo "local, not shared: $(git rev-list --count origin/main..main)"
git reset -q --soft origin/main && git commit -qm "Add idea"
git push -q origin main
git log --format=%s
```

```text
local, not shared: 2
Add idea
Start
```

Two private commits became one clean commit, before anybody saw them.

## Which one when

| Choose Git | Choose SVN |
|---|---|
| Nearly all software projects | An existing SVN project that works well |
| Many branches, pull requests | One central line of work |
| Remote teams, open source | Very big binary files that can't be merged and need locks |
| CI/CD and modern hosting | Different access rights for each folder |

## Move from SVN to Git

`git svn` can read an SVN server. On some systems it is an extra package (`git-svn`).

```bash
# no-run  (needs git-svn and an SVN server)
git svn clone --stdlayout --no-metadata --authors-file=authors.txt \
    https://svn.example.com/shop shop-git
```

- `--stdlayout`: the repo has `trunk`, `branches` and `tags`.
- `authors.txt` maps names, one per line: `asha = Asha Verma <asha@example.com>`.

SVN branches arrive as remote-tracking branches, and tags as branches. Turn them into real Git branches and tags, check, then push. After that make the SVN repo **read-only**, so nobody works in two places.

GitHub had a bridge for SVN clients. It was removed in January 2024.

## Common mistakes

- Putting `trunk/`, `branches/`, `tags/` folders into a Git repo. Git has real branches.
- `git commit` and waiting for the others to see it. Push.
- One giant Git repo made from an SVN server with 50 projects. Split it, one repo per project.

---

← [Mercurial, and Git vs Mercurial](02-mercurial.md) | [Section overview](README.md) · [Quick view](notes.md) | [Jenkins with Git](04-jenkins-with-git.md) →

---

← [Mercurial, and Git vs Mercurial](02-mercurial.md) | [Section overview](README.md) · [Quick view](notes.md) | [Jenkins with Git](04-jenkins-with-git.md) →

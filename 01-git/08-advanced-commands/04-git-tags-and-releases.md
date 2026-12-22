# Git tags and releases

> Part of **Advanced commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

A **tag** is a fixed name for one commit. A branch moves forward with each commit; a tag stays where you put it. That makes it right for versions: `v1.2.0` must mean the same code today and in five years.

```text
A---B---C---D---E   main (moves)
    ^       ^
  v1.0.0  v1.1.0    (never move)
```

Typical use: "deploy `v1.1.0`", "what changed since `v1.0.0`?", "run the release pipeline when a `v*` tag is pushed".

## Two kinds of tag

| | Lightweight | Annotated |
|---|---|---|
| Command | `git tag v1.0.0` | `git tag -a v1.0.0 -m "..."` |
| What it is | Only a name for a commit | A real Git object: tagger, date, message |
| Can be signed | No | Yes, with `-s` |
| `git describe` uses it | Only with `--tags` | Yes |
| Use it for | A private bookmark | **Releases** |

## Create tags

```bash
git init -q --bare server.git
git clone -q server.git shop 2>/dev/null && cd shop
for step in "Add home page" "Add cart" "Fix cart total" "Add coupons"; do
  echo "$step" >> app.txt
  git add app.txt && git commit -qm "$step"
done

git tag before-coupons HEAD~1                       # lightweight
git tag -a v1.0.0 -m "First public release" HEAD~2  # annotated, on an older commit
git tag -a v1.1.0 -m "Coupons"                      # annotated, on the current commit
git log --oneline --decorate
```

```text
d1cb… (HEAD -> main, tag: v1.1.0) Add coupons
caa4… (tag: before-coupons) Fix cart total
0a81… (tag: v1.0.0) Add cart
532b… Add home page
```

Without a commit at the end, the tag goes on `HEAD`. See the difference between the two kinds:

```bash
git cat-file -t before-coupons
git cat-file -t v1.0.0
git show v1.0.0 --no-patch | grep -v '^Date'
```

```text
commit
tag
tag v1.0.0
Tagger: Asha Verma <asha@example.com>

First public release

commit 0a81…
Author: Asha Verma <asha@example.com>

    Add cart
```

The annotated tag has its own data (who released it), and below it the commit it points to.

## List and search

```bash
git tag                                             # all
git tag -l "v1.*" -n1                               # pattern, with first message line
git tag --sort=-version:refname -l "v*" | head -1   # newest version
git tag --contains HEAD~2 -l "v*"                   # which releases have this commit?
git log --oneline v1.0.0..v1.1.0                    # what changed between them?
git describe HEAD~1
```

```text
before-coupons
v1.0.0
v1.1.0
v1.0.0          First public release
v1.1.0          Coupons
v1.1.0
v1.0.0
v1.1.0
d1cb… Add coupons
caa4… Fix cart total
v1.0.0-1-gcaa4…
```

- `--sort=version:refname` knows that `v1.10.0` is newer than `v1.9.0`. Plain sorting does not.
- `git describe` gives a readable build name: `v1.0.0-1-g…` means "1 commit after v1.0.0, commit id …".

## Push tags

**`git push` does not send tags.** Push them yourself.

```bash
git push -q origin main
git ls-remote --tags origin | wc -l | tr -d ' '
git push origin v1.0.0 2>&1 | tail -1               # one tag
git push --follow-tags origin main 2>&1 | tail -1   # commits + their annotated tags
git ls-remote --tags --refs origin | cut -f2
```

```text
0
 * [new tag]         v1.0.0 -> v1.0.0
 * [new tag]         v1.1.0 -> v1.1.0
refs/tags/v1.0.0
refs/tags/v1.1.0
```

| Command | Sends |
|---|---|
| `git push origin v1.0.0` | One tag. The clearest choice |
| `git push --follow-tags` | The commits, plus **annotated** tags on them. Private lightweight tags stay home |
| `git push --tags` | Every tag you have, old experiments too |

## Use the code of a tag

```bash
git switch -q --detach v1.0.0
cat app.txt
git switch -qc hotfix/1.0.1        # start a fix from the old release
git switch -q main
```

```text
Add home page
Add cart
```

`--detach` is needed because a tag is not a branch. Create a branch before you commit there; otherwise the new commits belong to no branch.

## Delete or move a tag

```bash
git tag -d before-coupons
git push origin --delete v1.1.0 2>&1 | tail -1
git tag -l
```

```text
Deleted tag 'before-coupons' (was caa4…)
 - [deleted]         v1.1.0
v1.0.0
v1.1.0
```

Deleting on the server does not delete the tag in your clone or in your teammates' clones. `git fetch --prune --prune-tags` removes local tags that the server does not have. **Careful:** this includes your private tags that you never pushed.

**Don't move a published tag.** Git does not update a tag that people already have, so two people can have different code under one version name. If `v1.1.0` is broken, release `v1.1.1`.

## Semantic versioning

Most projects name versions `MAJOR.MINOR.PATCH`, usually with a `v` before it in the tag.

| Part | Increase it when | Example |
|---|---|---|
| **MAJOR** | Users must change their code (breaking change) | 1.4.2 → **2.0.0** |
| **MINOR** | New feature, old code still works | 1.4.2 → **1.5.0** |
| **PATCH** | Bug fix only | 1.4.2 → **1.4.3** |

- The parts to the right go back to 0.
- `2.0.0-beta.1` is a **pre-release**. It is older than `2.0.0`.
- With `0.x.y`, anything may change at any time.

If commit messages follow a rule such as `fix: …` and `feat: …`, tools can choose the next number and write the changelog.

## Tag or GitHub release?

A **tag** is a Git feature. A **release** is a page on GitHub (GitLab has them too) that is built **on top of a tag**: notes, plus files to download such as an `.apk` or `.zip`.

```bash
# no-run  (needs a GitHub account and the gh tool)
git tag -a v1.2.0 -m "Wish list"
git push origin v1.2.0
gh release create v1.2.0 --verify-tag --generate-notes ./dist/shop.zip
```

`--verify-tag` stops if the tag is not on the server yet. Without it, `gh` creates a missing tag for you.

A pipeline can start from the tag. GitHub Actions example:

```yaml
on:
  push:
    tags:
      - "v*"
```

## Signed tags

`git tag -s v1.2.0 -m "..."` signs the tag with your GPG or SSH key, and `git tag -v v1.2.0` checks it. This proves who made the release. It needs a signing key in your Git config first (`gpg.format` and `user.signingKey`).

## Common mistakes

- **Pushing the branch and forgetting the tag.** The release pipeline never starts.
- **Lightweight tags for releases.** They have no date and no author of their own, and `git describe` skips them.
- **Same name for a branch and a tag.** Git warns that the name is ambiguous. Keep `v…` for tags only.
- **Committing on a detached HEAD.** Create a branch first.
- **Re-using a version number** after a broken release.

---

← [Git subtree](03-git-subtree.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git hooks](05-git-hooks.md) →

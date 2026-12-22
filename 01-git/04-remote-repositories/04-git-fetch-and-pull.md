# git fetch and git pull

> Part of **Remote repositories** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The short answer

```text
git pull  =  git fetch  +  git merge  (or git rebase)
```

| | `git fetch` | `git pull` |
|---|---|---|
| Downloads new commits | Yes | Yes |
| Moves `origin/main` | Yes | Yes |
| Changes **your branch and files** | **No** | **Yes** |
| Can give conflicts | No | Yes |
| Use it to | Look first | Bring your branch up to date |

`fetch` is always safe.

## Practice setup

Asha and Ravi have a clone each. Ravi pushes something new.

```bash
git init -q --bare server.git
git clone -q server.git asha 2>/dev/null
cd asha
printf 'milk\nbread\n' > list.txt
git add .
git commit -q -m "Start list"
git push -q -u origin main
git clone -q ../server.git ../ravi
cd ../ravi
git config user.name "Ravi"
echo "tea" > drinks.txt
git add .
git commit -q -m "Add drinks"
git push -q
cd ../asha
```

## git fetch: look first

```bash
git fetch
git status -sb
ls
```

```text
From /home/asha/work/server
   a9c8..c5d7…  main       -> origin/main
## main...origin/main [behind 1]
list.txt
```

The commit is on Asha's computer, but her files did not change: there is no `drinks.txt`. Now she can inspect it:

```bash
git log --oneline HEAD..origin/main
git diff --stat HEAD origin/main
```

```text
c5d7… Add drinks
 drinks.txt | 1 +
 1 file changed, 1 insertion(+)
```

And take it when she is ready:

```bash
git merge origin/main
```

```text
Updating a9c8..c5d7…
Fast-forward
 drinks.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 drinks.txt
```

**Fast-forward**: Asha had no new commit of her own, so Git only moved her branch forward. No merge commit is needed.

| Fetch command | Result |
|---|---|
| `git fetch` | The upstream's remote, or `origin` |
| `git fetch --all` | All remotes |
| `git fetch origin main` | One branch only |
| `git fetch --prune` | Also remove `origin/...` names that are gone on the server |
| `git fetch --tags` | All tags too |
| `git fetch --dry-run` | Only show what would happen |

## git pull when both sides have new commits

This is the interesting case. Both commit:

```bash
cd ../ravi
echo "coffee" >> drinks.txt
git commit -q -a -m "Add coffee"
git push -q
cd ../asha
echo "eggs" >> list.txt
git commit -q -a -m "Add eggs"
git pull || true
```

```text
From /home/asha/work/server
   c5d7..eb70…  main       -> origin/main
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint:
hint:   git config pull.rebase false  # merge
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint:
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
fatal: Need to specify how to reconcile divergent branches.
```

The branches **diverged**. Git refuses to guess (since 2.33.1) and asks you to choose.

```text
          C  "Add coffee"   <- origin/main
         /
 A <--- B
         \
          D  "Add eggs"     <- main
```

To compare the three choices, make a copy of the repo for each:

```bash
cp -R ../asha ../asha-merge
cp -R ../asha ../asha-rebase
```

### 1. Merge

```bash
cd ../asha-merge
git pull -q --no-rebase --no-edit
git log --oneline --graph
```

```text
*   a468… Merge branch 'main' of /home/asha/work/server
|\
| * eb70… Add coffee
* | cdb1… Add eggs
|/
* c5d7… Add drinks
* a9c8… Start list
```

Both lines stay, joined by a **merge commit**. Nothing is rewritten.

### 2. Rebase

```bash
cd ../asha-rebase
git pull -q --rebase
git log --oneline --graph
```

```text
* c3a2… Add eggs
* eb70… Add coffee
* c5d7… Add drinks
* a9c8… Start list
```

Your local commits are taken off and put **on top** of the server's work. The history is a straight line. "Add eggs" got a **new hash**; that is fine, because nobody else had it.

### 3. Fast-forward only

```bash
cd ../asha
git pull --ff-only || true
```

```text
hint: Diverging branches can't be fast-forwarded, you need to either:
hint:
hint:     git merge --no-ff
hint:
hint: or:
hint:
hint:     git rebase
hint:
hint: Disable this message with "git config set advice.diverging false"
fatal: Not possible to fast-forward, aborting.
```

It works only if you have no commits of your own. Otherwise it stops and changes nothing. Good for `main`, where you don't commit directly.

### Which one?

| Option | History | Rewrites your local commits | Choose it when |
|---|---|---|---|
| `--no-rebase` (merge) | Shows both lines | No | The team wants to see merges, or the branch is shared |
| `--rebase` | Straight | Yes | You have a few **unpushed** commits |
| `--ff-only` | Straight | No | You expect no local commits; safest default |

Set a default once, so that Git stops asking:

```bash
git config pull.ff only          # or: pull.rebase true  /  pull.rebase false
git config --get pull.ff
```

```text
only
```

Add `--global` for all repos. An option on the command line wins over the setting.

More about the two methods: [Branching and merging](../05-branching-and-merging/README.md).

## Conflicts during a pull

If both sides changed the same lines, the pull stops in the middle.

```bash
cd ../ravi
printf 'oat milk\nbread\n' > list.txt
git commit -q -a -m "Use oat milk"
git push -q
cd ../asha
git switch -q -c try-conflict origin/main
printf 'soy milk\nbread\n' > list.txt
git commit -q -a -m "Use soy milk"
git pull --no-rebase origin main || true
git status -s
```

```text
From /home/asha/work/server
 * branch            main       -> FETCH_HEAD
   eb70..aa89…  main       -> origin/main
Auto-merging list.txt
CONFLICT (content): Merge conflict in list.txt
Automatic merge failed; fix conflicts and then commit the result.
UU list.txt
```

You always have a way back:

```bash
git merge --abort
git status -s -b
```

```text
## try-conflict...origin/main [ahead 1, behind 1]
```

| Pull type | Continue after fixing | Go back |
|---|---|---|
| Merge | `git add <file>`, `git commit` | `git merge --abort` |
| Rebase | `git add <file>`, `git rebase --continue` | `git rebase --abort` |

In a rebase, "ours" and "theirs" are **swapped**: "ours" is the server's side, because your commits are being replayed on top of it.

## Pull with uncommitted work

If a pull needs to change a file you have edited, Git stops before touching it:

```bash
git switch -q main
echo "note" >> drinks.txt 2>/dev/null
git pull --no-rebase --no-edit || true
```

```text
error: Your local changes to the following files would be overwritten by merge:
    drinks.txt
Please commit your changes or stash them before you merge.
Aborting
Merge with strategy ort failed.
```

Commit first, or stash: `git stash`, `git pull`, `git stash pop`. Or in one step:

```bash
git restore drinks.txt
echo "jam" >> list.txt
git pull -q --rebase --autostash
git status -s
```

```text
Created autostash: 24d4…
Applied autostash.
 M list.txt
```

`--autostash` puts your edits away, updates, and brings them back. `git config --global rebase.autoStash true` makes it the default for rebases.

## Undo a pull

Right after a bad pull, the old position of your branch is in the reflog. `--keep` moves the branch back but refuses if it would overwrite your uncommitted edits.

```bash
# no-run  (run it immediately after the pull; check "git reflog" first)
git reset --keep ORIG_HEAD      # after a merge or fast-forward pull, or a rebase
```

## Common mistakes

- Pulling with a dirty working tree and then mixing your edits with conflicts.
- Rebasing commits that you have already pushed and others use.
- Thinking `git fetch` updates your files. It doesn't.
- `git pull origin main` while you stand on `feature`. This merges `main` **into your feature branch**. It may be what you want, but know it.
- Many small "Merge branch 'main' of ..." commits: use `--rebase` for your unpushed work.

---

← [git clone](03-git-clone.md) | [Section overview](README.md) · [Quick view](notes.md) | [git push](05-git-push.md) →

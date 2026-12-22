# What origin and origin/main mean

> Part of **Remote repositories** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Three things with similar names

| You read | What it is | Where |
|---|---|---|
| `origin` | The **name of a remote**, a shortcut for its address | Your `.git/config` |
| `main` | Your **local branch** | Your repo |
| `origin/main` | A **remote-tracking branch**: where `main` was on the server when you last talked to it | Your repo |

`origin` is not a special word. `git clone` just uses this name by default. You could call it `company`.

## origin main or origin/main?

The space and the slash make a real difference.

- `git push origin main`: two arguments, **remote** and **branch**. "Send my `main` to `origin`."
- `git merge origin/main`: one name, a branch **in your own repo**. No network.

| Command | Contacts the server? |
|---|---|
| `git fetch origin main` | Yes |
| `git pull origin main` | Yes |
| `git push origin main` | Yes |
| `git merge origin/main` | No |
| `git diff origin/main` | No |
| `git log origin/main` | No |

## See it move

Asha and Ravi share a server.

```bash
git init -q --bare server.git
git clone -q server.git asha 2>/dev/null
cd asha
echo "home" > index.html
git add .
git commit -q -m "Add home page"
git push -q -u origin main
git clone -q ../server.git ../ravi

echo "about" > about.html
git add .
git commit -q -m "Add about page"
git log --oneline --decorate
```

```text
bb7c… (HEAD -> main) Add about page
e3ba… (origin/main) Add home page
```

```text
 A  <- origin/main (the server, as far as Asha knows)
  \
   B  <- main <- HEAD
```

Asha's local commit moved `main` only. Now Ravi, who does not have B, pushes his own commit:

```bash
cd ../ravi
echo "contact" > contact.html
git add .
git -c user.name="Ravi" commit -q -m "Add contact page"
git push -q origin main

cd ../asha
echo "before fetch: $(git log -1 --format=%s origin/main)"
git fetch -q
echo "after fetch:  $(git log -1 --format=%s origin/main)"
git log --oneline --graph --all
```

```text
before fetch: Add home page
after fetch:  Add contact page
* bb7c… Add about page
| * 443c… Add contact page
|/
* e3ba… Add home page
```

Before the fetch, Asha's `origin/main` was **old**. It is a bookmark, not a live view. It moves only when you `fetch`, `pull` or `push`.

## Useful comparisons

```bash
echo "not pushed yet:"
git log --oneline origin/main..main
echo "not merged yet:"
git log --oneline main..origin/main
git status -sb
```

```text
not pushed yet:
bb7c… Add about page
not merged yet:
443c… Add contact page
## main...origin/main [ahead 1, behind 1]
```

`A..B` means "commits that are in B but not in A".

## Don't work on origin/main

You can look at it, but you can't stand on it as a normal branch:

```bash
git switch origin/main || true
git switch --detach origin/main
git status | head -1
git switch -q main
```

```text
fatal: a branch is expected, got remote branch 'origin/main'
hint: If you want to detach HEAD at the commit, try again with the --detach option.
HEAD is now at 443c… Add contact page
HEAD detached at origin/main
```

To work on a server branch, make a **local** branch from it. `git switch feature` does this by itself when only `origin/feature` exists.

## What about origin/HEAD?

`origin/HEAD` is a pointer to the **default branch** of the server. You may see `origin/HEAD -> origin/main`. If the project changes its default branch, refresh it with `git remote set-head origin --auto`.

## master and main

Old tutorials say `git push origin master`. `master` was the usual name of the first branch. GitHub has used **`main`** for new repos since October 2020, and many projects have changed. Neither name is special to Git.

Not sure what a project uses? Ask the server:

```bash
git ls-remote --symref origin HEAD
```

```text
ref: refs/heads/main    HEAD
443c…    HEAD
```

Rename the branch in your own repo:

```bash
# no-run  (example; change the default branch on the server's website before you delete the old one)
git branch -m master main
git push -u origin main
git push origin --delete master
```

Everyone else then has to update their clone, and CI files and open pull requests may name the old branch.

## Common mistakes

- Writing `git merge origin main`. Git reads that as two branches, `origin` and `main`. Use `origin/main`.
- Writing `git push origin/main`. Git looks for a remote with that name. Use a space.
- Merging `origin/main` without a `git fetch` first, so you merge an old state.
- Copying `git push origin master` into a project that uses `main`: `error: src refspec master does not match any`.

---

← [git remote](01-git-remote.md) | [Section overview](README.md) · [Quick view](notes.md) | [git clone](03-git-clone.md) →

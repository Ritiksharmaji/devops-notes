# Automating Git with Python

> Part of **Advanced usage and fixes** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

Some Git work is boring and repeated: "check 15 repositories for unsaved work", "write a release note", "save the report every evening". A small script does this without mistakes.

| Way | Good for | Needs |
|---|---|---|
| Alias or shell script | A few commands in a row | Nothing |
| Python **`subprocess`** | Logic, many repositories, reports | Only Python and Git |
| **GitPython** | Working with commits as Python objects | `pip install GitPython` |

Start with `subprocess`. You use the same Git commands that you already know.

## Calling Git safely

```python
# file: gitrun.py
"""One small helper: run a git command and return its output."""
import subprocess


class GitError(Exception):
    pass


def git(*args, repo="."):
    result = subprocess.run(
        ["git", "-C", str(repo), *args],   # a LIST, never one string
        capture_output=True,
        text=True,
        timeout=60,
    )
    if result.returncode != 0:
        raise GitError(f"git {args[0]} failed: {result.stderr.strip()}")
    return result.stdout.rstrip("\n")
```

| Part | Why |
|---|---|
| A **list** of words, no `shell=True` | A file name or message with `;` or `$()` can't become a command. This is the most important rule |
| `git -C repo` | Works in that folder, without `os.chdir` |
| `capture_output`, `text` | You get the output as a string |
| `timeout` | A command that waits for input does not hang forever |
| Check `returncode` | Git reports a failure only there. `subprocess` alone does not stop |

## Script 1: which repositories have unsaved work?

```python
# file: repo_report.py
"""Usage: python3 repo_report.py <folder with repositories>"""
import sys
from pathlib import Path

from gitrun import GitError, git


def describe(repo):
    branch = git("branch", "--show-current", repo=repo) or "(detached)"
    changed = git("status", "--porcelain", repo=repo).splitlines()
    try:
        ahead = int(git("rev-list", "--count", "@{upstream}..HEAD", repo=repo))
    except GitError:
        ahead = None                      # the branch has no upstream
    notes = []
    if changed:
        notes.append(f"{len(changed)} changed file(s)")
    if ahead is None:
        notes.append("no upstream")
    elif ahead:
        notes.append(f"{ahead} commit(s) not pushed")
    return branch, ", ".join(notes) or "clean"


def main(folder):
    for git_dir in sorted(Path(folder).glob("*/.git")):
        repo = git_dir.parent
        branch, state = describe(repo)
        print(f"{repo.name:<10} {branch:<14} {state}")


if __name__ == "__main__":
    main(sys.argv[1] if len(sys.argv) > 1 else ".")
```

Make three repositories in different states and run it:

```bash
mkdir projects
git init -q --bare server.git
git clone -q server.git projects/shop 2>/dev/null
git -C projects/shop commit -q --allow-empty -m "Start"
git -C projects/shop push -q origin main
git clone -q server.git projects/blog
git clone -q server.git projects/api

echo "draft" > projects/blog/post.md
git -C projects/api commit -q --allow-empty -m "Add route"
git init -q projects/notes

python3 repo_report.py projects
```

```text
api        main           1 commit(s) not pushed
blog       main           1 changed file(s)
notes      main           no upstream
shop       main           clean
```

**`git status --porcelain`** is made for scripts: its format does not change between Git versions and has no colours. The normal `git status` text is for people and may change.

## Script 2: save a file automatically

A job writes `report.txt`, and the script commits and pushes it, but only if something changed.

```python
# file: autosave.py
"""Usage: python3 autosave.py <repo> <file> [file ...]"""
import sys
from datetime import date

from gitrun import GitError, git


def autosave(repo, files):
    if git("diff", "--cached", "--name-only", repo=repo):
        raise GitError("something is already staged; not touching it")
    git("add", "--", *files, repo=repo)
    if not git("diff", "--cached", "--name-only", repo=repo):
        return "nothing changed"
    git("commit", "-m", f"chore: update report {date.today():%Y-%m-%d}", repo=repo)
    git("pull", "--rebase", repo=repo)
    git("push", repo=repo)
    return "saved " + git("log", "-1", "--format=%h %s", repo=repo)


if __name__ == "__main__":
    try:
        print(autosave(sys.argv[1], sys.argv[2:]))
    except GitError as error:
        sys.exit(f"error: {error}")
```

```bash
echo "orders: 12" > projects/shop/report.txt
python3 autosave.py projects/shop report.txt | sed 's/20[0-9-]*$/<today>/'
python3 autosave.py projects/shop report.txt
python3 autosave.py projects/shop missing.txt || echo "exit code: $?"
```

```text
saved 0eea… chore: update report <today>
nothing changed
error: git add failed: fatal: pathspec 'missing.txt' did not match any files
exit code: 1
```

Good habits in it:

- It adds **named files**, never `git add .`. An unattended script must not commit a secret or a log.
- It stops if the user has staged something.
- It ends with an error code, so cron or CI notices a failure.
- It never uses `--force`.

## Script 3: release notes from commits

`git log` can print any format. `%x1f` is a separator character that doesn't appear in normal text.

```python
# file: notes_from_log.py
import sys

from gitrun import git

TITLES = {"feat": "New", "fix": "Fixed"}

repo, commit_range = sys.argv[1:3]
groups = {title: [] for title in TITLES.values()}
for line in git("log", "--no-merges", "--format=%h%x1f%s", commit_range, repo=repo).splitlines():
    commit_id, subject = line.split("\x1f")
    kind, _, text = subject.partition(": ")
    if kind in TITLES:
        groups[TITLES[kind]].append(f"- {text}")
for title, lines in groups.items():
    if lines:
        print(f"## {title}", *lines, sep="\n")
```

```bash
cd projects/shop
git tag v1.0.0
git commit -q --allow-empty -m "feat: add coupons"
git commit -q --allow-empty -m "chore: update packages"
git commit -q --allow-empty -m "fix: round the cart total"
cd ../..
python3 notes_from_log.py projects/shop v1.0.0..HEAD
```

```text
## New
- add coupons
## Fixed
- round the cart total
```

## GitPython in brief

**GitPython** is a library that gives you objects such as `repo`, `commit` and `branch`.

```bash
# no-run  (needs pip and network)
python3 -m venv .venv && . .venv/bin/activate
pip install GitPython
```

```python
from git import Repo                      # the import name is "git"

repo = Repo("projects/shop")
print(repo.active_branch.name, repo.is_dirty(untracked_files=True))

for commit in repo.iter_commits("main", max_count=5):
    print(commit.hexsha[:7], commit.author.name, commit.summary)

repo.index.add(["report.txt"])
repo.index.commit("Update report")
repo.git.switch("-c", "feature/report")   # any git command: repo.git.<name>(...)
```

| | `subprocess` | GitPython |
|---|---|---|
| Install | Nothing | A package. It also needs the `git` program for many tasks |
| You get | Text that you split yourself | Python objects |
| Long-running programs | No problem | Its documentation warns about leaking resources |
| State of the project | – | In **maintenance mode**: fixes, few new features |

For GitHub things (pull requests, issues) use the GitHub API or the `gh` tool. Git itself knows nothing about them.

## Common mistakes

- **`shell=True` or `os.system(f"git commit -m '{msg}'")`.** A quote in the message breaks it, and bad input can run any command.
- **Ignoring the return code.** The script says "done", but the push failed.
- **A token in the script.** Use a credential helper, an SSH key or a CI secret. See [Authentication failed](06-authentication-failed.md).
- **Reading human output**, such as "nothing to commit". It can be translated or changed. Use `--porcelain` and `--format`.
- **A file named `git.py`** in your project. Then `from git import Repo` loads your file, not the library.
- **No editor and no person:** in scripts pass `-m` or `--no-edit`, and set `GIT_TERMINAL_PROMPT=0`.

---

← [git send-email](08-git-send-email.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git in Google Colab](10-git-in-google-colab.md) →

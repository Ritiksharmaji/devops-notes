# Collaboration and practice — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Collaboration in Git](01-collaboration-in-git.md) | Everyone has a full clone; you exchange commits |
| 2 | [Forking workflow](02-forking-workflow-and-first-pull-request.md) | Fetch from upstream, push to your fork, open a pull request |
| 3 | [Branching strategies](03-branching-strategies.md) | GitHub Flow, Git Flow, trunk-based |
| 4 | [Pull requests and review](04-pull-requests-and-code-review.md) | Small, explained, tested; comment on the code |
| 5 | [Protected branches](05-protected-branches.md) | The server refuses what should not happen |
| 6 | [Interview questions](06-interview-questions.md) | 40 questions over all sections |
| 7 | [Hands-on lab](07-hands-on-lab.md) | One hour, two people, one local server |

## Cheat sheet

```bash
# no-run  (templates)
# a normal day
git fetch
git switch --no-track -c feature/x origin/main
git push -u origin HEAD
git fetch && git rebase origin/main
git push --force-with-lease               # only your own branch
git pull --prune                          # after the merge
git branch -D feature/x

# fork
git remote add upstream ORIGINAL_URL
git fetch upstream
git switch --no-track -c fix/x upstream/main
git push -u origin fix/x
git switch main && git merge --ff-only upstream/main && git push origin main

# look at a pull request
git log --oneline main..HEAD
git diff main...HEAD
git fetch origin pull/43/head:pr-43       # GitHub

# GitHub CLI
gh pr create --fill
gh pr checkout 43
gh pr review 43 --approve
gh pr merge 43 --squash --delete-branch
gh repo sync yourname/shop -b main
```

## Which strategy when

| | GitHub Flow | Git Flow | Trunk-based |
|---|---|---|---|
| Permanent branches | `main` | `main`, `develop` | `main` |
| Branch life | Days | Weeks | Hours |
| Best for | Most web projects | Planned versions, several supported | Strong tests, many deploys |
| Danger | Branches get old | Merge work, forgotten back-merges | Broken trunk without good tests |

## Which merge button when

| Button | `main` gets | Choose it when |
|---|---|---|
| Merge commit | All commits + merge commit | Commits are clean and worth keeping |
| Squash and merge | One commit | One pull request = one change |
| Rebase and merge | Copies of all commits, straight | Clean commits, linear history |

## Shared repository or fork?

| | Shared repository | Fork |
|---|---|---|
| Write access needed | Yes | No |
| `origin` is | The project | Your copy |
| Typical | Company team | Open source |

## Traps to remember

- A rejected push means "fetch first", not "force".
- Never work on `main` of your fork.
- The pull request updates itself when you push to the same branch.
- `Fixes #12` closes the issue only when the merge goes into the default branch.
- After a squash or rebase merge, delete the branch and start a new one.
- Admins can bypass branch protection by default.
- Client hooks can be skipped with `--no-verify`; server rules can't.
- A Git Flow hotfix must go to `main` **and** `develop`.
- CI for a pull request from a fork gets no secrets.

### One line to remember

**Short branches, small pull requests, a protected `main`, and never rewrite what others already have.**

## Practice questions

**1. Two people push to the same branch, and the second push is rejected. What is the right reaction?**

<details><summary>Answer</summary>

`git pull --rebase` (fetch and put my commits on top), test, push again. `--force` would delete the first person's commits from the server.

</details>

**2. In the forking workflow, what are `origin` and `upstream`?**

<details><summary>Answer</summary>

By habit `origin` is your fork, where you can push, and `upstream` is the original project, from which you only fetch. They are only names of remotes.

</details>

**3. A team deploys a web app several times a week, and has one version in production. Which strategy do you suggest?**

<details><summary>Answer</summary>

GitHub Flow: one `main`, short branches, pull requests with checks. Git Flow would add branches without any use. With faster tests and feature flags they can move to trunk-based.

</details>

**4. How can unfinished code be on `main` without harm?**

<details><summary>Answer</summary>

Behind a feature flag that is off. The code is deployed but users don't reach it. Deploy and release become two separate steps.

</details>

**5. A reviewer approved. Then the author pushes one more commit. What is the risk, and which setting helps?**

<details><summary>Answer</summary>

Code that nobody has seen gets merged. Turn on "Dismiss stale pull request approvals when new commits are pushed", or require approval of the most recent push.

</details>

**6. You committed on a protected `main` and the push is refused. How do you save the work?**

<details><summary>Answer</summary>

`git switch -c fix/x` keeps the commit on a new branch. `git branch -f main origin/main` puts `main` back. Then push the branch and open a pull request.

</details>

**7. What belongs in the description of a pull request?**

<details><summary>Answer</summary>

What changed, why (with the issue), how, how to test it, and the risks. For UI changes also screenshots.

</details>

**8. Why is a `pre-push` hook not enough to protect `main`?**

<details><summary>Answer</summary>

It runs on each developer's computer, must be installed there, and can be skipped with `--no-verify`. The rule must be enforced by the server: a ruleset, branch protection, or a server-side hook.

</details>

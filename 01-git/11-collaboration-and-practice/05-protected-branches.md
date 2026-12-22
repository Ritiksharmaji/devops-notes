# Protected branches

> Part of **Collaboration and practice** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Why

Without rules, anyone with write access can push untested code to `main`, force-push over the history, or delete the branch. **Branch protection** lets the **server** refuse this. It doesn't depend on memory or good will.

## The settings on GitHub

**Settings → Branches → Add branch protection rule**, with a name or a pattern such as `main` or `release/*`. A new rule already blocks **force pushes** and **deleting**. You add the rest:

| Setting | Effect |
|---|---|
| **Require a pull request** + number of approvals | No direct pushes; someone else must agree |
| Dismiss stale approvals | New code after the approval needs a new one |
| Require review from Code Owners | The owner of that folder must approve |
| **Require status checks** | Tests must be green |
| … branches up to date (strict) | Tests must have run with the newest `main` |
| Require conversation resolution | No open comments |
| Require signed commits | Only verified signatures |
| Require linear history | No merge commits: only squash or rebase |
| Require merge queue | Merges go through a queue |
| Lock branch | Read-only |
| **Do not allow bypassing** | The rules count for admins too |

By default people with admin rights are **not** bound by the rule. Turn on the last setting if you want it to be real.

**Plan:** on GitHub Free it works in **public** repositories. For private ones you need Pro, Team or Enterprise.

GitLab calls it **protected branches** too, Bitbucket **branch restrictions**.

## Rulesets: the newer way

**Settings → Rules → Rulesets**. The same kinds of rules, with some advantages:

| | Branch protection rule | Ruleset |
|---|---|---|
| Several at once on one branch | No, only one applies | Yes, they are combined and the **strictest** wins |
| Switch off without deleting | No | Yes, by status |
| For tags | No | Yes |
| Who can see the rules | Admins | Everyone who can read the repository |
| For the whole organization | No | Yes, on the paid plans that support it |

For a new repository start with a ruleset. Both can exist together.

## A good start for a small team

- Pull request with **1 approval**, stale approvals dismissed
- The test job as a **required check**
- Conversations resolved
- No force push, no deletion (already the default)
- No bypass, also for admins

Working alone? Then an approval makes no sense, because you can't approve your own pull request. Use only the required checks and the block on force pushes.

## CODEOWNERS

A file at `.github/CODEOWNERS` says who is asked for a review. The **last matching line wins**:

```text
*                 @octo/core-team
/frontend/        @octo/frontend
/infra/           @octo/devops
*.sql             @ravi-example
```

It works from the **base** branch of the pull request, and the owners need write access.

## What a blocked push looks like

```text
remote: error: GH006: Protected branch update failed for refs/heads/main.
 ! [remote rejected] main -> main (protected branch hook declined)
```

Your commit is safe on your computer. Move it to a branch and open a pull request:

```text
git switch -c fix/price            keep the commit here
git branch -f main origin/main     put main back
git push -u origin fix/price
```

## Build your own protection

The word "hook" in that message is a hint. On your own Git server you can do the same with a **server-side hook**. Two rules are even built in:

```bash
git init -q --bare server.git
git -C server.git config receive.denyNonFastForwards true
git -C server.git config receive.denyDeletes true
```

And an `update` hook, which the server runs for each branch that someone pushes. This one refuses direct commits to `main`, but accepts merge commits:

```bash
cat > server.git/hooks/update <<'EOF'
#!/bin/sh
ref=$1; old=$2; new=$3
[ "$ref" = "refs/heads/main" ] || exit 0
case "$old" in *[!0]*) ;; *) exit 0 ;; esac      # main is new: allow
direct=$(git rev-list --first-parent --no-merges "$old..$new")
if [ -n "$direct" ]; then
  echo "main is protected: push a branch and merge it"
  exit 1
fi
EOF
chmod +x server.git/hooks/update
```

Try all three rules:

```bash
git clone -q server.git laptop 2>/dev/null && cd laptop
echo "price = 100" > app.txt && git add . && git commit -qm "First version"
git push -q -u origin main

echo "price = 90" > app.txt && git commit -qam "Quick change"
git push || true
```

```text
remote: main is protected: push a branch and merge it
remote: error: hook declined to update refs/heads/main
To /home/asha/work/server.git
 ! [remote rejected] main -> main (hook declined)
error: failed to push some refs to '/home/asha/work/server.git'
```

Rescue the commit as shown above, and merge it the right way:

```bash
git switch -q -c fix/price
git branch -q -f main origin/main
git push -q -u origin fix/price
git switch -q main
git merge -q --no-ff fix/price -m "Merge fix/price"
git push
```

```text
To /home/asha/work/server.git
   2edc781..7285506  main -> main
```

Force push and delete are refused too:

```bash
git commit -q --amend -m "Rewritten"
git push --force 2>&1 | grep -E 'remote|rejected' || true
git push origin --delete fix/price 2>&1 | grep -E 'remote|rejected' || true
```

```text
remote: error: denying non-fast-forward refs/heads/main (you should pull first)
 ! [remote rejected] main -> main (non-fast-forward)
remote: error: denying ref deletion for refs/heads/fix/price
 ! [remote rejected] fix/price (deletion prohibited)
```

## Client hooks are not protection

A `pre-push` hook on your computer is only a reminder: everyone can skip it with `--no-verify`, and hooks are not cloned. Rules that must hold belong on the **server**.

## Common mistakes

- A required check whose name changed or that no longer runs. The pull request waits forever at "Expected".
- Leaving admins out. Most accidents happen to people with many rights.
- So many rules that the team looks for ways around them.
- Protecting `main` but not `release/*`, or the tags that start a deployment.

---

← [Pull requests and code review](04-pull-requests-and-code-review.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git interview questions (my addition)](06-interview-questions.md) →

# Git hooks

> Part of **Advanced commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

A **hook** is a script that Git starts by itself at a certain moment: before a commit, after a merge, before a push. If a "pre" hook ends with an error (exit code other than 0), Git **stops** the action.

Teams use hooks to catch cheap mistakes early: badly formatted code, a forgotten `debugger`, a bad commit message, a secret in a file.

## Where hooks live

Each repository has a `.git/hooks` folder with example files. They end in `.sample`, so they are off.

```bash
git init -q shop && cd shop
ls .git/hooks | head -4
```

```text
applypatch-msg.sample
commit-msg.sample
fsmonitor-watchman.sample
post-update.sample
```

A hook works when all three are true:

1. The file has the **exact name**, without an extension: `pre-commit`, not `pre-commit.sh`.
2. It is **executable** (`chmod +x`).
3. Its first line names the program: `#!/bin/sh`, `#!/usr/bin/env node`, `#!/usr/bin/env python3`.

## The hooks you will meet

| Hook | Where | Runs | Can stop it? | Typical use |
|---|---|---|---|---|
| `pre-commit` | Your machine | Before the commit is made | Yes | Lint and format staged files |
| `prepare-commit-msg` | Your machine | Before the editor opens | Yes | Put the ticket number in the message |
| `commit-msg` | Your machine | After you wrote the message | Yes | Check the message format |
| `post-commit` | Your machine | After the commit | No | Notification |
| `pre-push` | Your machine | Before data is sent | Yes | Run fast tests |
| `pre-rebase` | Your machine | Before a rebase | Yes | Protect shared branches |
| `post-merge`, `post-checkout` | Your machine | After a pull or a switch | No | Install changed packages |
| `pre-receive` | **Server** | When a push arrives | Yes, the whole push | Company rules |
| `update` | **Server** | Once for each branch pushed | Yes, that branch | Rules per branch |
| `post-receive` | **Server** | After the push is saved | No | Deploy, send a message |

## pre-commit: stop bad code

This hook refuses a commit that adds a `debugger` line in a JavaScript file.

```bash
cat > .git/hooks/pre-commit <<'EOF'
#!/bin/sh
# Look only at lines that are ADDED in STAGED js files
if git diff --cached -U0 -- '*.js' | grep '^+.*debugger'; then
  echo "pre-commit: remove the debugger line above."
  exit 1
fi
EOF
chmod +x .git/hooks/pre-commit

echo "debugger; total();" > cart.js
git add cart.js
git commit -m "Add cart" || true
```

```text
+debugger; total();
pre-commit: remove the debugger line above.
```

Fix it and try again:

```bash
echo "total();" > cart.js
git add cart.js
git commit -m "Add cart"
```

```text
[main (root-commit) 92aa…] Add cart
 1 file changed, 1 insertion(+)
 create mode 100644 cart.js
```

Check **staged** content (`git diff --cached`), not the files on disk. They can be different.

## commit-msg: check the message

Git passes the path of the message file as the first argument, `$1`.

```bash
cat > .git/hooks/commit-msg <<'EOF'
#!/bin/sh
first=$(head -n 1 "$1")
if ! echo "$first" | grep -Eq '^(feat|fix|docs|test|chore): .{5,}'; then
  echo "commit-msg: start with feat:, fix:, docs:, test: or chore:"
  echo "  you wrote: $first"
  exit 1
fi
EOF
chmod +x .git/hooks/commit-msg

git commit --allow-empty -m "changes" || true
git commit --allow-empty -m "fix: round the cart total"
```

```text
commit-msg: start with feat:, fix:, docs:, test: or chore:
  you wrote: changes
[main 3cbf…] fix: round the cart total
```

## Share hooks with the team

`.git/hooks` is **not** part of the repository, so a clone does not contain your hooks. That is also safer: otherwise a stranger's repository could run code on your machine as soon as you commit.

### core.hooksPath

Put the hooks in a normal folder, commit it, and tell Git to look there.

```bash
mkdir .githooks
mv .git/hooks/pre-commit .git/hooks/commit-msg .githooks/
git config core.hooksPath .githooks
git add .githooks
git commit -m "chore: share git hooks"
git commit --allow-empty -m "oops" || true
```

```text
[main 1b52…] chore: share git hooks
 2 files changed, 13 insertions(+)
 create mode 100755 .githooks/commit-msg
 create mode 100755 .githooks/pre-commit
commit-msg: start with feat:, fix:, docs:, test: or chore:
  you wrote: oops
```

Each person runs `git config core.hooksPath .githooks` **once** after cloning. Now `.git/hooks` is ignored completely.

### Hooks in the config (new Git versions)

Recent Git versions (these notes use 2.56) can also define hooks as config lines. Then one event can have **several** hooks, and `--global` gives one to all your repositories. Check `git help hook` to see if yours has it.

```bash
git config set hook.todo-check.command 'echo "todo-check ran"'
git config set --append hook.todo-check.event pre-commit
git hook list pre-commit
git commit --allow-empty -m "test: try a config hook"
```

```text
todo-check
hook from hookdir
todo-check ran
[main f0f4…] test: try a config hook
```

The hook file from the hooks folder runs last. `git hook run pre-commit` starts the hooks by hand, without a commit.

## Tools that manage hooks

Writing shell scripts is fine for one or two checks. For more, use a tool.

### Husky (Node projects)

```bash
# no-run  (needs npm and network)
npm install --save-dev husky
npx husky init          # creates .husky/pre-commit and a "prepare" script in package.json
echo "npm test" > .husky/pre-commit
```

The `prepare` script runs on `npm install`, so teammates get the hooks without an extra step. Husky itself uses `core.hooksPath`. People often add **lint-staged**, which runs ESLint or Prettier only on staged files, so the hook stays fast.

### pre-commit (any language)

**pre-commit** is a Python program, but it checks projects in any language. It needs a file `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0               # a fixed version; "pre-commit autoupdate" moves it
    hooks:
      - id: trailing-whitespace
      - id: check-yaml
      - id: check-added-large-files
      - id: detect-private-key
```

```bash
# no-run  (needs pip and network)
pip install pre-commit
pre-commit install            # each person, once per clone
pre-commit run --all-files    # good for the first time, and in CI
```

| | `core.hooksPath` | Husky | pre-commit |
|---|---|---|---|
| Needs | Nothing | Node | Python |
| Setup per person | One config command | Automatic with `npm install` | `pre-commit install` |
| Ready-made checks | No | No, you call your own tools | **Many** |
| Best for | Small or shell-only checks | JavaScript projects | Mixed or Python projects |

## Hooks are not security

Anyone can skip the local hooks:

```bash
git commit --allow-empty --no-verify -m "skipped the checks" | tail -1
```

```text
[main 2fbf…] skipped the checks
```

`--no-verify` skips `pre-commit` and `commit-msg`. So run the same checks **again in CI**, and protect the main branch there. Local hooks give fast feedback; CI is the rule.

## Server-side hooks

On your own server the hook goes in the `hooks` folder of the bare repository, and the person who pushes can't skip it. This one refuses direct pushes to `main`:

```bash
cd ..
git init -q --bare server.git
cat > server.git/hooks/update <<'EOF'
#!/bin/sh
# arguments: branch, old commit, new commit
if [ "$1" = "refs/heads/main" ]; then
  echo "main is protected. Push a branch and ask for a review."
  exit 1
fi
EOF
chmod +x server.git/hooks/update
cd shop
git push ../server.git main 2>&1 | grep -v '^To' || true
git push ../server.git main:refs/heads/feature/hooks 2>&1 | tail -1
```

```text
remote: main is protected. Push a branch and ask for a review.        
remote: error: hook declined to update refs/heads/main        
 ! [remote rejected] main -> main (hook declined)
error: failed to push some refs to '../server.git'
 * [new branch]      main -> feature/hooks
```

On GitHub.com you can't install such scripts. Use **branch protection or rulesets**, Actions and webhooks instead.

## Common mistakes

- **The hook does nothing.** Wrong name, an extension, or not executable. Git prints a hint if the file is not executable.
- **Slow hooks.** If a commit takes 30 seconds, people use `--no-verify`. Keep `pre-commit` to a few seconds; put long tests in CI.
- **A hook that changes files but does not stage them.** The commit then has the old text. Run `git add` on them again, or use lint-staged.
- **Windows line endings** in the script break its first line. Add `.githooks/* text eol=lf` to `.gitattributes`.
- **Turning on hooks from an unknown project** without reading them. They run with your rights.

---

← [Git tags and releases](04-git-tags-and-releases.md) | [Section overview](README.md) · [Quick view](notes.md) | [Patches](06-git-patches.md) →

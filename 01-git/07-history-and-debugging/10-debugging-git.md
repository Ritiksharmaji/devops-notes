# Debugging Git itself

> Part of **History and debugging** (GeeksforGeeks Git tutorial). Notes are in my own words.

Sometimes your code is fine and **Git** behaves strangely: it is slow, asks for a password, uses the wrong name, or complains about a broken object. These tools show what Git is really doing.

## Start with the simple questions

```bash
git init -q shop && cd shop
echo "v1" > app.txt && git add . && git commit -qm "First"
git version
git status
git rev-parse --show-toplevel
```

```text
On branch main
nothing to commit, working tree clean
/home/asha/work/shop
```

(I left the version line out; yours will differ anyway.)

`rev-parse --show-toplevel` shows which repository you are in. A forgotten `git init` in your home folder explains many strange results.

## Where does this setting come from?

```bash
git config set --local user.email asha@work.example
git config list --show-origin --show-scope | grep email
git config get --show-origin user.email
```

```text
global	file:/home/asha/.gitconfig	user.email=asha@example.com
local	file:.git/config	user.email=asha@work.example
file:.git/config	asha@work.example
```

The last one wins: local beats global, global beats system. To run a command **without** a suspicious setting, override it once: `git -c core.pager=cat log`.

## GIT_TRACE: what is Git running?

Set the variable for one command. The output goes to stderr:

```bash
git config --global alias.last "log -1 --oneline"
GIT_TRACE=1 git last 2>&1 | sed -E 's/^[0-9:.]+ +//'
```

```text
git.c:815               trace: exec: git-last
run-command.c:673       trace: run_command: git-last
git.c:453               trace: alias expansion: last => log -1 --oneline
git.c:888               trace: exec: git log -1 --oneline
run-command.c:673       trace: run_command: git log -1 --oneline
run-command.c:765       trace: start_command: /opt/homebrew/opt/git/libexec/git-core/git log -1 --oneline
git.c:506               trace: built-in: git log -1 --oneline
30bdf9d (HEAD -> main) First
```

You see that the alias became `git log -1 --oneline`. In the same way you see hooks, credential helpers and the exact `ssh` command.

| Variable | Shows |
|---|---|
| `GIT_TRACE=1` | Commands, aliases, hooks, helper programs |
| `GIT_TRACE_SETUP=1` | Which folder and repository Git uses |
| `GIT_TRACE_PERFORMANCE=1` | Time of each step |
| `GIT_TRACE_PACKET=1` | The talk with the server |
| `GIT_CURL_VERBOSE=1` | HTTP details |
| `GIT_SSH_COMMAND="ssh -v"` | SSH details: which key is offered |
| `GIT_TRACE2_EVENT=/path/file` | Everything as JSON, for tools |

A value of `1` prints to the terminal. An **absolute path** writes to that file: `GIT_TRACE=/tmp/git.log git push`.

**Before you post a trace in a chat or an issue, read it.** Git hides the usual login headers, but addresses, user names and tokens inside a URL can still be there.

## Slow Git

```bash
GIT_TRACE_PERFORMANCE=1 git status 2>&1 | grep performance | sed -E 's/^.*performance: +//' | sort -rn | head -4
```

```text
0.023113000 s: git command: git status
0.004338000 s:  read cache .git/index
0.000988000 s:  diff-index
0.000507000 s:  refresh index
```

The slowest steps come first here; the top line is usually the whole command. Then check the size of the repository:

```bash
git count-objects -vH
```

```text
count: 3
size: 12.00 KiB
in-pack: 0
packs: 0
size-pack: 0 bytes
prune-packable: 0
garbage: 0
size-garbage: 0 bytes
```

| Sign | Try |
|---|---|
| `git status` slow | Is `node_modules` ignored? `core.fsmonitor`, `core.untrackedCache` |
| Many loose objects (`count`) | `git maintenance run` |
| `size-pack` is huge | Big files in history: Git LFS, `git filter-repo` |
| Clone slow | `git clone --filter=blob:none` |

`git maintenance start` runs the clean-up in the background from now on. More in [Advanced usage and fixes](../09-advanced-usage-and-fixes/README.md).

## Connection and login problems

```bash
# no-run  (needs network and an account)
ssh -T git@github.com                         # which account does GitHub see?
GIT_SSH_COMMAND="ssh -v" git fetch            # which key is used?
GIT_CURL_VERBOSE=1 git ls-remote origin       # HTTPS details
git ls-remote origin                          # can I read the server at all?
```

`git ls-remote` is the best first test: it only reads the list of branches and changes nothing.

```bash
git ls-remote ../does-not-exist || true
```

```text
fatal: '../does-not-exist' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

The text "make sure you have the correct access rights and the repository exists" covers both cases. So check the address with `git remote -v`, then your key or token.

## git fsck: is the repository healthy?

Every object is named after the hash of its content. So Git can check that nothing has changed on the disk:

```bash
git fsck --no-progress && echo "healthy"
```

```text
healthy
```

Let's break one object, like a bad disk would:

```bash
BLOB=$(git rev-parse HEAD:app.txt)
FILE=".git/objects/$(echo "$BLOB" | cut -c1-2)/$(echo "$BLOB" | cut -c3-)"
cp "$FILE" ../backup-object
chmod u+w "$FILE" && echo "garbage" > "$FILE"
git fsck --no-progress || true
```

```text
error: inflate: data stream error (incorrect header check)
error: unable to unpack header of .git/objects/62/6799f0f85326a8c1fc522db584e86cdfccd51f
error: 626799f0f85326a8c1fc522db584e86cdfccd51f: object corrupt or missing: .git/objects/62/6799f0f85326a8c1fc522db584e86cdfccd51f
missing blob 626799f0f85326a8c1fc522db584e86cdfccd51f
```

| Message | Meaning | Serious? |
|---|---|---|
| `dangling commit` / `blob` | Nobody points to it | **No**, normal leftovers |
| `missing blob …` | An object is gone | Yes |
| `corrupt loose object`, `hash mismatch` | The content is damaged | Yes |

Repair: get a good copy of the object. The easiest source is another clone:

1. **Copy the whole folder** first, as a backup.
2. Make a fresh clone from the server.
3. Move your unpushed work over: uncommitted files by copying, commits with `git format-patch` or by fetching from the old folder.

If the damaged file is still in your working tree with the same content, Git can write the object again:

```bash
rm -f "$FILE"
git hash-object -w app.txt
git fsck --no-progress && echo "healthy again"
```

```text
626799f0f85326a8c1fc522db584e86cdfccd51f
healthy again
```

A common cause is a repository inside a **sync folder** (iCloud, OneDrive, Dropbox). Two programs change `.git` at the same time. Keep repositories out of such folders and use `git push` as your backup.

## A bug report with everything in it

`git bugreport` writes a text file with your Git version, system and enabled hooks. `git bugreport --diagnose` adds a zip with more details. Read both before you send them.

## Common mistakes

- Deleting files in `.git` because a forum said so. Copy the folder first.
- Panicking because of "dangling" objects. They are normal.
- Forgetting that a variable set with `export GIT_TRACE=1` stays on for the whole terminal. Use `unset GIT_TRACE`.

---

← [Git bisect (my addition)](09-git-bisect.md) | [Section overview](README.md) · [Quick view](notes.md) | [Searching for errors with Git](11-searching-for-errors.md) →

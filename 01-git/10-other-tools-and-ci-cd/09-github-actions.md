# GitHub Actions (my addition)

> Part of **Other tools and CI/CD** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

**GitHub Actions** is the CI/CD system inside GitHub. You put YAML files in **`.github/workflows/`**. An event, such as a push, starts them.

```text
 event (push) --> workflow --> job "test" (a fresh machine) --> step, step, step
                          \--> job "deploy" (another machine), after "test"
```

| Word | Meaning |
|---|---|
| **Workflow** | One YAML file |
| **Event** (`on`) | What starts it: `push`, `pull_request`, `schedule`, `workflow_dispatch` (a button) |
| **Job** | Steps on one machine. Jobs run in parallel, unless you use `needs` |
| **Step** | A command (`run`) or a ready **action** (`uses`) |
| **Runner** | The machine: hosted by GitHub, or your own |

Standard hosted runners are free for public repos. Private repos get a monthly amount of free minutes, depending on the plan.

## A first CI

A tiny project with a test:

```bash
git init -q calc && cd calc
cat > package.json <<'JSON'
{ "name": "calc", "version": "1.0.0", "type": "module", "scripts": { "test": "node --test" } }
JSON
```

```js
// file: sum.js
export const sum = (a, b) => a + b;
```

```js
// file: sum.test.js
import test from "node:test";
import assert from "node:assert/strict";
import { sum } from "./sum.js";

test("adds two numbers", () => {
  assert.equal(sum(2, 3), 5);
});
```

Run it at home first. CI should run the **same command**:

```bash
npm test --silent 2>&1 | grep -E "pass|fail"
```

```text
# pass 1
# fail 0
```

```yaml
# file: .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    strategy:
      matrix:
        node: [22, 24]
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node }}
      - run: npm test
```

```bash
git add . && git commit -qm "Add sum with tests and CI"
git ls-files
```

```text
.github/workflows/ci.yml
package.json
sum.js
sum.test.js
```

Line by line:

- **`on`**: pushes to `main`, and every pull request.
- **`permissions`**: the automatic `GITHUB_TOKEN` may only read. Give a job more only if it needs more.
- **`concurrency`**: a new push stops the old run of the same branch.
- **`matrix`**: the job runs twice, once per Node version.
- **`checkout`**: the runner starts **empty**. Without this step there is no code. It fetches only the last commit; add `fetch-depth: 0` if you need the full history or tags.
- If your project has packages, add `cache: npm` under `with`, and a step `npm ci` before the test.

Then make the check **required**: Settings → Rules (or Branches) → `main` → require status checks. Now red code can't be merged.

## Jobs after jobs

```yaml
name: Deploy
on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v6
      - run: ./deploy.sh
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
```

An **environment** can have its own secrets and can wait for a person to approve. Each job has a new machine, so pass files with `actions/upload-artifact` and `actions/download-artifact`.

## Secrets

Settings → Secrets and variables → Actions. GitHub hides the values in logs. Workflows from **forks** don't get your secrets on `pull_request`.

For AWS, Azure or Google Cloud, use **OIDC**: the workflow gets a short-lived login, and you store no key at all.

## Safety rules

**1. Never put text from outside directly into `run`.** A pull request title can contain shell commands:

```yaml
steps:
  # wrong: the title becomes part of the script
  - run: echo "${{ github.event.pull_request.title }}"

  # right: it is only a value
  - run: echo "$TITLE"
    env:
      TITLE: ${{ github.event.pull_request.title }}
```

You can see the problem in a normal shell. The "wrong" way builds a script from the text:

```bash
TITLE='hi"; echo "I run my own command'
echo "--- wrong"; bash -c "echo \"$TITLE\""
echo "--- right"; TITLE="$TITLE" bash -c 'echo "$TITLE"'
```

```text
--- wrong
hi
I run my own command
--- right
hi"; echo "I run my own command
```

**2. Pin actions of others.** A tag like `@v3` can be moved to bad code. For actions from people you don't fully trust, use the full commit hash: `uses: someone/action@<40 characters> # v3.1.0`. Dependabot can update them.

**3. Be careful with `pull_request_target`.** It has your secrets. Never check out and run a stranger's code there.

**4. No own runners for public repos.** Strangers could run code on your machine.

## Compared with the others

| | GitHub Actions | GitLab CI/CD | Jenkins |
|---|---|---|---|
| File | `.github/workflows/*.yml` | `.gitlab-ci.yml` | `Jenkinsfile` |
| Order | `needs` between jobs | `stages`, and `needs` | `stages` |
| Hosting | GitHub, or own runners | GitLab, or own runners | You, always |
| Reuse | Actions, reusable workflows | `include`, components | Plugins, shared libraries |
| Good when | Code is on GitHub | Code is on GitLab | Special needs, private networks |

## Common mistakes

- The workflow doesn't start: file not in `.github/workflows/`, YAML indentation, or the event has another branch name (`master`).
- "Works on my machine": another Node version, or a file you forgot to commit.
- A push made with `GITHUB_TOKEN` doesn't start a new `push` workflow. That is on purpose, to stop endless loops.
- `schedule` uses UTC and runs only from the default branch.

---

← [GitHub with Claude](08-github-with-claude.md) | [Section overview](README.md) · [Quick view](notes.md)

---

← [GitHub with Claude](08-github-with-claude.md) | [Section overview](README.md) · [Quick view](notes.md)

# Pipeline security (my addition)

> Part of **CI/CD** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Why attackers like pipelines

A pipeline has the keys to production, runs code from many strangers (packages, actions, plugins), and few people read its logs. Breaking into it is often easier than breaking into the application. This is called a **supply-chain attack**.

Two real cases:

| When | What happened |
|---|---|
| **March 2025**, `tj-actions/changed-files` (CVE-2025-30066) | Attackers moved many version **tags** to a bad commit that printed CI secrets into the logs. More than 23,000 repositories used the action |
| **March 2026**, `aquasecurity/trivy-action` | With stolen credentials, attackers moved 76 of 77 version tags to malware that steals credentials. A **security scanner** was the way in |

In both cases, workflows with `uses: action@v1` ran the bad code at once, without any change in their own repository. Workflows that had pinned a good **commit SHA** kept running the good code.

## 1. Pin actions to a commit SHA

A Git **tag** can be moved to another commit. A full 40-character **SHA** can't.

```yaml
- uses: actions/checkout@v7                                                   # can change under you
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1     # fixed
```

Find the SHA of a release yourself:

```bash
git ls-remote https://github.com/actions/checkout refs/tags/v7.0.1
```

```text
3d3c42e5aac5ba805825da76410c181273ba90b1	refs/tags/v7.0.1
```

If the output also has a line that ends in `^{}`, use that one: it is the commit behind an annotated tag.

Pinned versions get old, so let **Dependabot** (or Renovate) open update pull requests. It changes the SHA and the comment together:

```yaml
# file: .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    cooldown:
      default-days: 7        # wait a week; bad releases are usually found by then
```

An organization can also **require** SHA pinning, and allow only chosen actions, in the Actions settings.

## 2. Script injection

`${{ ... }}` is replaced in the text **before** the shell runs. A pull request title is written by a stranger. So this is a hole:

```yaml
- run: echo "Title is ${{ github.event.pull_request.title }}"     # BAD
```

See why, with a harmless simulation. `sed` plays the role of GitHub's text replacement:

```bash
TITLE='x"; echo "I am the attacker, running as $(whoami)"; echo "'
template='echo "Title is @@TITLE@@"'
echo "$template" | python3 -c 'import sys; print(sys.stdin.read().replace("@@TITLE@@", sys.argv[1]), end="")' "$TITLE" > step.sh
cat step.sh
echo "--- run:"
bash step.sh
```

```text
echo "Title is x"; echo "I am the attacker, running as $(whoami)"; echo ""
--- run:
Title is x
I am the attacker, running as asha

```

The title became **code**. Now the safe way: pass the value as an environment variable, and the shell treats it as plain data.

```bash
export TITLE
bash -c 'echo "Title is $TITLE"'
```

```text
Title is x"; echo "I am the attacker, running as $(whoami)"; echo "
```

In a workflow:

```yaml
- env:
    TITLE: ${{ github.event.pull_request.title }}
  run: echo "Title is $TITLE"          # GOOD
```

Never put these directly in `run:`: titles, bodies, comments, **branch names**, commit messages.

## 3. Untrusted pull requests

| Trigger | Runs which workflow file | Secrets? | Safe to run the PR's code? |
|---|---|---|---|
| `pull_request` from a fork | From the pull request | **No**, read-only token | Yes |
| `pull_request_target` | From the base branch | **Yes** | **No** |

`pull_request_target` is meant for jobs like adding a label. If it checks out and runs the pull request's code (even `npm ci`, which runs install scripts), a stranger gets your secrets. Recent versions of `actions/checkout` refuse this dangerous checkout by default, but the rule stays: **secrets and untrusted code never in the same job**.

Also turn on "require approval" for workflow runs from outside contributors.

## 4. Least privilege

- `permissions: contents: read` at the top of every workflow, more only per job.
- **OIDC** and short-lived roles instead of stored keys ([topic 3](03-secrets-and-oidc-to-aws.md)).
- Production secrets only in the `production` **environment**, with a reviewer.
- No self-hosted runners on public repositories.
- Protect `.github/workflows/` with **CODEOWNERS**, so that a pipeline change needs a review by the platform team.

## 5. Scan, in the right place

| Check | Finds | Examples |
|---|---|---|
| **Secret scanning** | Keys in Git | GitHub push protection, Gitleaks |
| **SCA** (dependencies) | Known holes in packages | Dependabot, `npm audit`, Trivy |
| **SAST** (your code) | Injection and similar bugs | CodeQL, Semgrep |
| **IaC scan** | Open security groups, public buckets | Checkov, Trivy |
| **Image scan** | Holes in the base image | Trivy, Amazon ECR scanning |
| **DAST** (running app) | Problems visible from outside | OWASP ZAP |
| **Workflow lint** | The problems on this page | zizmor, actionlint |

Start by failing the build only on **critical and high findings that have a fix**. If you block on everything, people learn to ignore the scanner.

**A secret reached Git?** Deleting the line is not enough; it is in the history. **Revoke and replace the key first**, then clean up.

## 6. Know what you ship

| Term | Meaning |
|---|---|
| **SBOM** | List of everything inside the artifact, like the ingredients on a food packet |
| **Signature** | Proof of who made it (Cosign / Sigstore) |
| **Provenance** | Signed statement: "built from this commit by this workflow" |
| **SLSA** | Levels that describe how well the build is protected |

GitHub can make provenance with an action, and anyone can check it with `gh attestation verify`.

```yaml
permissions:
  contents: read
  id-token: write
  attestations: write
steps:
  - uses: actions/attest-build-provenance@4d101475d8b20a2381f78447822ac1eab6504dd8 # v4.2.2
    with:
      subject-path: dist/app.tgz
```

## Checklist

- [ ] All third-party actions pinned to a full SHA, with Dependabot
- [ ] `permissions:` in every workflow
- [ ] No `${{ github.event... }}` inside `run:`
- [ ] No `pull_request_target` with a checkout of the pull request
- [ ] OIDC, and no long-lived cloud keys
- [ ] `main` protected: review and green checks needed
- [ ] Production environment with approval
- [ ] Lock file committed, `npm ci` used
- [ ] Secret scanning with push protection on

## Common mistakes

- Pinning to a **short** SHA or a branch. Only the full 40 characters count.
- Trusting an action because it has many stars, or because it is a security tool.
- One "admin" token shared by all repositories.
- Printing the environment (`env`, `printenv`) to debug a build.

---

← [Deployment strategies and rollback](06-deployment-strategies-and-rollback.md) | [Section overview](README.md) · [Quick view](notes.md)

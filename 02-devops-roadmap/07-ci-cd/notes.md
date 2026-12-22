# CI/CD — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [What is CI/CD](01-what-is-ci-cd.md) | Small changes, tested and released by the same pipeline every time |
| 2 | [GitHub Actions](02-github-actions.md) | Event → workflow → jobs (parallel, fresh machines) → steps |
| 3 | [Secrets and OIDC](03-secrets-and-oidc-to-aws.md) | A signed token instead of a stored AWS key |
| 4 | [Jenkins](04-jenkins.md) | Self-hosted controller + agents, pipeline in a `Jenkinsfile` |
| 5 | [Full pipeline](05-full-pipeline-node-api.md) | Test, build once, scan, push, staging, approve, production |
| 6 | [Deployment strategies](06-deployment-strategies-and-rollback.md) | Rolling, blue/green, canary, and how to go back |
| 7 | [Pipeline security](07-pipeline-security.md) | Pin SHAs, small permissions, no untrusted code near secrets |

## Cheat sheet

```bash
# no-run  (templates)
gh workflow list
gh workflow run deploy.yml -f env=staging
gh run list --limit 5
gh run watch
gh run view --log-failed
gh run rerun --failed RUN_ID
gh secret set DEPLOY_WEBHOOK --env production
gh variable set AWS_REGION --body ap-south-1
git ls-remote https://github.com/actions/checkout refs/tags/v7.0.1   # SHA of a tag
```

```yaml
name: CI
on:
  pull_request:
  push: { branches: [main] }
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - run: npm test
```

## Three terms

| Term | Ends at |
|---|---|
| Continuous integration | Merged and tested |
| Continuous delivery | Ready; a person presses the button |
| Continuous deployment | In production by itself |

## Which strategy when

| Situation | Strategy |
|---|---|
| Normal service | Rolling |
| Need instant rollback, can pay double for an hour | Blue/green |
| Much traffic and good metrics | Canary |
| New feature for some users | Feature flag |
| Only one copy may run | Recreate |

## GitHub Actions words

| Thing | Remember |
|---|---|
| Job | New empty machine; parallel unless `needs:` |
| Cache | Speeds up; may be missing |
| Artifact | A result you keep |
| Environment | Approval + its own secrets |
| `$GITHUB_OUTPUT` | Pass values to other steps and jobs |
| Matrix | Same job, many versions; max 256 jobs |

## Traps to remember

- Files don't move between jobs by themselves.
- Build **once**. Production gets the image that staging tested.
- Tag with the commit SHA, never deploy `latest`.
- An action tag can be moved to bad code. Pin the full SHA.
- `${{ github.event... }}` inside `run:` = script injection. Use `env:`.
- `pull_request_target` + checkout of the pull request = leaked secrets.
- OIDC needs `id-token: write`, and the trust policy must check `sub`.
- With `environment:`, `sub` has the environment, not the branch. Repositories made after 15 July 2026 also have ID numbers in `sub`.
- Jenkins: no builds on the controller; single quotes around `sh` with secrets.
- Rolling back code does not roll back the database.

### One line to remember

**Build once, test it, ship the same thing everywhere in small steps, and always know the way back.**

## Practice questions

**1. Continuous delivery or continuous deployment: what is the difference?**

<details><summary>Answer</summary>

Delivery: each good change is ready for production, but a person decides when. Deployment: each good change goes to production automatically.

</details>

**2. Why is OIDC better than an AWS access key in GitHub secrets?**

<details><summary>Answer</summary>

There is no stored key to leak. GitHub gives the job a signed token, AWS checks `aud` and `sub`, and returns credentials that end after about an hour and work only for the allowed repository and branch or environment.

</details>

**3. Job `build` creates `dist/`, but job `deploy` says the folder is missing. Why?**

<details><summary>Answer</summary>

Every job runs on a new machine. Upload `dist/` as an artifact and download it in `deploy`, with `needs: build`. For containers, push the image to a registry.

</details>

**4. Why pin `actions/checkout` to a SHA when the tag is easier to read?**

<details><summary>Answer</summary>

A tag can be moved to other code; a full SHA can't. In the attacks on `tj-actions/changed-files` (2025) and `trivy-action` (2026), attackers moved the tags. Keep the version as a comment and let Dependabot update both.

</details>

**5. The pipeline is green, but users still see the old version. What was missing?**

<details><summary>Answer</summary>

It did not wait for the rollout, or the smoke test checked only status 200, which the old version also gives. Wait for service stability and compare the version in `/health` with the deployed tag.

</details>

**6. Blue/green or canary?**

<details><summary>Answer</summary>

Blue/green switches all users at once and can switch back at once; it needs double capacity for a while. Canary shows the new version to a small share first, so a bug hits few users, but it needs enough traffic and metrics per version.

</details>

**7. Why should a Jenkins controller have zero executors?**

<details><summary>Answer</summary>

A build on the controller can read Jenkins' own files, including credentials and other jobs, and can slow down or break the server. Builds belong on agents, best on temporary ones.

</details>

**8. How do you rename a database column without downtime?**

<details><summary>Answer</summary>

Expand and contract: add the new column and write to both, fill the old rows and read the new one, then drop the old column in a later release. At each step both the old and the new code work.

</details>

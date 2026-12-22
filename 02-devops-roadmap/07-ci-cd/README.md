# CI/CD

GeeksforGeeks DevOps roadmap — section 07. Notes are in my own words.

The roadmap only mentions CI/CD in one line, so this whole section is my addition: it is the daily work of most DevOps jobs. It explains the ideas, then GitHub Actions with login to AWS without stored keys, then Jenkins. A complete pipeline takes a Node API from pull request to production, and the last two topics cover safe releases and the security of the pipeline itself.

**What was tested:** the Bash, JWT, script-injection and blue/green examples were run. The GitHub Actions workflows were checked for YAML syntax only, and the Jenkinsfile, the Node app and the AWS commands were **not run**, because they need accounts or tools that are not in my test setup. Action versions and SHAs are from December 2026.

## Topics

- [x] What is CI/CD → [`01-what-is-ci-cd.md`](01-what-is-ci-cd.md)
- [x] GitHub Actions → [`02-github-actions.md`](02-github-actions.md)
- [x] Secrets, and OIDC to AWS → [`03-secrets-and-oidc-to-aws.md`](03-secrets-and-oidc-to-aws.md)
- [x] Jenkins → [`04-jenkins.md`](04-jenkins.md)
- [x] A full pipeline for a Node API → [`05-full-pipeline-node-api.md`](05-full-pipeline-node-api.md)
- [x] Deployment strategies and rollback → [`06-deployment-strategies-and-rollback.md`](06-deployment-strategies-and-rollback.md)
- [x] Pipeline security → [`07-pipeline-security.md`](07-pipeline-security.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

# Jenkins (my addition)

> Part of **CI/CD** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What it is

**Jenkins** is a free, open-source automation server that **you** host. It is older than all the hosted tools, very flexible, and still common in large companies. Everything beyond the basics comes from **plugins** (Git, Docker, Slack and so on).

| Jenkins | GitHub Actions |
|---|---|
| You install, update and back up | GitHub does it |
| Works fully inside a private network | Needs internet or self-hosted runners |
| Any Git server | GitHub |
| `Jenkinsfile` in Groovy syntax | YAML |
| Plugins | Actions |
| Agents | Runners |
| Credentials store | Secrets and OIDC |

Choose Jenkins when the company already has it, or when rules say that builds must stay in-house. For a new project on GitHub, Actions is less work.

## Architecture

```text
              +------------------+
 webhook ---> |   Controller     |  web UI, job config, queue, credentials
              | (executors = 0)  |
              +---+----------+---+
                  |          |
          SSH or inbound   Docker / Kubernetes
                  |          |
            +-----+----+  +--+----------------+
            | agent    |  | temporary agent   |
            | "linux"  |  | (container, dies  |
            |          |  |  after the build) |
            +----------+  +-------------------+
```

| Part | Job |
|---|---|
| **Controller** | The brain: schedules builds, shows the UI, keeps config in `JENKINS_HOME`. Old name: master |
| **Agent** | A machine that does the build. Old name: slave |
| **Executor** | One slot on an agent. Two executors = two builds at the same time |
| **Label** | A tag on agents, so a job can ask for `linux` or `docker` |
| **Workspace** | The build folder on the agent |

**Don't build on the controller.** A build there can read the files of Jenkins itself, including the credentials. Set the built-in node's executors to **0** and use agents. Temporary agents (Docker, Kubernetes, EC2) are best: clean every time.

## Running it

Jenkins is a Java program. Current versions need **Java 21 or 25**; older guides with Java 11 or 17 no longer work. There are two release lines: **weekly**, and **LTS**, which is the one for real use.

```bash
# no-run  (a large image that is not in my test setup)
docker run -d --name jenkins \
  -p 127.0.0.1:8080:8080 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts-jdk21
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

- Port 8080 is the UI. Port 50000 is only for inbound agents.
- **All** data is in `jenkins_home`. Back up that volume.
- Many guides mount `/var/run/docker.sock` into Jenkins. Whoever controls that socket is **root on the host**. Prefer a separate Docker agent.

## The Jenkinsfile

Two styles exist. **Declarative** starts with `pipeline { }`, has a fixed structure, and is the one to use. **Scripted** starts with `node { }` and is free Groovy code; you will see it in old projects.

Keep the `Jenkinsfile` in the repository root. Don't write pipelines in the web UI, where there is no review and no history.

```groovy
// file: Jenkinsfile
pipeline {
  agent none

  options {
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  environment {
    IMAGE = "registry.example.com/shop-api"
  }

  stages {
    stage('Test') {
      options { timeout(time: 15, unit: 'MINUTES') }
      agent {
        docker {
          image 'node:24-alpine'
          label 'docker'
        }
      }
      environment {
        npm_config_cache = "${WORKSPACE}/.npm"
      }
      steps {
        sh 'npm ci'
        sh 'npm run lint'
        sh 'npm test'
      }
    }

    stage('Build and push') {
      when {
        beforeAgent true
        branch 'main'
      }
      agent { label 'docker' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'registry',
                                          usernameVariable: 'REG_USER',
                                          passwordVariable: 'REG_PASS')]) {
          sh '''
            TAG=$(echo "$GIT_COMMIT" | cut -c1-12)
            echo "$REG_PASS" | docker login registry.example.com -u "$REG_USER" --password-stdin
            docker build -t "$IMAGE:$TAG" .
            docker push "$IMAGE:$TAG"
          '''
        }
      }
      post {
        always { sh 'docker logout registry.example.com' }
      }
    }

    stage('Approve') {
      when { branch 'main' }
      options { timeout(time: 1, unit: 'HOURS') }
      steps {
        input message: 'Deploy to production?', submitter: 'release-team'
      }
    }

    stage('Deploy') {
      when {
        beforeAgent true
        branch 'main'
      }
      agent { label 'docker' }
      steps {
        sh './deploy.sh production "$IMAGE:$(echo "$GIT_COMMIT" | cut -c1-12)"'
      }
    }
  }

  post {
    failure { echo "Build ${env.BUILD_NUMBER} failed: ${env.BUILD_URL}" }
  }
}
```

I did not run this file; Jenkins is not in my test setup.

The timeouts are on the **stages**, not on the whole pipeline. A 20-minute limit in the top `options` block would also count the time spent waiting for the approval.

### Reading it

| Part | Meaning |
|---|---|
| `agent none` | No machine for the whole pipeline; each stage asks for its own |
| `agent { docker { ... } }` | Run the stage **inside** a container. Needs the Docker Pipeline plugin |
| `when { branch 'main' }` | Skip the stage on other branches (in a multibranch job) |
| `beforeAgent true` | Check the condition first, so no agent is started for nothing |
| `withCredentials` | Secrets exist only inside this block and are masked in the log |
| `input` | Wait for a person. The `Approve` stage has no agent, so it blocks no machine |
| `post` | `always`, `success`, `failure`, `unstable`, `cleanup` |

### The quotes trap

```groovy
sh "curl -H 'Authorization: Bearer ${TOKEN}' https://api.example.com"   // BAD
sh 'curl -H "Authorization: Bearer $TOKEN" https://api.example.com'     // GOOD
```

With **double** quotes, Groovy puts the secret into the command text, where it can show up in the process list. With **single** quotes, the shell reads it from the environment.

## Jobs

| Type | Use |
|---|---|
| **Multibranch Pipeline** | The normal choice: finds every branch and pull request with a `Jenkinsfile` |
| **Pipeline** | One pipeline, one branch |
| **Freestyle** | Old, click-made. Avoid for new work |

Start builds with a **webhook** from the Git server, not by polling every minute.

**Shared libraries** hold Groovy code that many Jenkinsfiles use: `@Library('acme-pipelines@v3') _`.

## Keeping Jenkins healthy

1. Install only the plugins you need, and update them. Most Jenkins security notices are about plugins.
2. Put the configuration in Git with the **Configuration as Code** (JCasC) plugin.
3. Never open Jenkins to the whole internet without a login and TLS. It holds the keys to production.
4. Give credentials to a **folder**, not to everyone.
5. Test the backup by restoring it.

## Common mistakes

- Running builds on the controller.
- Hundreds of plugins that nobody dares to update.
- An `input` step inside a stage with an agent. The machine waits all night for a click.
- One permanent agent with years of leftovers in its workspace. Use temporary agents, or `cleanWs()` (Workspace Cleanup plugin).

---

← [Secrets and OIDC to AWS](03-secrets-and-oidc-to-aws.md) | [Section overview](README.md) · [Quick view](notes.md) | [A full pipeline for a Node API](05-full-pipeline-node-api.md) →

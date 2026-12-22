# Jobs and CronJobs

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

## What it is and why it exists

A Deployment is for programs that should run **forever**. Some work has an **end**: a database migration, a backup, a report, resizing 10,000 images. Under a Deployment, such a program would be restarted again and again.

- A **Job** runs Pods until the work **succeeds**, then stops.
- A **CronJob** creates a Job **on a schedule**.

```text
CronJob  --(every night at 02:00)-->  Job  -->  Pod  -->  Completed
```

| | Deployment | Job |
|---|---|---|
| Goal | Keep running | Finish |
| Exit code 0 | Restart it | Done |
| `restartPolicy` | `Always` | `Never` or `OnFailure` |
| Example | Web API | Migration, backup, report |

## A simple Job

```bash
kubectl create namespace obj-jobs
```

```yaml
# file: report.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: report
spec:
  backoffLimit: 3                 # retries before the Job fails (default 6)
  activeDeadlineSeconds: 120      # hard time limit for the whole Job
  ttlSecondsAfterFinished: 600    # delete the Job 10 minutes after it ends
  template:
    spec:
      restartPolicy: Never        # required: Never or OnFailure
      containers:
        - name: report
          image: busybox:1.37
          command: ["sh", "-c", "echo 'reading orders'; sleep 2; echo 'report ready'"]
          resources:
            requests: {cpu: 20m, memory: 16Mi}
```

```bash
kubectl apply -f report.yaml -n obj-jobs
kubectl wait --for=condition=Complete job/report -n obj-jobs --timeout=80s
kubectl logs job/report -n obj-jobs
kubectl get jobs,pods -n obj-jobs
```

The Pod stays with the status `Completed`, so you can still read its logs. You don't write a selector: the Job makes its own label (`batch.kubernetes.io/job-name`).

Without `ttlSecondsAfterFinished`, finished Jobs stay until you delete them. Deleting a Job deletes its Pods and logs too.

## When it fails

| `restartPolicy` | On an error | Good because |
|---|---|---|
| `Never` | The Job creates a **new Pod** | Old Pods stay, so you can read their logs |
| `OnFailure` | The container restarts in the **same Pod** | Fewer Pods |

Between tries it waits 10 s, 20 s, 40 s … up to 10 minutes. After `backoffLimit` retries, the Job is **Failed**, and stays so.

```yaml
# file: broken.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: broken
spec:
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: main
          image: busybox:1.37
          command: ["sh", "-c", "echo 'cannot reach the database' >&2; exit 1"]
```

```bash
kubectl apply -f broken.yaml -n obj-jobs
kubectl wait --for=condition=Failed job/broken -n obj-jobs --timeout=80s
kubectl get pods -n obj-jobs -l batch.kubernetes.io/job-name=broken       # two Pods: first try + 1 retry
kubectl logs -n obj-jobs -l batch.kubernetes.io/job-name=broken --prefix
kubectl get job broken -n obj-jobs -o jsonpath='{.status.conditions[?(@.type=="Failed")].reason}{"\n"}'
```

The reason is `BackoffLimitExceeded`. If the time limit was reached, it is `DeadlineExceeded`.

Some errors are not worth a retry. A **podFailurePolicy** can stop at once for a given exit code, and ignore Pods that were only evicted:

```yaml
# file: policy.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: migrate
spec:
  backoffLimit: 4
  podFailurePolicy:
    rules:
      - action: FailJob            # wrong config: don't try again
        onExitCodes:
          operator: In
          values: [42]
      - action: Ignore             # node was drained: does not count as a retry
        onPodConditions:
          - type: DisruptionTarget
  template:
    spec:
      restartPolicy: Never         # needed for podFailurePolicy
      containers:
        - name: main
          image: busybox:1.37
          command: ["sh", "-c", "echo 'bad config'; exit 42"]
```

```bash
kubectl apply -f policy.yaml -n obj-jobs
kubectl wait --for=condition=Failed job/migrate -n obj-jobs --timeout=80s
kubectl get pods -n obj-jobs -l batch.kubernetes.io/job-name=migrate      # only one Pod
```

## Many Pods at once

| Field | Meaning | Default |
|---|---|---|
| `completions` | How many Pods must succeed | 1 |
| `parallelism` | How many may run at the same time | 1 |
| `completionMode: Indexed` | Each Pod gets its own number, from 0 | `NonIndexed` |

| Pattern | Settings |
|---|---|
| One task | Leave both out |
| Fixed number of parts | `completions: 6`, `parallelism: 2`, usually `Indexed` |
| Workers that read a queue | Only `parallelism: 4`; the workers stop when the queue is empty |

With `Indexed`, the number is in the variable `JOB_COMPLETION_INDEX`, so each Pod knows its part:

```yaml
# file: resize.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: resize
spec:
  completions: 6
  parallelism: 2
  completionMode: Indexed
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: worker
          image: busybox:1.37
          command: ["sh", "-c", "echo \"resizing images of part $JOB_COMPLETION_INDEX\"; sleep 1"]
```

```bash
kubectl apply -f resize.yaml -n obj-jobs
kubectl wait --for=condition=Complete job/resize -n obj-jobs --timeout=80s
kubectl logs -n obj-jobs -l batch.kubernetes.io/job-name=resize --prefix --tail=1
kubectl get job resize -n obj-jobs -o jsonpath='done: {.status.succeeded}, parts: {.status.completedIndexes}{"\n"}'
```

## CronJob

```yaml
# file: backup.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup
spec:
  schedule: "0 2 * * *"              # every day at 02:00
  timeZone: "Asia/Kolkata"           # else: the time zone of the controller, often UTC
  concurrencyPolicy: Forbid          # don't start if the last one still runs
  startingDeadlineSeconds: 600       # may start up to 10 minutes late
  successfulJobsHistoryLimit: 3      # default 3
  failedJobsHistoryLimit: 1          # default 1
  jobTemplate:                       # from here on: a normal Job
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: busybox:1.37
              command: ["sh", "-c", "echo \"backup at $(date)\""]
```

Don't wait until 02:00 to test it. Start one run now:

```bash
kubectl apply -f backup.yaml -n obj-jobs
kubectl create job backup-test --from=cronjob/backup -n obj-jobs
kubectl wait --for=condition=Complete job/backup-test -n obj-jobs --timeout=80s
kubectl logs job/backup-test -n obj-jobs
kubectl get cronjob backup -n obj-jobs
```

### Schedule

```text
┌ minute (0-59)
│ ┌ hour (0-23)
│ │ ┌ day of month (1-31)
│ │ │ ┌ month (1-12)
│ │ │ │ ┌ day of week (0-6, 0 = Sunday)
* * * * *
```

| Schedule | Runs |
|---|---|
| `*/15 * * * *` | Every 15 minutes |
| `0 9 * * 1-5` | 09:00, Monday to Friday |
| `30 1 1 * *` | 01:30 on the 1st of each month |
| `@hourly`, `@daily`, `@weekly` | Short forms |

`TZ=` or `CRON_TZ=` inside `schedule` is refused. Use `timeZone`.

### concurrencyPolicy

| Value | If the last run is still going |
|---|---|
| `Allow` (default) | Start another one next to it |
| `Forbid` | Skip this run |
| `Replace` | Stop the old one, start the new one |

### Pause it

```bash
kubectl patch cronjob backup -n obj-jobs -p '{"spec":{"suspend":true}}'
kubectl get cronjob backup -n obj-jobs         # SUSPEND is True
```

When you switch it on again without a `startingDeadlineSeconds`, the last missed run starts immediately.

## Make the work repeatable

Kubernetes tries to run each job once, but it can't promise it. In rare cases a run happens **twice**, or not at all. So the work must be **idempotent**, which means that a second run does no harm:

- Write "insert if it does not exist", not a blind insert.
- Use the date in the backup file name.
- Save progress, so a retry does not start from zero.

## Common mistakes

- **`restartPolicy: Always`**, or leaving it out. A Job refuses this.
- **A sidecar in `containers`** that never ends, so the Job never completes. Use a [native sidecar](05-multiple-containers-in-a-pod.md).
- **Schedule in the wrong time zone.** `0 2 * * *` in UTC is 07:30 in India.
- **`startingDeadlineSeconds` under 10.** The controller looks only every 10 seconds, so a run may be skipped.
- **Default `Allow` with a slow job.** Runs pile up. Use `Forbid`.
- **Changing a Job's template.** Most fields are fixed. Delete the Job and create it again.
- **CronJob names over 52 characters.** They are refused, because Kubernetes adds 11 more for the Job name.
- **No alert.** A failed nightly backup makes no noise. Monitor failed Jobs.

Many tutorials say that a CronJob stops for good after 100 missed runs. The current docs say something else: it records a `TooManyMissedTimes` warning and still starts the most recent missed run.

## Clean up

```bash
kubectl delete namespace obj-jobs
```

---

← [Deployments](11-deployments.md) | [Section overview](README.md) · [Quick view](notes.md) | [DaemonSets (my addition)](13-daemonsets.md) →

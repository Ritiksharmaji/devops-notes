# Bash scripting for operations

> Part of **Monitoring** (GeeksforGeeks AWS tutorial, section 13). Notes are in my own words.

## Why Bash

Bash is on nearly every Linux server, in CI jobs, in EC2 user data and in AWS CloudShell. It is the right tool to **join commands together**: call the AWS CLI, check the answer, do the next step.

When a script gets longer than about 100 lines, needs real data structures, or handles many errors, change to Python with boto3.

## The first lines of every script

```bash
#!/usr/bin/env bash
set -euo pipefail
```

| Part | Effect | Without it |
|---|---|---|
| `#!/usr/bin/env bash` | Run with Bash | It may run in another shell |
| `-e` | Stop at the first command that fails | The script goes on after an error |
| `-u` | An unset variable is an error | `rm -rf "$DIR/"` with empty `DIR` becomes `rm -rf /` |
| `-o pipefail` | A pipe fails if any part fails | `aws … \| sort` looks fine although `aws` failed |

Run it with `bash script.sh`, or `chmod +x script.sh` and `./script.sh`.

`-e` has holes: it does not stop inside `if`, before `&&` or `||`, or in functions called there. Check important results yourself.

## Variables and quotes

```bash
name="web server"             # no spaces around =
echo "Hello $name"            # double quotes: the variable is replaced
echo 'Hello $name'            # single quotes: exactly this text
count=$(echo "a b c" | wc -w) # save the output of a command
echo "words: $((count + 1))"  # calculate
```

**Always write `"$variable"` with double quotes.** Without them, `web server` becomes two words, and `*` becomes file names.

| Form | Meaning |
|---|---|
| `${VAR:-ap-south-1}` | Value, or this default if empty |
| `${VAR:?message}` | Stop with the message if empty |
| `$1`, `$2`, `$#`, `"$@"` | First argument, second, number, all |
| `$?` | Exit code of the last command: 0 = good |

Use lower case for your own variables and upper case for environment variables such as `AWS_REGION`.

## Conditions

```bash
cpu=85
env="prod"

if [[ "$env" == "prod" && $cpu -gt 80 ]]; then
  echo "prod is busy"
elif [[ $cpu -gt 80 ]]; then
  echo "busy, but not prod"
else
  echo "fine"
fi

if [[ -f /etc/hosts ]]; then echo "file exists"; fi
if [[ -z "${UNKNOWN:-}" ]]; then echo "variable is empty"; fi
```

| Test | True if |
|---|---|
| `-f file`, `-d dir` | File, folder exists |
| `-z "$x"`, `-n "$x"` | Empty, not empty |
| `==`, `!=` | Text equal, not equal |
| `-eq -ne -gt -ge -lt -le` | **Numbers** |

`[[ 10 > 9 ]]` compares **text** and is false. For numbers use `-gt` or `(( 10 > 9 ))`. Bash knows only whole numbers; for `85.4` use `awk`.

An `if` can test a command directly. That is the best way to ask AWS whether something exists:

```bash
if aws s3api head-bucket --bucket notes-reports-111122223333 2>/dev/null; then
  echo "bucket is there"
else
  echo "no bucket, or no access"
fi
```

## Loops

```bash
for region in ap-south-1 eu-west-1; do
  echo "checking $region"
done

# read line by line: safe with spaces
printf 'i-1 web server\ni-2 worker\n' | while read -r id name; do
  echo "id=$id name=$name"
done

# try again with a growing pause
for try in 1 2 3; do
  if echo "calling the API, try $try"; then break; fi
  sleep $((try * 2))
done
```

A `while` behind a pipe runs in a **subshell**: variables changed inside are lost afterwards. If you need them, write `while …; done < <(command)`.

For AWS resources, use the built-in **waiters** instead of your own loop: `aws ec2 wait instance-running --instance-ids …`.

## Functions, errors, cleaning up

```bash
# file: basics.sh
#!/usr/bin/env bash
set -euo pipefail

log() { printf '%s %s\n' "$(date -u +%H:%M:%S)" "$*" >&2; }
die() { log "ERROR: $*"; exit 1; }

disk_percent() {
  local path="$1"                       # local: only inside this function
  df -P "$path" | awk 'NR==2 { gsub("%", "", $5); print $5 }'
}

tmp=$(mktemp)
trap 'rm -f "$tmp"' EXIT                # runs always, also after an error

path="${1:-/}"
limit="${2:-80}"
[[ -d "$path" ]] || die "no such folder: $path"

used=$(disk_percent "$path")
echo "$path is ${used}% full" | tee "$tmp"
if (( used > limit )); then
  die "disk is above ${limit}%"
fi
```

- A function gives back **text** with `echo` and success or failure with its exit code.
- Messages for people go to **stderr** (`>&2`), results to stdout. Then `result=$(script.sh)` stays clean.
- `trap … EXIT` removes temporary files in every case.
- Exit code 0 = good, anything else = bad. CI and cron look only at this number.

Try it: `bash basics.sh / 90; echo "exit code $?"`.

## The AWS CLI in scripts

| Habit | Reason |
|---|---|
| `--query … --output text` | A clean value instead of JSON. One value: text; complex: `--output json` and `jq` |
| `AWS_PAGER=""` | No pager that waits for a key |
| Compare with `None` | With `--output text`, an empty result can be the word `None` |
| Role of the server or of CI | **Never** put access keys in a script |
| `aws sts get-caller-identity` first | Shows if you are in the right account before you change something |
| `--dry-run` (EC2) | Tests the permission without doing it |

## A small account report

Read-only: the script changes nothing. It finds four typical problems: running instances (cost), disks that belong to no server (cost), log groups without retention (cost), and alarms that are red.

```bash
# file: aws-report.sh
#!/usr/bin/env bash
# Usage: aws-report.sh [region ...]      default: AWS_REGION or ap-south-1
set -euo pipefail
export AWS_PAGER=""

log()  { printf '%s\n' "$*" >&2; }
die()  { log "ERROR: $*"; exit 1; }

# print a title and the lines, or "none"
section() {
  local title="$1" lines="$2"
  printf '\n%s\n' "$title"
  if [[ -z "$lines" || "$lines" == "None" ]]; then
    printf '  none\n'
  else
    printf '%s\n' "$lines" | sed 's/^/  /'
  fi
}

report_region() {
  local region="$1" instances volumes groups alarms

  instances=$(aws ec2 describe-instances --region "$region" \
    --filters Name=instance-state-name,Values=running \
    --query 'Reservations[].Instances[].[InstanceId,InstanceType,LaunchTime]' --output text)

  volumes=$(aws ec2 describe-volumes --region "$region" \
    --filters Name=status,Values=available \
    --query 'Volumes[].[VolumeId,Size,VolumeType]' --output text)

  groups=$(aws logs describe-log-groups --region "$region" \
    --query 'logGroups[?!retentionInDays].[logGroupName]' --output text)

  alarms=$(aws cloudwatch describe-alarms --region "$region" --state-value ALARM \
    --query 'MetricAlarms[].[AlarmName,StateUpdatedTimestamp]' --output text)

  printf '\n===== %s =====\n' "$region"
  section "Running instances"             "$instances"
  section "Volumes attached to nothing"   "$volumes"
  section "Log groups that never expire"  "$groups"
  section "Alarms in state ALARM"         "$alarms"

  if [[ -n "$alarms" && "$alarms" != "None" ]]; then
    problems=$((problems + 1))
  fi
}

command -v aws >/dev/null || die "the AWS CLI is not installed"
account=$(aws sts get-caller-identity --query Account --output text) || die "not signed in to AWS"

regions=("$@")
if (( ${#regions[@]} == 0 )); then
  regions=("${AWS_REGION:-ap-south-1}")
fi

problems=0
printf 'AWS report for account %s, %s\n' "$account" "$(date -u +'%Y-%m-%d %H:%M UTC')"
for region in "${regions[@]}"; do
  report_region "$region"
done

if (( problems > 0 )); then
  log "$problems region(s) with red alarms"
  exit 2
fi
```

Run it with `bash aws-report.sh ap-south-1 us-east-1`.

Output looks like this (example):

```text
AWS report for account 111122223333, 2026-12-22 09:30 UTC

===== ap-south-1 =====

Running instances
  i-0123456789abcdef0	t4g.small	2026-12-01T08:00:00+00:00

Volumes attached to nothing
  vol-0123456789abcdef0	20	gp3

Log groups that never expire
  /aws/lambda/notes-hello

Alarms in state ALARM
  none
```

Exit code 0 = no red alarm, 1 = the script could not work, 2 = red alarms. So another program can react to it.

It needs only these permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeVolumes",
        "logs:DescribeLogGroups",
        "cloudwatch:DescribeAlarms"
      ],
      "Resource": "*"
    }
  ]
}
```

### Send it every morning

On a server with a role that may also do `sns:Publish` on one topic:

```bash
# no-run  (templates: a line for crontab -e, at 8:30 server time)
30 8 * * 1-5 /opt/notes/aws-report.sh > /tmp/report.txt 2>&1; aws sns publish --region ap-south-1 --topic-arn arn:aws:sns:ap-south-1:111122223333:notes-reports --subject "AWS report" --message file:///tmp/report.txt
```

Cron has a very small `PATH`. If it "works by hand but not in cron", use full paths such as `/usr/local/bin/aws`. Without a server, use EventBridge Scheduler with a Lambda function.

## Careful with scripts that delete

1. Print the list first; delete only with an extra option such as `--yes`.
2. Filter by **tag**, never "everything that I find".
3. Check the account id at the start.

```bash
# file: delete-old-volumes.sh
#!/usr/bin/env bash
set -euo pipefail
expected=111122223333                    # only this account

[[ "$(aws sts get-caller-identity --query Account --output text)" == "$expected" ]] \
  || { echo "wrong account" >&2; exit 1; }

ids=$(aws ec2 describe-volumes \
  --filters Name=status,Values=available Name=tag:Environment,Values=test \
  --query 'Volumes[].[VolumeId]' --output text)

for id in $ids; do                       # ids have no spaces, so no quotes here
  if [[ "${1:-}" == "--yes" ]]; then
    aws ec2 delete-volume --volume-id "$id"
    echo "deleted $id"
  else
    echo "would delete $id"
  fi
done
```

## Check a script

```bash
# no-run
bash -n script.sh        # syntax only, runs nothing
bash -x script.sh        # shows every command while it runs
shellcheck script.sh     # finds missing quotes and many other mistakes
```

Use **ShellCheck** in CI. It finds most errors on this page by itself.

## Common mistakes

- `name = "x"` with spaces: Bash looks for a program called `name`.
- `cd "$dir"; rm -rf ./*` without `set -e`: if `cd` fails, it deletes in the wrong folder. Write `cd "$dir" || exit 1`.
- `[ $x == y ]` with empty `x`: a syntax error. Use `[[ "$x" == y ]]`.
- `local x=$(command)`: the error of the command is lost. Write `local x` first and then `x=$(command)`.
- Script written on Windows: `bad interpreter: ^M`. Save with LF line ends.
- macOS has an old Bash (3.2) and other options for `date` and `sed` than Linux. Test where it will run.

---
← [CloudWatch vs CloudTrail](04-cloudwatch-vs-cloudtrail.md) | [Section overview](README.md) · [Quick view](notes.md)

# Creating ConfigMaps: from files, YAML and directories

> Part of **Load balancing and configuration** (GeeksforGeeks Kubernetes tutorial, section 7). Notes are in my own words.

GfG has three short articles for this. Here they are one topic, because only one question matters: **what becomes the key, and what becomes the value?**

| Source | Key | Value |
|---|---|---|
| `--from-literal=a=b` | `a` | `b` |
| `--from-file=app.conf` | File name `app.conf` | The whole file |
| `--from-file=main.conf=app.conf` | `main.conf` (you choose) | The whole file |
| `--from-file=conf/` | The name of each file in the folder | The content of each file |
| `--from-env-file=app.env` | Each `NAME` in the file | What is after `=` |
| YAML manifest | What you write | What you write |

## Setup: some config files

```bash
kubectl create namespace cmc-demo
mkdir -p conf/extra
printf 'theme=dark\npage.size=20\n' > conf/ui.properties
printf 'server { listen 8080; }\n' > conf/nginx.conf
printf 'not included\n' > conf/extra/more.txt
printf '# comment\nLOG_LEVEL=info\n\nGREETING="hello"\n' > app.env
```

## From literals

```bash
kubectl create configmap lit -n cmc-demo --from-literal=LOG_LEVEL=info --from-literal=PAGE_SIZE=20
kubectl get configmap lit -n cmc-demo -o jsonpath='{.data}{"\n"}'
```

Good for quick tests.

## From files

```bash
kubectl create configmap one-file -n cmc-demo --from-file=conf/nginx.conf
kubectl create configmap renamed -n cmc-demo --from-file=default.conf=conf/nginx.conf
kubectl get configmap one-file renamed -n cmc-demo -o jsonpath='{range .items[*]}{.metadata.name}{": "}{.data}{"\n"}{end}'
```

Output looks like this (example):

```text
one-file: {"nginx.conf":"server { listen 8080; }\n"}
renamed: {"default.conf":"server { listen 8080; }\n"}
```

The key matters, because it becomes the **file name** when you mount the ConfigMap. You may repeat `--from-file` for several files. Files that are not text go to `binaryData` by themselves.

## From a directory

```bash
kubectl create configmap folder -n cmc-demo --from-file=conf/
kubectl describe configmap folder -n cmc-demo
```

You find the keys `nginx.conf` and `ui.properties`, but **not** `more.txt`:

- Only the files directly in the folder are used. **Sub-folders are ignored**, without a message.
- File names must be valid keys: letters, digits, `-`, `_`, `.`. A name with a space can make the command fail.
- Everything goes in, also a forgotten `.DS_Store` or a backup file. Look at the result.

## From an env file

`--from-file` and `--from-env-file` look alike but give very different results:

```bash
kubectl create configmap as-file -n cmc-demo --from-file=app.env
kubectl create configmap as-env -n cmc-demo --from-env-file=app.env
kubectl get configmap as-file as-env -n cmc-demo -o jsonpath='{range .items[*]}{.metadata.name}{": "}{.data}{"\n"}{end}'
```

Output looks like this (example):

```text
as-file: {"app.env":"# comment\nLOG_LEVEL=info\n\nGREETING=\"hello\"\n"}
as-env: {"GREETING":"\"hello\"","LOG_LEVEL":"info"}
```

- `as-file` has **one** key with the whole file in it.
- `as-env` has **one key per line**, ready for environment variables. Comments and empty lines are skipped.
- **Trap:** the quotes around `"hello"` stay part of the value. Many `.env` libraries remove them; kubectl does not.

## From YAML

This is the best way for real projects: the file is in Git, a colleague can review it, and `kubectl apply` works again and again.

```yaml
# file: site-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: site
  namespace: cmc-demo
  labels:
    app.kubernetes.io/name: site
data:
  LOG_LEVEL: info
  CACHE_TTL: "300"
  nginx.conf: |                 # | keeps the line breaks
    server {
      listen 8080;
      location / {
        root /usr/share/nginx/html;
      }
    }
  one-line.txt: >-              # > joins the lines, - removes the last newline
    this becomes
    one line
```

```bash
kubectl apply -f site-config.yaml
kubectl get configmap site -n cmc-demo -o jsonpath='{.data.nginx\.conf}'
kubectl get configmap site -n cmc-demo -o jsonpath='{.data.one-line\.txt}{"\n"}'
```

| Sign | Line breaks | Last newline |
|---|---|---|
| `\|` | Kept | One |
| `\|-` | Kept | Removed |
| `>` | Joined with spaces | One |
| `>-` | Joined with spaces | Removed |

## From files to YAML

You don't have to copy a config file into YAML by hand. Let kubectl write it:

```bash
kubectl create configmap folder -n cmc-demo --from-file=conf/ --dry-run=client -o yaml > folder.yaml
cat folder.yaml
kubectl apply -f folder.yaml
```

`--dry-run=client -o yaml` prints the object and doesn't create it. The same trick **updates** an existing ConfigMap. `kubectl create` alone would stop with `AlreadyExists`:

```bash
printf 'theme=light\n' > conf/ui.properties
kubectl create configmap folder -n cmc-demo --from-file=conf/ --dry-run=client -o yaml | kubectl apply -f -
kubectl get configmap folder -n cmc-demo -o jsonpath='{.data.ui\.properties}'
```

(A warning about a missing `last-applied-configuration` annotation the first time is harmless.)

If a file grows so much that `kubectl apply` complains `metadata.annotations: Too long`, use `kubectl apply --server-side`. It does not store that annotation.

## Which way should I use?

```text
Quick test                                  -> --from-literal
Settings for env variables, in a project    -> YAML in Git
An existing config file (nginx.conf)        -> Kustomize configMapGenerator, or YAML with |
A folder of files                           -> --from-file=DIR/ or the Kustomize generator
Settings change with each environment       -> Kustomize overlays or Helm values
```

The generator is shown in [Resource model and YAML](06-resource-model-and-yaml.md).

## Common mistakes

- `--from-file` where `--from-env-file` was meant. The app then gets one strange variable.
- Tabs inside the YAML block, or wrong indentation after `|`.
- Spaces at the end of lines. kubectl then prints the value as one ugly quoted string with `\n`. It still works, but nobody can read it.
- Editing the live object with `kubectl edit`, while Git has the old version.
- Secrets in the folder (`.env`, keys). `--from-file=DIR/` takes them too.

## Clean up

```bash
kubectl delete namespace cmc-demo
rm -r conf app.env folder.yaml
```

---

← [ConfigMaps](02-configmaps.md) | [Section overview](README.md) · [Quick view](notes.md) | [ConfigMap as environment variables](04-configmap-as-environment-variables.md) →

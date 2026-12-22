# Deploying with Git

> Part of **Other tools and CI/CD** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The idea: push to deploy

Heroku made it popular: `git push heroku main` sends the code to a special remote. The server builds the app and starts it.

```text
 git push heroku main --> Heroku: detect language --> build --> run
```

### How it works inside

A bare repo with a **`post-receive` hook** does the same in small. After each push, it copies the files to the web folder:

```bash
git init -q --bare site.git && mkdir www
cat > site.git/hooks/post-receive <<'HOOK'
#!/bin/sh
while read old new ref; do
  if [ "$ref" = "refs/heads/main" ]; then
    git --work-tree="$PWD/../www" checkout -q -f main
    echo "deployed $(git rev-parse --short main)"
  fi
done
HOOK
chmod +x site.git/hooks/post-receive

git init -q site && cd site
echo "<h1>Hello</h1>" > index.html
git add . && git commit -qm "First page"
git remote add live ../site.git
git push live main 2>&1 | grep remote:
cat ../www/index.html
cd ..
```

```text
remote: deployed 443b7c7
<h1>Hello</h1>
```

This is good for one small static site on your own server. It has no tests, and no simple way back.

## Heroku today

Check this before you follow an old tutorial:

- There is **no free plan** (it ended in November 2022). On the price page in December 2026: **Eco** dynos, $5 per month for 1000 hours shared by all your apps, sleep after 30 minutes without visitors. **Basic**, $7 per month, stays awake. The smallest Postgres is $5 per month.
- In February 2026 Heroku said it moves to "sustaining engineering": the platform is kept stable and safe, with less focus on new features, and no new Enterprise contracts. It works, but for a **new** project look at other hosts too.

A **dyno** is the container that runs your app.

## Static HTML site on Heroku

The tutorial adds an empty PHP file, so that Heroku thinks it is a PHP app. That trick is not needed any more. The older `heroku-buildpack-static` is deprecated as well. Heroku's current way is a static web server buildpack, on the **cnb** stack (Cloud Native Buildpacks).

```html
<!-- file: mysite/public/index.html -->
<!doctype html>
<html lang="en">
  <head><meta charset="utf-8"><title>My site</title></head>
  <body><h1>Hello from Git</h1></body>
</html>
```

```toml
# file: mysite/project.toml
[_]
schema-version = "0.2"

[[io.buildpacks.group]]
id = "heroku/static-web-server"

[com.heroku.static-web-server]
root = "public"
index = "index.html"
```

```bash
cd mysite
git init -q
git add . && git commit -qm "Static site"
git ls-files
cd ..
```

```text
project.toml
public/index.html
```

```bash
# no-run  (needs a Heroku account and costs money)
heroku login
heroku apps:create my-site --stack cnb       # also adds the remote "heroku"
git push heroku main
heroku open
```

An update is only: commit, `git push heroku main`.

For a site with no server code, a **static host** is cheaper and faster: see below.

## Django on Heroku

A Django project needs five things:

| File | Purpose |
|---|---|
| `requirements.txt` | Packages: `django`, `gunicorn`, `whitenoise`, `dj-database-url`, `psycopg[binary]` |
| `.python-version` | The Python version, for example `3.14` |
| `Procfile` | How to start |
| `settings.py` | Reads values from the environment |
| `.gitignore` | No `.venv/`, `db.sqlite3`, `staticfiles/`, `.env` |

`runtime.txt` in older tutorials is the old way to choose the Python version.

```text
# Procfile
web: gunicorn myproject.wsgi
release: python manage.py migrate --no-input
```

- `web`: Django's `runserver` is only for development; **gunicorn** is the real server.
- `release`: runs after the build, before the new version starts. So migrations are not forgotten.

The important parts of `settings.py`:

```python
import os
from pathlib import Path

import dj_database_url

BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
DEBUG = os.environ.get("DJANGO_DEBUG") == "1"
ALLOWED_HOSTS = os.environ.get("DJANGO_ALLOWED_HOSTS", "localhost").split(",")

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",  # directly after security
    # ... the others
]

DATABASES = {
    "default": dj_database_url.config(
        default=f"sqlite:///{BASE_DIR / 'db.sqlite3'}",
        conn_max_age=600,
    )
}

STATIC_URL = "static/"
STATIC_ROOT = BASE_DIR / "staticfiles"
```

Heroku sets `DATABASE_URL` when you add Postgres. **WhiteNoise** serves CSS and images. Heroku runs `collectstatic` in the build.

```bash
# no-run  (needs a Heroku account and costs money)
heroku create my-django-app
heroku addons:create heroku-postgresql:essential-0
heroku config:set DJANGO_SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_urlsafe(50))')"
heroku config:set DJANGO_ALLOWED_HOSTS=my-django-app-1234.herokuapp.com    # your real host name
git push heroku main
heroku run python manage.py createsuperuser
heroku open
heroku logs --tail                    # when something fails
```

Go back to the last version: `heroku releases`, then `heroku rollback`. A rollback does not undo database migrations.

Files written by the app (uploads, SQLite) **disappear** when a dyno restarts. Use Postgres and an object store such as S3.

Stop paying when the test is over: `heroku apps:destroy`, and end the Eco plan in the account settings.

## Modern alternatives

Most hosts connect to your **GitHub repo**. You push to GitHub, and they build. There is no extra remote:

| You have | Look at |
|---|---|
| Static site, React build | GitHub Pages, Cloudflare Pages, Netlify, Vercel, S3 + CloudFront |
| Web app with a server | Render, Railway, Fly.io |
| Containers, full control | A small server with Docker, AWS ECS, Kubernetes |

On AWS: see the [AWS notes](../../05-aws/README.md).

### Example: GitHub Pages

This workflow publishes the folder `public` at each push to `main`. First choose **Settings → Pages → Source: GitHub Actions**.

```yaml
# file: mysite/.github/workflows/pages.yml
name: Pages
on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v6
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v4
        with:
          path: public
      - id: deployment
        uses: actions/deploy-pages@v4
```

A Pages site is public on the internet, so publish nothing private.

## Common mistakes

- `git push heroku main` from a feature branch deploys `main`, not your branch. For another branch: `git push heroku my-branch:main`.
- App in a sub-folder: Heroku builds only the root of the repo.
- `DEBUG=True` in production shows your code and settings to visitors.
- Changes that are not committed are not deployed.
- Using the Heroku remote as the only copy of the code. Keep GitHub or another host as the real home.

---

← [A private Git server with Gitea](06-gitea.md) | [Section overview](README.md) · [Quick view](notes.md) | [GitHub with Claude](08-github-with-claude.md) →

---

← [A private Git server with Gitea](06-gitea.md) | [Section overview](README.md) · [Quick view](notes.md) | [GitHub with Claude](08-github-with-claude.md) →

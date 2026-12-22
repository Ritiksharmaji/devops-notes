# Branching strategies

> Part of **Collaboration and practice** (GeeksforGeeks Git tutorial). Notes are in my own words.

A **branching strategy** is a team agreement: which branches exist, how long they live, and how code gets to production. Git doesn't care. Your team does.

The question behind it: **how often do you release, and how many versions do you support at once?**

## GitHub Flow

One long-living branch, `main`, which can always be deployed. Everything else is a short branch with a pull request.

```text
main     A ----- B --------- M1 ------ M2     (each merge can be deployed)
                  \         /  \      /
feature            C --- D      E ---
```

1. Branch from `main`.
2. Commit and push often.
3. Open a pull request; tests and review.
4. Merge, deploy, delete the branch.

**Good for:** web apps and APIs with one version in production. Simple, easy to learn.
**Needs:** good automatic tests. No built-in way to support old versions.

## Git Flow

An older and heavier model (Vincent Driessen, 2010) with two permanent branches and three kinds of helpers:

```text
feature/*  --->  develop  --->  release/1.1  --->  main  (tag v1.1)
                    ^                |               |
                    +--- bug fixes --+               v
                    ^                          hotfix/1.1.1
                    |                                |
                    +---------- the fix goes to both +--->  main  (tag v1.1.1)
```

| Branch | From | Merged into | Life |
|---|---|---|---|
| `main` | – | – | Forever, only releases |
| `develop` | `main` | – | Forever, next version |
| `feature/*` | `develop` | `develop` | Days to weeks |
| `release/*` | `develop` | `main` **and** `develop` | Days: only bug fixes |
| `hotfix/*` | `main` | `main` **and** `develop` | Hours |

**Good for:** software with planned versions that customers install: mobile apps, desktop, devices.
**Bad for:** teams that deploy daily. Many merges, and code waits long before users see it. Its author himself recommends a simpler flow such as GitHub Flow for web apps that are delivered continuously.

A hotfix in Git Flow, step by step:

```bash
git init -q shop && cd shop
echo "v1" > app.txt && git add . && git commit -qm "Release 1.0" && git tag v1.0
git switch -q -c develop
echo "new" > next.txt && git add . && git commit -qm "Work for 1.1"

git switch -q -c hotfix/1.0.1 main
echo "v1 fixed" > app.txt && git commit -qam "Fix crash"
git switch -q main    && git merge -q --no-ff hotfix/1.0.1 -m "Release 1.0.1" && git tag v1.0.1
git switch -q develop && git merge -q --no-ff hotfix/1.0.1 -m "Merge hotfix into develop"
git branch -d hotfix/1.0.1
git log --oneline --graph --all
```

```text
Deleted branch hotfix/1.0.1 (was 55b9895).
*   a1279ce (HEAD -> develop) Merge hotfix into develop
|\
* | 4fb3c76 Work for 1.1
| | * eb37c21 (tag: v1.0.1, main) Release 1.0.1
| |/|
|/|/
| * 55b9895 Fix crash
|/
* 62d023e (tag: v1.0) Release 1.0
```

The last merge is the step people forget. Then the bug comes back in 1.1.

## Trunk-based development

Everybody integrates into one branch (the **trunk**, `main`) **at least once a day**. Branches live hours, not weeks, or don't exist at all.

```text
main   A - B - C - D - E - F - G - H      many small merges per day
            \ /     \ /     \ /
             x       y       z            branches live for hours
```

How can unfinished work be in `main`? It is **switched off**:

```js
if (flags.newCheckout) {
  showNewCheckout();
} else {
  showOldCheckout();
}
```

A **feature flag** separates **deploy** (the code is on the server) from **release** (users see it). You can turn it on for 5% of the users, and turn it off in seconds. Remove old flags, or the code fills up with dead branches.

**Good for:** experienced teams with fast, reliable tests and continuous delivery. Research by the DORA programme links it with better delivery performance.
**Needs:** strong CI, small steps, flags.

For releases, some teams cut a `release/2.4` branch from the trunk. Fixes go to the trunk **first** and are then cherry-picked into the release.

## Compare

| | GitHub Flow | Git Flow | Trunk-based |
|---|---|---|---|
| Permanent branches | `main` | `main`, `develop` | `main` |
| Life of a feature branch | Days | Weeks | Hours |
| Release | At each merge | Planned versions | Any time, with flags |
| Merge pain | Low | High | Very low |
| Old versions supported | Not planned | Yes | With release branches |
| Tests needed | Good | Good | Very good |
| Easy to learn | Yes | No | The rules yes, the discipline no |

**GitLab Flow** is a mix: `main` plus environment branches (`staging`, `production`) or release branches. Code moves only in one direction, from `main` onward.

## Which one for you?

```text
Do you support several released versions at once?
   yes -> Git Flow, or trunk-based with release branches
   no  -> Are your tests fast and trusted, and do you use feature flags?
             yes -> Trunk-based
             no  -> GitHub Flow   (the best start for most teams)
```

One branch per environment (`dev`, `test`, `prod`) looks tidy, but the branches slowly become different, and nobody knows what is where. Better: build **one** artifact, for example a Docker image, and move **the same one** through the environments. See the [Docker notes](../../03-docker/README.md).

## Names and versions

- Branches: `feature/…`, `fix/…`, `hotfix/…`, `release/1.4`.
- Tags with **semantic versioning**: `v2.4.1` = major (breaks something), minor (new feature), patch (bug fix).
- **Conventional Commits** (`feat: …`, `fix: …`) let tools make the version number and the changelog.

## Common mistakes

- Choosing Git Flow because it looks professional, for a website deployed ten times a day.
- Calling it trunk-based while branches live for three weeks.
- A strategy that is written nowhere. Put ten lines in `CONTRIBUTING.md`.

---

← [The forking workflow and your first open source pull request](02-forking-workflow-and-first-pull-request.md) | [Section overview](README.md) · [Quick view](notes.md) | [Pull requests and code review](04-pull-requests-and-code-review.md) →

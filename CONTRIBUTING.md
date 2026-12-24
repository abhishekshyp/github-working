# Git and GitHub Workflow

How the two developers (AK and KS) work with branches, pull requests, previews, releases and hotfixes.

## Table of Contents

1. [Branch Rules](#1-branch-rules)
2. [Repository Setup (Once)](#2-repository-setup-once)
3. [Worked Example: From Clone to First Release](#3-worked-example-from-clone-to-first-release)
4. [Daily Work](#4-daily-work)
5. [Pull Request into dev](#5-pull-request-into-dev)
6. [After a PR Is Merged](#6-after-a-pr-is-merged)
7. [Merge Conflicts](#7-merge-conflicts)
8. [Preview, Release and Tagging](#8-preview-release-and-tagging)
9. [Central Config Changes](#9-central-config-changes)
10. [Hotfixes](#10-hotfixes)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Branch Rules

| Branch             | Purpose                                     | Who pushes       | Gets changes from                                  |
| ------------------ | ------------------------------------------- | ---------------- | -------------------------------------------------- |
| `main`             | MVP deployment. Every merge is tagged.      | Nobody (PR only) | `preview` or `hotfix/*`, **merge commit**          |
| `preview`          | Preview deployment for viewing and testing. | Nobody (PR only) | `dev` (or `main` after a hotfix), **merge commit** |
| `dev`              | Combined work of both developers.           | Nobody (PR only) | `dev-ak` / `dev-ks`, **squash merge**              |
| `dev-ak`, `dev-ks` | Personal branches.                          | Owner only       | Direct commits                                     |
| `hotfix/*`         | Urgent production fix, deleted after use.   | Whoever fixes it | Branched from `main`                               |

```text
dev-ak ─► PR (squash) ─┐
                       ├─► dev ─► PR (merge) ─► preview ─► PR (merge) ─► main ─► tag vX.Y.Z
dev-ks ─► PR (squash) ─┘

Only after a hotfix:
hotfix/* ─► PR (merge) ─► main ─► PR (merge) ─► preview ─► PR (merge) ─► dev
```

1. **Every merge happens in a GitHub PR.** Never run `git merge`, never push or force-push `main`, `preview` or `dev`.
2. **Personal branch → `dev`: squash merge.**
3. **`dev` → `preview` and `preview` → `main`: merge commit, never squash.** Squashing makes the branches drift apart.
4. **`main` only takes PRs from `preview` or `hotfix/*`; `preview` only from `dev` (or `main` after a hotfix).** GitHub can't block a PR from the wrong branch, so the reviewer must check the **base** and **compare** branches.
5. **Only touch your own branch.** Force-push it only with `--force-with-lease`. Rebasing your own branch is how you resolve conflicts.
6. **Changes flow from bottom to top.** Every change, including config and fixes, is made on a personal branch (`dev-ak` or `dev-ks`) and promoted step by step: `dev` → `preview` → `main`. Never fix anything directly on a higher branch. The only exception is a production hotfix ([Section 10](#10-hotfixes)).

---

## 2. Repository Setup (Once)

The repository owner does 2.1 to 2.3 once; each developer does 2.4 once on their own machine.

> GitHub only enforces rulesets on public repositories, or private ones on a paid plan (Pro, Team or Enterprise).

### 2.1 General settings

- **Settings → General → Default branch:** `dev` (new PRs target it automatically).
- **Settings → General → Pull Requests:**
  - Allow merge commits: ✅
  - Allow squash merging: ✅, default message **Pull request title and description**
  - Allow rebase merging: ❌
  - Always suggest updating pull request branches: ✅
  - Automatically delete head branches: ❌ (otherwise GitHub deletes `preview`, `dev`, `dev-ak`, `dev-ks` after merges)

### 2.2 Rulesets

> Create and push `preview`, `dev`, `dev-ak` and `dev-ks` first ([Section 3, Step 1](#step-1-clone-and-create-the-branches-ak)), because the rulesets block direct pushes.

**Settings → Rules → Rulesets → New branch ruleset**, Enforcement **Active**, bypass list empty.

| Ruleset           | Target             | Rules                                                                                                     |
| ----------------- | ------------------ | --------------------------------------------------------------------------------------------------------- |
| `protect-main`    | `main`             | Restrict deletions · Block force pushes · Require PR (see below), merge method: **Merge**                 |
| `protect-preview` | `preview`          | Restrict deletions · Block force pushes · Require PR (see below), merge method: **Merge**                 |
| `protect-dev`     | `dev`              | Restrict deletions · Block force pushes · Require PR (see below), merge methods: **Squash** and **Merge** |
| `personal`        | `dev-ak`, `dev-ks` | Restrict deletions only (force pushes must stay allowed)                                                  |

"Require PR" = 1 approval, dismiss stale approvals, require conversation resolution. Each developer reviews the other's PRs. `dev` allows **Merge** only for the `preview` → `dev` PR after a hotfix.

### 2.3 PR template

Save as `.github/pull_request_template.md`:

```markdown
## What

Short summary of the change.

## Why

The problem it solves or the feature it adds.

## How to test

1. Steps for the reviewer.
2. Expected result.

## Checklist

- [ ] Synced with the latest `origin/dev`
- [ ] PR title follows `type(scope): subject`
- [ ] Base branch is `dev`
- [ ] Tested locally
- [ ] No secrets, `.env` files, debug logs or commented-out code
```

### 2.4 One-time developer setup

```bash
git clone https://github.com/<org>/<repo>.git
cd <repo>
git switch dev-ak                                  # KS: git switch dev-ks

git config --global user.name "Your Name"
git config --global user.email "you@example.com"   # same email as your GitHub account
git config --global core.editor "code --wait"      # VS Code for commit/rebase messages
git config --global push.autoSetupRemote true      # first push sets the upstream
git config --global fetch.prune true               # drop deleted remote branches
git config --global rerere.enabled true            # remember conflict resolutions
git config --global pull.rebase true               # pull rebases instead of merging

git branch -vv                                     # should show: * dev-ak ... [origin/dev-ak]
```

Make sure `.gitignore` covers `.env`, `node_modules/`, build output and OS files such as `.DS_Store`.

---

## 3. Worked Example: From Clone to First Release

A full run-through, starting from a GitHub repository whose `main` has only a `README.md`. AK and KS each work on their own machine.

### Step 1: Clone and create the branches (AK)

Do this **before** adding the rulesets in [2.2](#22-rulesets), so the branches can be pushed directly.

```bash
git clone https://github.com/<org>/<repo>.git
cd <repo>
git log --oneline                  # a1b2c3d Initial commit   (main, with README.md)

git switch -c preview              # preview from main
git push -u origin preview

git switch -c dev                  # dev from preview
git push -u origin dev

git switch -c dev-ak dev           # dev-ak from dev
git push -u origin dev-ak

git switch -c dev-ks dev           # dev-ks from dev
git push -u origin dev-ks

git switch dev-ak                  # AK works here from now on
```

Now set `dev` as the default branch and add the rulesets ([Section 2](#2-repository-setup-once)).

### Step 2: KS clones (KS)

```bash
git clone https://github.com/<org>/<repo>.git
cd <repo>
git switch dev-ks                  # tracks origin/dev-ks automatically
```

### Step 3: AK makes changes and opens a PR (AK)

```bash
echo "# About" > about.md
git add about.md
git commit -m "feat(about): add about page"

echo "- About: about.md" >> README.md
git add README.md
git commit -m "docs: link about page in README"

git fetch origin
git rebase origin/dev              # nothing new on dev yet, so nothing changes
git push
```

On GitHub: PR with **base** `dev`, **compare** `dev-ak`, titled `feat(about): add about page`. KS reviews and approves, then AK clicks **Squash and merge**. `dev` now has one new commit: `feat(about): add about page (#1)`.

### Step 4: Both update after AK's merge

**AK resets**, because it was AK's PR:

```bash
git fetch origin
git log --oneline -3 origin/dev    # e.g. e4f5a6b feat(about): add about page (#1)
git diff dev-ak origin/dev         # empty: everything went into the PR
git reset --hard origin/dev
git push --force-with-lease origin dev-ak
```

**KS syncs** (rebases), because it was the other developer's PR:

```bash
git fetch origin
git rebase origin/dev              # dev-ks now includes about.md
git push --force-with-lease
```

### Step 5: KS makes changes and opens a PR (KS)

```bash
echo "# Contact" > contact.md
echo "- Contact: contact.md" >> README.md
git add contact.md README.md
git commit -m "feat(contact): add contact page"

git fetch origin
git rebase origin/dev              # nothing new since the last sync
git push
```

On GitHub: PR with **base** `dev`, **compare** `dev-ks`, titled `feat(contact): add contact page`. AK reviews and approves, then KS clicks **Squash and merge**. `dev` now has `feat(contact): add contact page (#2)`.

### Step 6: Both update after KS's merge

**KS resets**, because it was KS's PR:

```bash
git fetch origin
git diff dev-ks origin/dev         # empty
git reset --hard origin/dev
git push --force-with-lease origin dev-ks
```

**AK syncs** (rebases):

```bash
git fetch origin
git rebase origin/dev
git push --force-with-lease
```

Both personal branches now match `dev` exactly:

```bash
git log --oneline
# 9c8d7e6 feat(contact): add contact page (#2)
# e4f5a6b feat(about): add about page (#1)
# a1b2c3d Initial commit
```

### Step 7: Promote `dev` to `preview` (either developer)

Both developers agree the batch is ready. On GitHub: PR with **base** `preview`, **compare** `dev`, titled `release: v1.0.0 to preview`. The **Commits** tab shows exactly the two squash commits. The other developer approves, then merge with **Create a merge commit**.

The preview deployment now runs the new code. Both developers test it there.

### Step 8: Release `preview` into `main` (either developer)

When the preview is tested and both agree: PR with **base** `main`, **compare** `preview`, titled `release: v1.0.0`. The other developer approves, then merge with **Create a merge commit**.

Tag the release ([8.3](#83-tag-every-merge-into-main)):

```bash
git fetch origin
git log --oneline -5 origin/main
# f1e2d3c Merge pull request #4 from <org>/preview
# b7c8d9e Merge pull request #3 from <org>/dev
# 9c8d7e6 feat(contact): add contact page (#2)
# e4f5a6b feat(about): add about page (#1)
# a1b2c3d Initial commit

git tag -a v1.0.0 origin/main -m "v1.0.0"
git push origin v1.0.0
```

Nothing else needs updating: `dev`, `dev-ak` and `dev-ks` already contain all the code in `preview` and `main`, so both developers carry on with the daily routine from [Section 4](#4-daily-work).

---

## 4. Daily Work

### 4.1 Sync your branch

Run this at the start of the day and before every PR. It is referred to below as **sync**.

```bash
git switch dev-ak                # KS: dev-ks
git fetch origin                 # get the latest dev from GitHub
git rebase origin/dev            # replay your commits on top of it
git push --force-with-lease      # needed whenever the rebase changed your branch
```

### 4.2 Commit and push

```bash
git status                       # check before every add
git add <file>                   # or git add -p for part of a file
git commit -m "feat(about): add team section"
git push
```

Commit small, logical steps. Use `git add .` only after `git status` shows nothing unwanted.

### 4.3 Commit message format

```text
type(scope): subject

optional body: what changed and why, wrapped at 72 characters
```

| Type       | Use for                                                         | Example                                      |
| ---------- | --------------------------------------------------------------- | -------------------------------------------- |
| `feat`     | A new feature                                                   | `feat(profile): add profile image upload`    |
| `fix`      | A bug fix                                                       | `fix(api): handle null response from server` |
| `docs`     | Documentation only                                              | `docs: add project setup instructions`       |
| `refactor` | Everything else: restructuring, config, deps, tests, CI, format | `refactor(auth): improve token validation`   |

---

## 5. Pull Request into dev

1. **Sync** your branch ([4.1](#41-sync-your-branch)) and fix any conflicts ([Section 7](#7-merge-conflicts)). This keeps conflicts out of the PR and shows only your changes.
2. On GitHub: **Pull requests → New pull request**, **base:** `dev`, **compare:** `dev-ak` (or `dev-ks`).
3. Check **Files changed**: only your intended changes should appear.
4. **Title** = the squash commit message, so it follows the [commit format](#43-commit-message-format), e.g. `feat(profile): add profile image upload`.
5. Fill in the description from the template ([Section 2.3](#23-pr-template)).

**Review (the other developer):** confirm base and compare branches, read every file, test locally if needed (`git fetch origin && git switch --detach origin/dev-ak`), then approve or request changes. The author answers comments by pushing more commits to the same branch.

**Merge (the author, after approval):** choose **Squash and merge**, check the commit title matches the PR title, confirm. Then go straight to [Section 6](#6-after-a-pr-is-merged).

---

## 6. After a PR Is Merged

| Whose PR was merged?      | What to do                                      |
| ------------------------- | ----------------------------------------------- |
| **Mine**                  | **Reset** your branch to `origin/dev` (below)   |
| **The other developer's** | **Sync** as usual ([4.1](#41-sync-your-branch)) |

```bash
git switch dev-ak
git status                                  # must be clean: commit or stash first
git fetch origin
git log --oneline -3 origin/dev             # top line should be your PR, e.g. "... (#12)"
git diff dev-ak origin/dev                  # must be empty, otherwise STOP: something wasn't in the PR
git reset --hard origin/dev
git push --force-with-lease origin dev-ak
```

---

## 7. Merge Conflicts

Resolve them locally by rebasing your own branch, never in GitHub's web editor.

```bash
git fetch origin
git rebase origin/dev
# CONFLICT (content): Merge conflict in README.md
```

1. `git status` lists the files marked "both modified".
2. In VS Code, pick **Accept Current** (what's on `dev`), **Accept Incoming** (yours), **Accept Both**, or edit by hand until no `<<<<<<<` / `>>>>>>>` markers remain. Save.
3. Continue:

   ```bash
   git add README.md
   git rebase --continue          # repeat for each conflicting commit
   git push --force-with-lease
   ```

To give up and restore the branch exactly as before: `git rebase --abort`.
If the conflict is in the other developer's code, talk to them before choosing a side.

---

## 8. Preview, Release and Tagging

### 8.1 Promote `dev` to `preview`

Promote in batches, when both developers agree `dev` is ready for testing.

1. PR with **base:** `preview`, **compare:** `dev`, titled `release: v1.2.0 to preview`.
2. Check the **Commits** tab: only the squash commits since the last promotion should appear.
3. Merge with **Create a merge commit**. Never squash.
4. Test the preview deployment. If something is wrong, fix it on a personal branch, PR into `dev`, and promote again.

### 8.2 Release `preview` into `main`

Release when the preview has been tested and both developers agree it's ready.

1. PR with **base:** `main`, **compare:** `preview`, titled `release: v1.2.0`.
2. Both developers check the **Commits** tab: only work since the last release should appear. Older commits reappearing means something was squashed by mistake.
3. Merge with **Create a merge commit**. Never squash.
4. Tag it immediately (below).

Nothing needs syncing afterwards: `dev` already contains all the code in `preview` and `main`.

### 8.3 Tag every merge into `main`

Only `main` gets tags. Tags use [Semantic Versioning](https://semver.org): `vMAJOR.MINOR.PATCH`.

| Bump      | When the release contains…                                    | Example             |
| --------- | ------------------------------------------------------------- | ------------------- |
| **MAJOR** | A breaking change (removed page, changed API, data migration) | `v1.4.2` → `v2.0.0` |
| **MINOR** | Any `feat`, nothing breaking                                  | `v1.4.2` → `v1.5.0` |
| **PATCH** | Only `fix` (including hotfixes)                               | `v1.4.2` → `v1.4.3` |

- Always `v` + three numbers. The first production release is `v1.0.0`.
- Bumping a part resets those to its right to 0.
- **Never move, reuse or delete a pushed tag.** If a release is wrong, release the next version.
- Always tag `origin/main` after fetching, never your local `main`.

```bash
git fetch origin
git log --oneline -1 origin/main             # confirm it's the merge commit you just made
git tag -a v1.0.0 origin/main -m "v1.0.0"
git push origin v1.0.0
```

Optionally, publish a GitHub Release: **Releases → Draft a new release**, pick the tag, title it with the version, click **Generate release notes**, then **Publish release**.

---

## 9. Central Config Changes

Central config is any file that changes how the whole project builds or deploys, for both developers and every environment. For example: `vercel.json`, `package.json` scripts and dependencies (with the lock file), framework and build config (`next.config.js`, `tsconfig.json`), `.github/` workflows and templates, `.env.example`.

Config changes follow the same bottom-to-top flow as code ([rule 6](#1-branch-rules)), with these extra steps:

1. **One PR, config only.** Never mix a config change with feature work. Title it `refactor(config): <what>`, e.g. `refactor(config): add redirects to vercel.json`. In the PR description, say what changes in the build or deployment, how to test it, and how to roll it back.
2. **Verify at every level:**
   - On your personal branch: the build passes locally.
   - After the squash into `dev`: the other developer syncs and runs the build locally.
   - After promotion to `preview`: check the preview deployment (build log, routes, redirects, headers) before releasing to `main`.

---

## 10. Hotfixes

Only for an **urgent production bug** in `main` that can't wait for the next release. Everything else goes through `dev` and `preview`.

```bash
git fetch origin
git switch -c hotfix/login-crash origin/main
git add src/auth/login.js
git commit -m "fix(auth): handle empty email on login"
git push -u origin hotfix/login-crash
```

1. **PR into `main`** (base `main`, compare `hotfix/login-crash`), review, merge with **Create a merge commit**.
2. **Tag a PATCH release** ([8.3](#83-tag-every-merge-into-main)), e.g. `v1.0.1`.
3. **Bring the fix into `preview`.** PR with base `preview`, compare `main`, titled `refactor: merge main into preview after v1.0.1`, merged with **Create a merge commit**.
4. **Bring the fix into `dev`.** PR with base `dev`, compare `preview`, titled `refactor: merge preview into dev after v1.0.1`, merged with **Create a merge commit**. This is the only time `dev` takes a merge commit.
5. **Delete the branch:** `git push origin --delete hotfix/login-crash && git branch -D hotfix/login-crash`
6. **Both developers sync** ([4.1](#41-sync-your-branch)).

Don't skip steps 3 and 4: without them, the next promotion and release can bring the bug back.

---

## 11. Troubleshooting

| Problem                                            | Fix                                                                                                                                                             |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Push rejected: `non-fast-forward` / `fetch first`  | You rebased or reset. `git push --force-with-lease` (your own branch only).                                                                                     |
| `fatal: The current branch has no upstream branch` | `git push -u origin <branch>`, or set `push.autoSetupRemote` ([Section 2.4](#24-one-time-developer-setup)).                                                     |
| PR shows commits already in `dev`                  | You didn't reset after your last merge. No new work: [reset](#6-after-a-pr-is-merged). New work: `git rebase --onto origin/dev <last-merged-commit-sha> dev-ak` |
| Rebase is a mess                                   | `git rebase --abort`                                                                                                                                            |
| Local `main` / `preview` / `dev` shows old files   | `git switch main && git pull` (`fetch` alone doesn't update local branches).                                                                                    |
| Committed on local `main`, `preview` or `dev`      | `git switch dev-ak && git cherry-pick <sha>`, then `git switch main && git reset --hard origin/main` (same for the branch you committed on).                    |
| Commits lost after a reset or rebase               | `git reflog`, find the SHA, then `git branch rescue <sha>` (kept for at least 30 days).                                                                         |
| Need to switch branches with unfinished work       | `git stash push -m "wip"`, switch, then `git stash pop` when back.                                                                                              |
| Push to `main`, `preview` or `dev` rejected        | Working as intended: open a PR.                                                                                                                                 |

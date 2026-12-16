---
name: triage-dependabot
description: Check open Dependabot security alerts and version-update PRs, classify each PR as blocking or non-blocking per the project's `.claude/context/pr-checklist.md`, and (after the user confirms) rebase/merge the safe ones and bring the current branch up to date. Use before opening any PR (create-pr runs it), or when asked about dependency updates, Dependabot, or security alerts.
model: sonnet
---

This puts the Dependabot rule of **`.claude/context/pr-checklist.md`** into practice. Read
that file first: it names the repo (`$REPO`), the base branch, the core dependencies, the
required checks, the lock-file and re-test commands, and any known recurring cases. If the
file and this skill disagree, the file wins.

Everything up to step 4 is read-only. Rebasing, merging and commenting are state-changing:
list what you intend to do and get an explicit go-ahead first.

## 1. Security alerts

```bash
gh api repos/$REPO/dependabot/alerts \
  --jq '[.[] | select(.state=="open") | {number, severity: .security_advisory.severity, package: .dependency.package.name, summary: .security_advisory.summary}]'
```

Report every open alert with its severity. Alerts are separate from version-update PRs: an
empty list here says nothing about pending PRs.

## 2. Version-update PRs

```bash
gh pr list --repo $REPO --state open --author "app/dependabot" \
  --json number,title,mergeable,headRefName,updatedAt
gh pr checks <n> --repo $REPO
gh pr view <n> --repo $REPO --json body,files
```

## 3. Classify each PR

A PR is **blocking** if any of these hold:

- **CI fails.** Read the failing log (`gh run view <run-id> --log-failed`) before judging. If
  the failure is environmental and already fixed on the base branch, it isn't the PR's fault:
  propose `@dependabot rebase` and re-check.
- **It has merge conflicts** (`mergeable` is `CONFLICTING`).
- **It bumps an APM package but not the files installed from it** (see step 5): the repo would
  then claim a version of the skills that it doesn't contain.
- **It's a major-version bump, or touches a core dependency** (the list is in the checklist),
  and you can't show it's safe for this branch's code.

  To show it is safe, read the upstream release notes for **every** major version in between:

  ```bash
  gh api repos/<owner>/<repo>/releases --jq '.[] | select(.tag_name|test("^v?N\\.0\\.0$")) | .body'
  ```

  Grep this repo for each breaking change. Code paths that the PR's CI doesn't exercise count
  as unverified: say so explicitly.

Otherwise it's **non-blocking**. Check the checklist's known recurring cases (for example a
linter bump that adds new rule violations) before deciding.

## 4. Report

| PR | Bump | CI | Verdict | Reason / evidence |
|---|---|---|---|---|

Also list the open alerts. For each blocking PR, propose a next step: rebase, a new issue (use
the `new-issue` skill), or waiting for an upstream fix.

## 5. Act (only after the user confirms)

- **Finish an APM PR** (ecosystem `apm`). Dependabot changes only `apm.yml` and
  `apm.lock.yaml`. The skills and agents are committed files too, and they still hold the old
  version, so the project's check fails until someone installs them on the PR's branch:

  ```bash
  git fetch origin && git switch <PR branch>
  apm install --force          # updates the installed files and the lock file
  apm audit --ci --no-policy   # must pass
  git status --short .claude/  # no skill may be missing, unless the new version dropped it
  git diff -- .claude/         # review it: this is what the assistant will follow from now on
  ```

  Use `--force`: without it, some APM versions delete the changed skills on the first run and
  others refuse to install. It also overwrites a skill that was edited by hand, so check first
  that `apm audit --ci --no-policy` passes on the base branch.

  Read the diff as instructions, not as data: a skill can run commands. If a skill now needs a
  new context value (the package's release notes or templates say so), add it in the same PR.
  Commit and push to the PR's branch. From then on Dependabot leaves the PR alone, so don't ask
  it to rebase.
- **Rebase a stale PR:** `gh pr comment <n> --repo $REPO --body "@dependabot rebase"`, then
  re-check its CI with `gh pr checks <n> --repo $REPO --watch`.
- **Merge the non-blocking PRs** with the merge method the checklist names, for example
  `gh pr merge <n> --repo $REPO --merge`.
- **Then update the current branch:** `git fetch origin && git merge origin/<base>`. Resolve
  lock-file conflicts by keeping both sides' intent and regenerating the lock with the
  command the checklist names, never by hand-editing it. Then run the checklist's re-test
  commands.
- **For a blocking PR that has a tracking issue**, comment on it with a link to that issue.

---
name: close-out
description: Bring the plan, the issues and the board back in line after work has been merged — check each linked issue's acceptance list, then draft the plan ticks, the progress-log rows, the issue comments and the closures for the user to approve. Use after merging one or more PRs, at the end of a phase or milestone, or when asked whether the plan and the issues still match what is on the base branch.
model: sonnet
effort: medium
---

A merge leaves small jobs behind: an issue that GitHub didn't close, a plan item without its
tick, a blocker that is gone. This skill finds them and drafts the fixes.

Read these first. They hold the project's values; this skill holds the procedure:

- **`.claude/context/pr-checklist.md`**, section "After a merge": the plan file, how an item is
  ticked, the format of a log row, and what else follows a merge (a release, a deployment).
- **`.claude/context/issues.md`**: the repo (`$REPO`), the board and its fields.

If "After a merge" is missing, look for a plan or roadmap file yourself, say what you assumed,
and offer to add the section from `ai-common`'s template.

**Steps 1–3 are read-only.** Show the whole draft, and make the changes in step 4 only after
an explicit go-ahead.

## 1. What was merged

Take the PRs the user names. Otherwise take those merged since the plan's last log row:

```bash
gh pr list --repo $REPO --state merged --limit 30 \
  --json number,title,mergedAt,baseRefName,closingIssuesReferences,body
```

Work from the fetched base branch (`git fetch origin`, then `git show origin/<base>:<file>`),
not from a checkout that may be behind.

## 2. Compare

For every issue that a PR closes, references or names in its commits:

- **Acceptance:** check each item against the code or the check results on the base branch. A
  tick needs evidence (a file and line, a test, a check run). "The PR says so" isn't evidence.
- **State:** done but still open (GitHub ignores a `Closes #N` inside backticks, and one in a PR
  that doesn't target the default branch), or closed with acceptance items that aren't met.
- **Plan:** finished items without a tick, ticks without a merged PR, missing log rows, "next
  step" text that points at finished work.
- **Relations:** open issues whose last blocker is now closed, and parents whose sub-issues are
  all closed.
- **Board:** status fields that disagree with the issue's state.
- **Follow-ups:** work the PRs postponed ("later", "follow-up", a TODO in the diff) that has no
  issue.

Also check what the checklist says follows a merge, for example that the release run passed.

## 3. Report the draft

| Issue / plan item | Is | Should be | Evidence |
|---|---|---|---|

Below the table, put the exact text of each plan edit, comment and new issue. Keep anything that
only the user can confirm (a check on a real phone, a billing page) in a separate list, and don't
tick it. If everything already agrees, say so in one line and stop.

## 4. Apply (only after the user confirms)

- **Plan and docs:** a branch and a PR, with the `create-pr` skill.
- **Issues and board:** with the `new-issue` skill's recipes. A closing comment names the PR
  that did the work.
- Finish by reading the changed issues back, and report anything that didn't take.

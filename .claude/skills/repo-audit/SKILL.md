---
name: repo-audit
description: Audit the whole repository for bugs, contradicting logic, design flaws, security issues, technical debt, test gaps, accessibility, doc drift and flawed plans, then reconcile the findings with the GitHub issues and project board. Use when asked to audit, review or health-check the repository (not a single diff — use code-review for that), or periodically before planning a new milestone.
model: opus
effort: high
---

Audit the repository end to end, verify the serious findings yourself, and turn them into
GitHub issue changes the user approves. The project's audit setup lives in
**`.claude/context/audit.md`**: what each explorer reads and hunts for, the repo and board,
the marker line earlier audits used, and which specialist skills to add or leave out. Read it
first, so each audit is comparable with the last one.

This is the **umbrella** audit: the explorers find what is specific to this repo, and step 3
calls the specialist skills that are installed, so no area depends on this file alone.

**Read-only until the user approves.** Steps 1–5 change nothing. Every git/`gh` write in
step 6 needs the user's explicit go-ahead, stage by stage. Approving a plan is not approval
for a batch of writes.

## 1. Context

1. Read `CLAUDE.md` (or `AGENTS.md`), the rule and context files it routes to, the README and
   the roadmap docs.
2. `git log --oneline -40` and `git status`, to know what changed since the last audit.
   Search the issues for the previous audit's marker line to see what is already tracked.

## 2. Fan out: three parallel explorers

Launch all three in **one message** so they run concurrently. Each is read-only and reports
findings as `file:line`, a short quote, an explanation and a severity (high/med/low),
verified against the code rather than guessed. Put the scope and hunt list from the audit
context file into each prompt (explorer agents don't load `CLAUDE.md`).

- **Code**: the source, migrations, tests and build config.
- **Docs, infra and CI**: the docs, task runner, containers, CI workflows, dependency bots and
  the assistant setup (stale skill or command instructions included).
- **GitHub state** (read-only `gh` only): issues with labels and milestones, parent/sub-issue
  and blocked-by relations, board fields, PRs with their closing references, Dependabot PRs
  and alerts, branch protection. Report done-but-open and open-but-done issues, duplicates,
  missing metadata, stale `#N` references and roadmap items with no issue.

## 3. Call the specialists

Go through this table while the explorers run. Invoke each skill that applies with the `Skill`
tool, and each agent with the `Agent` tool. Give them the scope from the audit context file and
tell them to **report only**.

| Area | Call | When |
|------|------|------|
| Technical debt | skill `engineering:tech-debt` | always |
| Tests | skill `engineering:testing-strategy` | always: ask for the gaps, not a new strategy |
| Error handling | agent `pr-review-toolkit:silent-failure-hunter` | there is application code |
| Test quality | agent `pr-review-toolkit:pr-test-analyzer` | coverage is high, but findings slipped through |
| Design | skill `engineering:system-design` | a finding questions the architecture |
| Accessibility | skill `design:accessibility-review` | there is a UI |
| UI consistency | skill `design:design-system`; agent `ui-reviewer` if screenshots exist | there is a UI |
| Dependencies | skill `triage-dependabot`, steps 1–4 | always |
| Assistant setup | skill `claude-md-management:claude-md-improver`, up to its report | there is a `CLAUDE.md` |
| Security | skill `claude-security:claude-security` | the user agrees to its cost |
| This project | the skills listed in the audit context file | as listed there |

- **A skill or agent that isn't installed is never a reason to stop.** Cover its area yourself
  with the explorers' findings, and list it under "Coverage" in the report.
- **Security scan:** it takes long and uses many tokens. Offer it with its cost, once, and go on
  without it unless the user says yes.
- The two `pr-review-toolkit` agents expect a diff. Name the files or packages to read instead.
- Don't invoke a skill that starts its own edits, commits or issues. Where a skill ends with
  "apply the changes", stop before that: its proposals go into the report.
- Drop what the explorers already found, and keep the better evidence.

## 4. Verify before you trust

Explorer and specialist findings are leads, not facts. For every high or P0–P1 finding, read the cited lines
yourself and reproduce it where that's cheap. Drop or downgrade anything that doesn't hold up.
Mark what you reproduced as **[verified]**.

## 5. Report and plan (still read-only)

Write a plan file with:

1. **Findings:** a P0 table (`# | finding | location`), then P1/P2 grouped by theme.
2. **Coverage:** one row per area from step 3: what checked it, or why it wasn't checked.
3. **Hotfix scope:** only the P0s that are low-risk to fix now, on one branch.
4. **GitHub changes**, as a reviewable draft: settings, labels, milestones, board fields,
   edits to existing issues, new epics with sub-issues, relationships. Write every new issue
   body as Problem / Evidence (file:line) / Proposal / Acceptance and end it with the
   project's audit marker line.
5. **Verification** steps.

Ask the user only the few questions that change the outcome.

## 6. Apply (after approval)

- **Hotfix:** follow the project's branch rules, write tests, run the gates from
  `.claude/context/pr-checklist.md`, run `update-documentation`, and open the PR with
  `create-pr`. Branch, commit and PR each need explicit approval.
- **GitHub:** keep the data in a scratch file outside the repo, and apply it in stages
  (settings, labels, milestones, new issues, edits, relationships, board, closures), showing
  the commands and asking before each. Use the `new-issue` skill's recipes. Keep the created
  numbers in a state file so a failed stage can be resumed.
- **Execution briefs:** for issues that a subagent will carry out, let the `issue-planner` agent
  write the brief.
- Finish with a read-only check: no open issue without labels or a milestone, relationships
  as planned, all open issues on the board.

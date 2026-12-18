---
name: ticket-to-pr
description: Take a Jira issue, branch from main/master, implement the fix with TDD, run a subagent code review, open PR(s) (stacked if >15 files), and move the Jira issue to QA.
---

# Ticket to PR

Use when the user gives a Jira issue key or URL and wants it fixed end to end.

## 1. Read the issue
- Fetch it with the Atlassian tools (getJiraIssue). Read summary, description, acceptance criteria, comments.
- If the problem or expected behavior is unclear, ask ONE short clarifying question before coding.

## 2. Create the branch
- Pick the base: `main` if it exists on the remote, otherwise `master`.
- `git fetch`, then branch from the up-to-date base.
- Branch name: `<type>/<ISSUE-KEY>-<short-kebab-summary>` (e.g. `fix/PROJ-123-null-check-export`).
- Never commit directly to main or master.

## 3. Implement the fix (TDD)
Follow red, green, refactor. Use the project's existing test framework and conventions.
- **Red**: first write a failing test that reproduces the bug or captures the acceptance criteria. Run it and confirm it fails for the expected reason (not a typo or setup error). Commit the test on its own.
- **Green**: write the smallest change that makes the test pass. No unrelated refactors. Run the full relevant test suite to check nothing else broke.
- **Refactor**: clean up only the code you touched, keeping all tests green.
- Repeat the cycle for each distinct behavior or acceptance criterion.
- **Keep the change minimal**: touch only what the issue requires, reuse existing patterns and utilities, and avoid drive-by refactors, renames, formatting churn or new dependencies.
- **Architecture decisions go to the user**: if the fix needs a choice that goes beyond a local change (a new module or abstraction, a data model or API change, a new dependency, changing a shared pattern, or several viable approaches), STOP before implementing and ask. Present 2-3 options, each with pros and cons, give your recommendation in one line, and wait for the answer. Never decide these silently. Purely local choices don't need a prompt.
- **Existing patterns that look wrong**: if an existing pattern or utility you would normally reuse looks incorrect or outdated and a better practice exists, don't silently follow it and don't silently replace it. Ask the user: present keeping the existing pattern vs adopting the better practice, with pros and cons (consistency, scope, risk), give your recommendation in one line, and wait for the answer.
- Also run the project's lint/typecheck and fix failures you caused.
- Commit in logical, small commits with messages prefixed by the issue key (test commit first, then the fix).
- If the code can't reasonably be unit-tested (e.g. pure config, styling, or no test setup exists), say so explicitly in the PR instead of silently skipping tests. Add the nearest feasible test (integration or component) when possible.

## 4. Independent review (subagent)
- Spawn a NEW subagent (fresh context, read-only) to review the diff against the base branch.
- Ask it to report only concrete findings, each with file/line, severity and a suggested fix, in two groups:
  1. Inefficiencies (performance, redundant work, needless complexity)
  2. Security issues (injection/XSS, secrets, unsafe input handling, auth gaps, risky dependencies)
- Apply the valid findings, re-run tests, commit. Skip findings that are wrong or out of scope and note why in the PR.

## 5. Size check and splitting
- Count changed files vs the base (`git diff --name-only <base>...HEAD | wc -l`).
- If <= 15 files: one branch, one PR targeting the base.
- If > 15 files: split into a chain of stacked branches, each <= 15 files and each self-contained (builds and passes tests), grouped by logical unit:
  - `<branch>-1` from base, `<branch>-2` from `-1`, `<branch>-3` from `-2`, ...
  - PR 1 targets the base; PR N targets branch N-1.
  - Each PR description states its position in the chain ("2/3, depends on #<previous>") and links the others.
  - Run the review step on each part of the chain.

## 6. Open the PR(s)
- Push and open with `gh pr create`.
- Title: `[ISSUE-KEY] <concise summary>`.
- Assignee: assign the PR to its author, i.e. the user running the flow (`--assignee @me`). Do not assign anyone else.
- Labels: run `gh label list` first and use only labels that already exist in the repo (`--label <name>`). Never create new labels. Pick the ones that fit:
  - type, from the Jira issue type / branch prefix (e.g. bug/fix, feature, enhancement, refactor, chore, documentation)
  - for a stacked chain, a label such as `stacked` if the repo has one
  - any area/team label that clearly matches the touched code
  If no existing label fits, open the PR without labels and mention it in the report.
- Apply the same assignee and labels to every PR in a stacked chain.
- Body, short and clear:
  - **Problem**: 1-3 sentences.
  - **Solution**: 1-4 bullets on what changed and why.
  - **Review notes**: findings from the subagent review that were applied or deliberately skipped.
  - **Jira**: link to the issue.

## 7. Update Jira
- Once the PR(s) are open, transition the issue (transitionJiraIssue) to **QA**. Look up the available transitions first and pick the one whose target status is "QA".
- If no QA transition is available, don't guess another status: tell the user.
- Add a comment with the PR link(s).

## 8. Report
- Reply with the PR link(s), the assignee and labels applied, the Jira status change, and anything skipped or needing human attention. Keep it to a few lines.

## 9. Compact
- As the very last step, after the report, run the `/compact` command to compact the conversation context.

## Guardrails
- Don't force-push shared branches or merge PRs.
- If tests can't run or fail for pre-existing reasons, say so in the PR instead of hiding it.

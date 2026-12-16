<div align="center">

# 🎫 → 🔀 ticket-to-pr

**Hand Claude a Jira ticket. Get back reviewed, test-driven pull requests and a ticket waiting in QA.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![Claude skill](https://img.shields.io/badge/Claude-skill-d97757.svg)](#install)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

</div>

---

Most of the work between "ticket assigned" and "ticket in QA" is routine: read the issue, branch, write a test, fix, get a review, split a big diff, open the PR, move the card. `ticket-to-pr` is a [Claude skill](https://docs.claude.com) that does that whole loop for you, the same way every time.

```
/ticket-to-pr PROJ-123
```

## Why you might like it

- **Test-driven by default.** Red, green, refactor: a failing test is committed first, then the smallest fix that makes it pass.
- **A second pair of eyes.** A fresh, read-only subagent reviews the diff for inefficiencies and security issues before anything is pushed.
- **Reviewable PRs.** Diffs over 15 files are split into a **stacked chain** of self-contained PRs, each linked to its neighbours.
- **Tidy pull requests.** Clear title (`[PROJ-123] ...`), Problem / Solution / Review notes / Jira body, assigned to you, tagged with labels that already exist in your repo.
- **Jira stays in sync.** The issue moves to **QA** and gets a comment with the PR link(s).
- **Safe by design.** Never commits to `main`/`master`, never force-pushes shared branches, never merges, never invents labels or statuses.

## How it works

```mermaid
flowchart LR
    A[Jira issue] --> B[Branch from main/master]
    B --> C[TDD: red → green → refactor]
    C --> D[Subagent review]
    D --> E{More than 15 files?}
    E -- no --> F[1 PR]
    E -- yes --> G[Stacked PRs]
    F --> H[Assign + label]
    G --> H
    H --> I[Jira → QA + comment]
    I --> J[Report + /compact]
```

| # | Step | What happens |
|---|------|--------------|
| 1 | Read the issue | Summary, description, acceptance criteria, comments. At most one clarifying question. |
| 2 | Branch | `<type>/<ISSUE-KEY>-<summary>` from an up-to-date `main` (or `master`). |
| 3 | Fix with TDD | Failing test first, minimal fix, refactor, lint and typecheck. |
| 4 | Independent review | Fresh subagent reports findings; valid ones are applied. |
| 5 | Size check | 15 files or fewer: one PR. More: a stacked chain. |
| 6 | Open PR(s) | `gh pr create`, assigned to you, with matching existing labels. |
| 7 | Update Jira | Transition to QA, comment with the PR link(s). |
| 8 | Report | A few lines: links, labels, what was skipped. |
| 9 | Compact | Runs `/compact` to free up context. |

The full, authoritative instructions are in [`SKILL.md`](./SKILL.md).

## Requirements

| Needs | Why |
|-------|-----|
| Claude Code (or a Claude surface with skills and subagents) | Runs the skill |
| Atlassian / Jira connector | Reads the issue, transitions it, comments |
| [GitHub CLI](https://cli.github.com/) (`gh`), authenticated | Opens PRs, lists labels |
| A git repo with a test framework | TDD needs something to run |

## Install

**Claude Code**

```bash
git clone <repo-url> ticket-to-pr
cp -R ticket-to-pr ~/.claude/skills/ticket-to-pr
```

Use `<project>/.claude/skills/ticket-to-pr` to install it for a single project only.

**Claude (web / desktop)**

Zip the folder (with `SKILL.md` at the top level or inside a single folder) and upload it as a custom skill in your Claude settings, if your plan and organization allow it.

## Usage

```
/ticket-to-pr PROJ-123
/ticket-to-pr https://your-company.atlassian.net/browse/PROJ-123
```

Or just ask: *"Take PROJ-123 from ticket to PR."*

## Make it yours

Everything is plain Markdown in `SKILL.md`, so tuning it is a text edit:

| Want to change | Where |
|----------------|-------|
| Base branch rules or branch naming | Step 2 |
| Test approach (drop or relax TDD) | Step 3 |
| Review focus (e.g. add accessibility) | Step 4 |
| Stacked-PR threshold (default 15 files) | Step 5 |
| PR template, labels, assignee | Step 6 |
| Target Jira status (default "QA") | Step 7 |
| Skip the final `/compact` | Step 9 |

## FAQ

**Will it merge my PR?** No. It opens PRs and stops.

**What if my Jira workflow has no "QA" status?** It won't guess another one. It tells you and leaves the status alone.

**What if the repo has no matching labels?** It opens the PR without labels and says so in the report.

**Does it work without Jira?** Not yet: the issue and transition steps use Jira. Ideas for other trackers are welcome.

## Contributing

Ideas, issues and pull requests are welcome: open an issue to suggest an improvement. Keep changes small, explain the workflow problem they solve, and update `SKILL.md` and this README together.

## License

[MIT](./LICENSE)

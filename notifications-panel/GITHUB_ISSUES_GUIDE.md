# GitHub issues guide — notifications-panel

Use this doc so issues stay searchable, scoped, and easy to ship in small increments.

## When to create an issue

**Create an issue when:**

- There is a concrete problem, idea, or task that someone else might pick up later (even if you plan to do it yourself).
- The work deserves a permalink, discussion, or link from a PR (`Fixes #123`).
- You need to track acceptance criteria, decisions, or blockers outside of a single PR.

**Prefer not to open a duplicate issue when:**

- The same bug or request already exists — add a comment or reaction on the existing issue and use label `duplicate` on the new one if you opened it by mistake, then close it.
- The change is trivial and fully described in an already-linked PR with no extra context needed (team judgment; when in doubt, open a short issue).

**Split vs. combine:**

- One issue should usually map to **one shippable slice** (one PR or a tight series). If the description reads like a multi-week roadmap, break it down (see [Sub-issues and breakdowns](#sub-issues-and-breakdowns)).

## How to create a good issue

1. **Search first** — Look for duplicates; link related issues instead of re-stating them.
2. **Title** — Imperative and scoped (`Add dismiss action to notification row`, not `Fix stuff`).
3. **Opening context** — One short paragraph: user-facing goal, developer-visible symptom, or motivation.
4. **Acceptance criteria** — Bullet list of observable outcomes (what “done” means).
5. **Out of scope** — Boundaries so follow-up work becomes its own issue, not scope creep.
6. **Links** — Designs, ADRs, related PRs, or parent/child issues.

Use **task lists** in the body for internal checklists; use **linked issues** (or sub-issues, if enabled) when each line item should be its own trackable unit of work.

## Sub-issues and breakdowns

**Parent / epic issue**

- Use for a theme that spans multiple PRs (“Notification panel MVP”, “Accessibility pass”).
- Keep the parent description high-level: goal, constraints, links.
- List child work as **linked issues** or GitHub **sub-issues** (same idea: children close independently; parent closes when the agreed scope is complete).

**Child / sub-issue**

- Each child should be **small enough to review** and have its own acceptance criteria.
- Reference the parent in the child body (`Part of #42` / `Tracked by #42`) so navigation works both ways.
- Avoid deep nesting beyond parent → children unless the repo workflow really needs it; prefer a flat list of siblings under one epic.

**When to use a sub-issue vs. a checklist**

- **Checklist only** (`- [ ]` in markdown): fine for steps that do not need their own discussion, assignee, or closing separately.
- **Separate issue or sub-issue**: when work can be parallelized, owned by different people, or merged in different PRs with its own history.

## Labels (this repo)

These match the labels configured in the repository. Use **one primary type** where it fits (`bug`, `enhancement`, or `documentation`); add **community** labels when applicable; use **lifecycle** labels to close unproductive threads.

| Label | When to use |
|--------|-------------|
| `bug` | Something isn’t working—incorrect behavior, regression, or broken flow. |
| `enhancement` | New feature or improvement to existing behavior (not a fix to spec). |
| `documentation` | Improvements or additions to docs only (README, guides, API comments where “docs” is the deliverable). |
| `question` | You need clarification before work can be scoped; convert to `enhancement` or `bug` once requirements are clear. |
| `good first issue` | Small, bounded task suitable for a newcomer (clear repro or clear “where to change”). |
| `help wanted` | Extra attention is needed—maintainers welcome outside contributions or design input. |
| `duplicate` | This issue or PR duplicates an existing one; link the canonical issue and close. |
| `invalid` | Not actionable for this repo (wrong project, support request that doesn’t belong here, etc.). |
| `wontfix` | A deliberate decision not to implement; leave a short reason in a closing comment. |

**Tips**

- Don’t label the same issue as both `bug` and `enhancement`; pick the best fit.
- `question` issues should either be answered and closed or relabeled once they become concrete work.

## Writing a good issue (quick reference)

- **Title:** imperative, scoped.
- **Context:** user-facing goal or developer symptom in one short paragraph.
- **Acceptance criteria:** observable outcomes.
- **Out of scope:** explicit boundaries.
- **Links:** related PRs, designs, ADRs, parent/child issues.

## Milestones

- Keep milestones **timeboxed or outcome-based** (e.g. “MVP read path”, “Polish & accessibility”).
- Prefer **many small issues** over one mega-issue; link related issues in the description.

## Pull requests

- Reference issues with **`Fixes #123`** or **`Refs #123`** in the PR description so GitHub connects history.
- Keep PRs review-sized; split refactors behind separate issues when possible.

## Definition of done (default)

- Acceptance criteria satisfied (or updated with explicit follow-ups filed).
- No known regressions for the touched flows.
- Documentation or implementation notes updated when behavior or setup changes.

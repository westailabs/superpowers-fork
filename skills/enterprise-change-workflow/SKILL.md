---
name: enterprise-change-workflow
description: "Use when implementing a bug fix, feature, refactor, or tech debt task in any West AI Labs project. Use when generating or reviewing a pull request. Use when planning or executing a deployment across Nebulus or Forge projects."
---

# Skill: Enterprise Software Change Workflow

## Purpose
Standard operating procedure for any change to a West AI Labs codebase.
Extends the base Superpowers workflow with West AI Labs guardrails:
CHANGELOG discipline, Ansible-first infra, and environment promotion gates.

## Relationship to Superpowers Base Skills

| This Skill Step | Superpowers Skill |
|-----------------|-------------------|
| Step 1 — Understand | brainstorming |
| Step 2 — Branch | using-git-worktrees |
| Step 3 — Blast Radius | writing-plans |
| Step 4 — Test First | test-driven-development |
| Step 5 — Make the Change | subagent-driven-development |
| Steps 6 & 7 — Review + PR | requesting-code-review |
| Steps 9 & 10 — Deploy + Validate | finishing-a-development-branch |

## Workflow

### Step 1 — Understand
- Read the full requirement or ticket before acting
- Identify WHY the change is needed, not just what
- Reproduce bugs against the running system before touching code
- Surface ambiguities as questions — blockers belong here, never mid-implementation

### Step 2 — Branch
- Create: `feature/TICKET-123-short-description`
- Never commit to `main` or `develop` directly
- One branch per ticket

### Step 3 — Blast Radius
- Trace the full code path end-to-end before writing anything
- Identify downstream consumers, shared libs, DB dependencies
- **Infrastructure changes:** Ansible role first — never raw commands (`pip install`, `brew install`, `launchctl`)
  - Write/update the Ansible role in `nebulus-mac-mini-4-pro/` (nebulus) or `shurtugal-lnx/` (shurtugal)
  - Required for DR and change control
- Document what could break before writing code

### Step 4 — Test First
- Define acceptance criteria ("done looks like X") before coding
- Write unit tests alongside the change, never after
- Integration tests for any interface boundaries

### Step 5 — Make the Change
- Smallest viable change that satisfies the requirement
- No scope creep — stay in the ticket
- Comment the WHY, not the WHAT
- Update `AI_INSIGHTS.md` if the change is AI-assisted

### Step 6 — Self-Review
- Run: `git diff develop...HEAD`
- Remove debug code, dead code, stray log statements
- Verify naming consistency with the surrounding codebase
- **Update `CHANGELOG.md`** — log what changed, why, and any decisions made (mandatory)

### Step 7 — Pull Request
- Description covers: what changed, why it changed, how to validate
- Link the originating ticket or conversation
- Assign specific reviewers if applicable

### Step 8 — CI/CD Validation
- All checks must be green: lint, tests, security scans
- Fix failures — never suppress or skip pipeline checks

### Step 9 — Environment Promotion
- West AI Labs standard: `develop → main`
- Never skip — no "just this once" under deadline pressure
- Multi-environment reference: Dev → QA → Staging → Production

### Step 10 — Post-Deploy Validation
- Smoke test the specific change
- Monitor logs and metrics for 30 minutes
- Rollback plan documented and ready before deploying

## West AI Labs Standing Rules

| Rule | Step | Detail |
|------|------|--------|
| CHANGELOG.md | 6 | Always update — what changed, why, decisions made |
| AI_INSIGHTS.md | 5 | Update when change is AI-assisted |
| Ansible-first | 3 | All infra changes via Ansible role, never raw commands |
| No direct main/develop | 2 | Feature branches only |
| Blockers surface early | 1 or 3 | Never mid-implementation |

## Guiding Principle
> Leave the codebase better than you found it —
> but don't redecorate the house when you came to fix a leaky faucet.

## Notes
- This workflow applies regardless of change size
- Pull upstream Superpowers updates regularly:
  `git fetch upstream && git merge upstream/main`
- Version this skill as West AI Labs standards evolve

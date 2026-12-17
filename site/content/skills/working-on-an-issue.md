---
title: "Working on an Issue"
description: "Hands-off implementation of GitHub issues, reviewed at the PR"
---

Implement a GitHub issue end to end without mid-flow approval gates: scoped reconnaissance, verification-first planning, TDD implementation, and a pull request that is code reviewed and fixed before it reaches the developer as the single review point.

## Supported coding agents

| Coding agent | Supported |
|-------|:---------:|
| Claude Code | ✓ |
| Codex CLI | ✓ |
| OpenCode | ✓ |
| Cursor | ✓ |

## How to use it

Use this skill when:

- Asked to work on or implement a GitHub issue
- Given an issue URL or issue number

To start, provide the issue URL or number.

Before proceeding, the agent confirms the pre-flight checklist:

- Issue URL or number obtained
- Repository cloned and a work branch created (`issue-<number>-<short-slug>`)
- `CLAUDE.md` exists (or run `setting-up-a-project` first)

Not every issue qualifies. Issues labelled `epic`, and issues that bundle independent changes, are routed to `issue-decomposition` first, and issues too vague to restate as testable acceptance criteria are routed to `requirement-elicitation` instead of being implemented on guesswork.

## Features

**Updates linked GitHub Projects automatically**
Before recon starts, the agent checks whether the issue belongs to any GitHub Projects (v2) via the GraphQL API. If it's tracked in one or more, it moves the issue to an "in progress" style status in every one of them, so project boards reflect that work has begun. Missing project scope or an unmatched status option doesn't block the workflow — it's noted as a caveat and the agent moves on.

**Hands-off by default — the PR is the approval gate**
There are no approval checkpoints during the work. Plans are saved to `docs/plans/issue-<number>-plan.md` and implementation proceeds immediately; the developer reviews the finished work on the pull request, where every assumption and verification result is recorded.

**Scoped reconnaissance with a hard budget**
Exploration exists to locate the change, not to understand the codebase. The agent starts from identifiers the issue names, expands at most one hop, and stops as soon as it knows which files change, which pattern to follow, and which tests cover the area. If about ten targeted searches don't produce that list, the issue is treated as underspecified and sent back rather than explored harder.

**Verification-first planning**
The verification plan (via `writing-verification-plans`) is written before the implementation plan, because acceptance criteria define done. After implementation the plan is executed and the results are logged; a PR is never opened with failing verification, and failures are root-caused with systematic debugging rather than patched over.

**Assumptions documented, scope protected**
Ambiguity is resolved with the narrowest interpretation and recorded in the plan and PR — but assumptions may only resolve *how*, never shrink *what* the issue asks for. `Fixes #<number>` is used only when every named request is addressed; anything split out or deferred is flagged with `Refs #<number>` instead.

**Reviewed and fixed before handoff**
As soon as the PR is open, the agent runs a code review of it with the best reviewer the harness has: Claude Code's `/code-review`, then `superpowers:requesting-code-review`, then a fresh subagent that sees only the diff and the issue. It fixes every finding that is about the PR's own changes, re-runs the verification plan, pushes, and reviews again, until a review comes back clean or three rounds have run. Findings outside the issue's scope are not fixed. They are listed in the PR as recommended follow-up issues. The PR body records what each round found and the commit that fixed each finding.

**Clear stop conditions**
When genuinely blocked — missing credentials, contradictory requirements — the agent comments on the issue and stops instead of guessing through it.

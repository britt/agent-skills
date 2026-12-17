---
name: working-on-an-issue
description: Use when asked to work on, read, or implement a GitHub issue - hands-off workflow (understand, scoped recon, verification plan, implementation plan, implement, verify, PR, code review and fix) with no mid-flow approval gates; assumptions are documented in the plan and PR, and the developer reviews a pull request that has already been code reviewed and had its findings fixed
---

# Working on an Issue

**Announce at start:** "I'm using the working-on-an-issue skill to implement this GitHub issue."

## Overview

A hands-off workflow for implementing GitHub issues. There are no approval gates before the pull request: the developer reviews finished work on the PR, so every judgment call you make must be recorded where they will see it. The PR goes through a code review, and its findings are fixed, before the developer is asked to look at it.

**Core principle:** Understand → Update project status → Recon → Plan verification → Plan implementation → Implement → Verify → PR → Review and fix

**Create TodoWrite todos for the pre-flight checklist and each numbered step below.**

## When to Use

- Developer asks to work on or implement a GitHub issue
- Developer provides an issue URL or number

## When NOT to Use

- Issue is labelled `epic` or bundles multiple independent changes → run `issue-decomposition` first. The sizing check in step 1 catches an issue that is too big without either signal
- Issue is too vague to restate as testable acceptance criteria → run `requirement-elicitation`, or comment on the issue with your questions, and stop
- Triaging or labeling incoming issues → `triage-new-issues`

## Pre-flight Checklist

- [ ] Issue URL or number obtained
- [ ] Repository cloned; work branch created: `issue-<number>-<short-slug>`
- [ ] CLAUDE.md exists (or run `setting-up-a-project` first)

## The Process

### 1. Read the Whole Issue

Get the issue **and its comments**: `gh issue view <number> --comments` (or GitHub MCP tools, or ask for pasted content). Comments often supersede the body — the latest clarification wins. Check for linked or duplicate PRs already addressing it.

**Sizing check:** restate the issue as 1–5 testable acceptance criteria. If you can't, take the off-ramp in When NOT to Use instead of proceeding.

Do not invent requirements. Where the issue is ambiguous, choose the narrowest interpretation that satisfies the text and record it as an assumption — assumptions go in the plan file and the PR description, never unstated.

**Assumptions resolve ambiguity in *how*, never reduce *what* the issue asks for.** Dropping a named request ("deferred the tour") is not an assumption — it's a scope cut, and scope cuts go through `issue-decomposition`, not the assumptions list. Manufacturing acceptance criteria the issue never stated to pass the sizing check is the same violation.

### 2. Update Linked Project Status

Check whether the issue belongs to any GitHub Projects (v2). If it does, move it to an "in progress" style status in **every** project it belongs to before starting recon — this is what signals to anyone watching a board that work has actually begun.

Query the issue's project items via GraphQL (`gh issue view --json` does not expose Projects v2 membership):

```bash
gh api graphql -f query='
  query($owner: String!, $repo: String!, $number: Int!) {
    repository(owner: $owner, name: $repo) {
      issue(number: $number) {
        projectItems(first: 20) {
          nodes {
            id
            project { id title number }
          }
        }
      }
    }
  }' -F owner=<owner> -F repo=<repo> -F number=<number>
```

If `projectItems.nodes` is empty, the issue isn't tracked in any project — skip the rest of this step.

For each project item returned, look up its status-like single-select field and options, then set it:

```bash
gh project field-list <project-number> --owner <owner> --format json   # locate the status field id + target option id
gh project item-edit --id <item-id> --project-id <project-id> \
  --field-id <status-field-id> --single-select-option-id <in-progress-option-id>
```

- Field and option names vary by project (`Status`/`In Progress`, `Doing`, `Started`, ...) — match case-insensitively on the option that most plausibly means "work has begun." If no such option exists, skip that project and note it rather than guessing.
- Do this for every project item found, not just the first — an issue can belong to more than one project.
- If the `gh` token lacks project scope or the update otherwise fails, don't block the workflow — record it as an assumption/caveat in the plan file and PR, and continue.

### 3. Scoped Reconnaissance

The issue bounds the exploration. Recon exists to *locate the change*, not to understand the codebase.

Stop exploring the moment you can answer all three:
1. Which files will change?
2. Which existing pattern or convention will the change follow?
3. Which tests cover this area?

**Budget:** start from files, symbols, and error messages the issue names; expand at most one hop (direct callers/callees and their tests). Check callers only to confirm the fix won't break them, then stop — "who uses this everywhere and how" is an architecture survey, not recon. If roughly 10 targeted searches haven't produced the file list, more exploration will not fix it — the issue is underspecified; take the off-ramp.

**Forbidden:** reading whole directories "for context", tracing beyond one hop, architecture surveys.

### 4. Write the Verification Plan

Use the `writing-verification-plans` skill. This comes before the implementation plan because acceptance criteria define done and constrain the implementation.

### 5. Write the Implementation Plan

Use `superpowers:writing-plans` (if available) or write a brief plan covering: what changes, which files, order of implementation, risks, and the assumptions from step 1. Save to `docs/plans/issue-<number>-plan.md`, then proceed — do not wait for approval.

### 6. Implement

- Follow TDD practices if `TDD.rules.md` is present (a project-level TDD rules file, if the repo defines one)
- Commit after each logical change; reference the issue in commit messages (e.g. `fix: handle empty input (#123)`)
- Unexpected complexity that invalidates the plan → update the plan file and note it for the PR description
- Genuinely blocked (missing credentials, contradictory requirements) → comment on the issue and stop

### 7. Execute Verification

Run the verification plan and record results in the log format from `writing-verification-plans`.

**If verification fails:** use `superpowers:systematic-debugging` to find the root cause — do not patch symptoms — then fix, re-run, and update the log. Never open the PR with failing verification (`superpowers:verification-before-completion` applies).

### 8. Open the Pull Request

Push the branch and create the PR: `gh pr create`. The PR body must include:

- `Fixes #<number>` so merging closes the issue — only if every named request in the issue is addressed; if anything was split out or deferred, use `Refs #<number>` and say what remains open
- Summary of the change
- Assumptions made (from the plan)
- Verification log results

**The PR is the approval gate.** Everything a reviewer needs to judge the work goes in it. It is not ready for the developer yet: step 9 comes first.

### 9. Review and Fix

Start as soon as the PR exists. Nobody has to ask for the review, and the developer should not see the PR as finished until this step is done.

**Each round:**

1. **Review the PR diff against its base branch.** Use the first reviewer on this list that the harness has:
   1. Claude Code's `/code-review` on the PR, for example `/code-review high <PR#>`
   2. `superpowers:requesting-code-review`
   3. A fresh subagent given the PR diff (`gh pr diff <PR#>`) and the issue text, and nothing else. Leave out the plan, your reasoning, and any summary of what you did: a reviewer that has heard the implementer's view tends to agree with it.

   If the harness has none of the three, write that in the review record and hand the PR over as unreviewed. Rereading your own diff does not count as a review.
2. **Sort every finding.** A finding is **in scope** if it is about the PR's own changes and what the issue asked for. Everything else is **out of scope**: an existing bug in a file the PR touched, an unrelated improvement, anything the issue didn't ask for.
3. **Fix every in-scope finding.** Each fix follows the step 6 rules: one commit per logical change, with the issue referenced in the message. Disagreeing with a finding is not a reason to skip it. The one exception is a finding you can show is factually wrong, with a command's output or a test: record it as rejected, with that evidence, and leave the code alone.
4. **Don't fix out-of-scope findings.** Fixing them is scope creep. List each one in the PR under `## Recommended follow-up issues` with a one-line title and why it matters, so the developer can decide whether to file it. Don't file the issues yourself.
5. **Re-run the verification plan** (step 7) and update the verification log in the PR. A failure is handled as in step 7. Never leave the PR with failing verification.
6. **Push, then start the next round** with a new review of the updated PR.

**Stop** when a round returns no in-scope findings, or after **3 rounds**, whichever comes first. If in-scope findings remain after round 3, list them in the PR as unresolved. Do not start a fourth round and do not describe the PR as clean.

**Record the review in the PR body** (`gh pr edit <PR#> --body-file <file>`), under `## Code review`. For each round, give the reviewer used, every finding, and what happened to it: the commit that fixed it, `rejected` with the evidence, `out of scope` (and listed under Recommended follow-up issues), or `unresolved`. A round with no findings is recorded too ("Round 2: no findings"). If your instructions squash the branch (for example a one-commit history contract from `working-on-an-epic`), name the squashed commit.

```markdown
## Code review

Reviewer: `/code-review high`

- Round 1: 2 findings
  - Empty input reaches `parse()` unguarded: fixed in `a1b2c3d`
  - `retry()` swallows the timeout error (code from before this PR): out of scope, see follow-ups
- Round 2: no findings

## Recommended follow-up issues

- **`retry()` swallows timeout errors**: callers can't tell a timeout from success, so failed uploads are reported as done
```

Only now is the PR ready for the developer.

## Absolute Rules

- **No scope creep**: Only implement what's specified
- **Assumptions documented, never silent**: Narrowest reasonable interpretation, recorded in plan and PR
- **Verification before PR**: The task is incomplete until verification passes
- **Reviewed before handoff**: The PR isn't done until a review comes back clean or the 3-round cap is hit, and the review is recorded on the PR
- **Fix in-scope findings, list the rest**: Out-of-scope findings become recommended follow-up issues in the PR, never fixes
- **Blocked = comment and stop**: Comment on the issue and stop — do not guess through contradictions

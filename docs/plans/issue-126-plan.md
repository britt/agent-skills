# Implementation Plan: Issue #126, remove estimation and auto-review the PR

## Change

1. `skills/working-on-an-issue/SKILL.md`
   - When NOT to Use: drop the "bigger than 8 points by `estimating-work-items`" signal. Keep the `epic` label and "bundles multiple independent changes".
   - Add step 9, **Review and Fix**: review the PR with the best available reviewer, fix every in-scope finding, list out-of-scope findings as recommended follow-up issues, re-run verification, push, repeat until clean or 3 rounds, and record it all in the PR body.
   - Update the frontmatter `description`, the Overview, the Core principle line and Absolute Rules.
2. `skills/estimating-work-items/SKILL.md` and `skills/estimating-change-footprint/SKILL.md`: remove the Integration lines that say `working-on-an-issue` uses their output.
3. `skills/working-on-an-epic/SKILL.md`: child PRs arrive reviewed, so the coordinator does not review them. The child prompt, the verify step, the report, Absolute Rules and Common Mistakes are updated to match.
4. Versions, following the pattern of #112: each edited skill, and each bundle that carries one, is bumped.
5. `./sync-agents-skills.sh` regenerates the copies under `bundles/` and `claude-plugin/`.
6. The two site pages (`site/content/skills/working-on-an-issue.md`, `working-on-an-epic.md`) describe the new behaviour.

## Versions

| Item | From | To |
|---|---|---|
| `working-on-an-issue` | 1.5.0 | 1.6.0 |
| `working-on-an-epic` | 3.0.0 | 3.1.0 |
| `estimating-work-items` | 1.4.0 | 1.4.1 |
| `estimating-change-footprint` | 0.2.0 | 0.2.1 |
| `britts-agent-skills` bundle | 7.4.1 | 7.5.0 |
| `project-foundations` bundle | 2.11.0 | 2.12.0 |
| `llpm` bundle | 1.9.0 | 1.9.1 |
| `chat` bundle | 1.5.0 | 1.5.1 |

## Risks

- The epic's one-commit history contract conflicts with "the commit that fixed each finding". The review step says to name the squashed commit when the branch is squashed.
- A child could report done before its review finishes. The child prompt's sentinel now waits for the review step, and the coordinator's verify step checks for the `## Code review` section.

## Assumptions

- The review is recorded in the PR body under `## Code review`. The issue allowed a PR comment or a body section; a body section is what `working-on-an-epic` can check for.
- The loop stops when a round has no **in-scope** findings. A round that returns only out-of-scope findings has nothing to fix, so reviewing again would return the same list.
- An in-scope finding that can be shown to be factually wrong, with a command's output or a test, is recorded as rejected and not "fixed". Disagreement alone is not enough. The issue says "fix every in-scope finding" and does not mention false positives.
- If the harness has none of the three reviewers, the skill says to record the PR as unreviewed. The issue does not cover this case.
- The round cap is 3, the number the issue suggested.
- `working-on-an-epic` still treats a child bigger than 8 points as an epic. The issue removes estimation from `working-on-an-issue` only.
- The GitHub Projects status update (step 2) could not be done: the `gh` token returned "Resource not accessible by integration" for the issue's project items.
- "Edit only the source skills under `skills/`" is read as "do not hand-edit the generated copies". Version manifests, the marketplace description and the two site pages are edited by hand, as #112 did.

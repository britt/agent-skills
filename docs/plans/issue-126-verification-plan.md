# Verification Plan: Issue #126

The change is to skill text, so the scenarios run against the real files and the repo's real check scripts.

| # | Scenario | Expected |
|---|---|---|
| 1 | `grep -n -i "story point\|points\|estimating-work-items\|estimating-change-footprint" skills/working-on-an-issue/SKILL.md` | No matches |
| 2 | `grep -n "working-on-an-issue" skills/estimating-work-items/SKILL.md skills/estimating-change-footprint/SKILL.md` | No matches |
| 3 | Read step 9 of `skills/working-on-an-issue/SKILL.md` | It runs a review after the PR is created, names the three reviewers in order, fixes every in-scope finding, re-runs verification, and repeats until a clean review or a 3-round cap |
| 4 | Same step | Out-of-scope findings are not fixed and are listed under `## Recommended follow-up issues` |
| 5 | Same step | Findings and fix commits are recorded on the PR under `## Code review` |
| 6 | Read `skills/working-on-an-epic/SKILL.md` | It says child PRs arrive reviewed, tells the coordinator not to review them, and puts each child's follow-ups in the report |
| 7 | Read the frontmatter `description`, the Core principle line and Absolute Rules of `working-on-an-issue` | All three mention the review step |
| 8 | `./sync-agents-skills.sh`, then `./check-bundles.sh`, `./check-claude-plugin.sh`, `./check-versions.sh` | All exit 0 |
| 9 | `./check-plugin-spec.py` | Exit 0 (the description is still within 1024 characters) |
| 10 | `git status --porcelain` after a second `./sync-agents-skills.sh` | No new changes (generated copies are current) |

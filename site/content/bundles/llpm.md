---
title: "LLPM (Bundle)"
description: "LLPM's product-management and project-management skills, bundled for supported coding agents"
weight: 30
aliases:
  - /skills/llpm/
---

A curated bundle of LLPM's product-management and project-management skills: requirements, specs, user stories, stakeholders, meetings, triage, risk, and timeline/dependency planning.

## Supported coding agents

| Coding agent | Supported |
|-------|:---------:|
| Claude Code | ✓ |
| Codex CLI | ✓ |
| OpenCode | ✓ |
| Cursor | ✓ |

## Install

```bash
# Claude Code
/plugin marketplace add britt/agent-skills
/plugin install llpm@britts-agent-skills

# Codex CLI
codex plugin marketplace add britt/agent-skills
codex plugin install llpm@britts-agent-skills
```

In Cursor, add `britt/agent-skills` as a team marketplace and install `llpm` from **Customize**. See the [home page]({{< relref "_index.md" >}}) for every installation method.

## Included Skills

| Skill | Description |
|-------|-------------|
| [At-Risk Detection]({{< relref "skills/at-risk-detection.md" >}}) | Proactively identify at-risk issues and PRs: stale items, blocked work, deadline risks, scope creep, and unassigned high-priority items. |
| [Context-Aware Questions]({{< relref "skills/context-aware-questions.md" >}}) | Identify information gaps in project context and generate actionable questions to surface missing requirements. |
| [Dependency Mapping]({{< relref "skills/dependency-mapping.md" >}}) | Generate Mermaid dependency graphs showing issue relationships, blocking chains, and critical paths. |
| [Estimating Work Items]({{< relref "skills/estimating-work-items.md" >}}) | Size issues and epics with story points on a powers-of-two scale, recorded as a label, an Estimate section, and a project field. |
| [Idea to Design]({{< relref "skills/idea-to-design.md" >}}) | Transform raw idea notes into comprehensive design documents with research and decisions. |
| [Issue Decomposition]({{< relref "skills/issue-decomposition.md" >}}) | Decompose project descriptions into well-structured GitHub issues with user stories, acceptance criteria, and estimates. |
| [Prepare Meeting Agenda]({{< relref "skills/prepare-meeting-agenda.md" >}}) | Generate meeting agendas from recent issues, PRs, and notes for sprint planning, retros, and standups. |
| [Project Planning]({{< relref "skills/project-planning.md" >}}) | Orchestrate comprehensive project planning with issues, architecture diagrams, dependency maps, and timelines. |
| [Requirement Elicitation]({{< relref "skills/requirement-elicitation.md" >}}) | Adaptive conversational wizard for eliciting project requirements across functional, nonfunctional, and edge-case dimensions. |
| [Stakeholder Tracking]({{< relref "skills/stakeholder-tracking.md" >}}) | Define stakeholder personas and track their goals to ensure all perspectives are addressed. |
| [Stakeholder Updates]({{< relref "skills/stakeholder-updates.md" >}}) | Craft clear, concise stakeholder communications with appropriate context and framing. |
| [Timeline Planning]({{< relref "skills/timeline-planning.md" >}}) | Generate Mermaid Gantt charts for project timelines with phases, dependencies, and milestones. |
| [Triage New Issues]({{< relref "skills/triage-new-issues.md" >}}) | Review new GitHub issues, assess priority and urgency, suggest labels, and recommend assignees. |
| [Writing Product Specs]({{< relref "skills/writing-product-specs.md" >}}) | Write comprehensive product specification documents. |
| [Writing User Stories]({{< relref "skills/writing-user-stories.md" >}}) | Write properly formatted user stories with Given-When-Then acceptance criteria and an INVEST quality checklist. |
| [Writing Verification Plans]({{< relref "skills/writing-verification-plans.md" >}}) | Create verification plans for real-world acceptance testing with concrete scenarios and success criteria. |

## How to use it

Install the bundle when product-management and project-management work belongs in one place rather than as separate skills. Each skill in the bundle points back to its canonical definition under `skills/`, so bundle and standalone installs stay in sync.

## Other bundles

- [Britt's Agent Skills]({{< relref "bundles/britts-agent-skills.md" >}}) — every skill in the library in one install, including everything in this bundle.
- [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) — the engineering side: project setup, change-footprint estimates, diagrams, and agent-driven work on issues and epics. Shares Dependency Mapping, Estimating Work Items, Issue Decomposition, Writing User Stories, and Writing Verification Plans with this bundle.
- [Chat]({{< relref "bundles/chat.md" >}}) — the subset that works without a repository. Shares Context-Aware Questions, Estimating Work Items, Issue Decomposition, Requirement Elicitation, Stakeholder Updates, Writing Product Specs, and Writing User Stories with this bundle.

See all [Bundles]({{< relref "bundles/_index.md" >}}) side by side.

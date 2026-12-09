---
title: "Britt's Agent Skills (Bundle)"
description: "Every skill in the library in one install: project setup, product specs, user stories, verification plans, planning, communication, and more"
weight: 10
---

Every skill in the library, bundled together for AI-assisted development: project setup, product specs, user stories, verification plans, project management, diagrams, communication, and daily planning. Pick this bundle when you want the whole playbook available and are happy to let the agent choose the right skill for the job.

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
/plugin install britts-agent-skills@britts-agent-skills

# Codex CLI
codex plugin marketplace add britt/agent-skills
codex plugin install britts-agent-skills@britts-agent-skills
```

In Cursor, add `britt/agent-skills` as a team marketplace and install `britts-agent-skills` from **Customize**. See the [home page]({{< relref "_index.md" >}}) for every installation method.

## Included Skills

All 32 skills are included. The **Also in** column shows which smaller bundles carry the same skill, if you only need part of the library.

### Development Workflow

| Skill | Description | Also in |
|-------|-------------|---------|
| [Dependency Mapping]({{< relref "skills/dependency-mapping.md" >}}) | Generate Mermaid dependency graphs showing issue relationships, blocking chains, and critical paths. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}), [LLPM]({{< relref "bundles/llpm.md" >}}) |
| [Estimating Change Footprint]({{< relref "skills/estimating-change-footprint.md" >}}) | Estimate the lines an issue will change and the files an agent must read, to predict its token spend. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) |
| [Estimating Work Items]({{< relref "skills/estimating-work-items.md" >}}) | Size issues and epics with story points on a powers-of-two scale, recorded as a label, an Estimate section, and a project field. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}), [LLPM]({{< relref "bundles/llpm.md" >}}), [Chat]({{< relref "bundles/chat.md" >}}) |
| [Issue Decomposition]({{< relref "skills/issue-decomposition.md" >}}) | Decompose project descriptions into well-structured GitHub issues with user stories, acceptance criteria, and estimates. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}), [LLPM]({{< relref "bundles/llpm.md" >}}), [Chat]({{< relref "bundles/chat.md" >}}) |
| [Project Analysis]({{< relref "skills/project-analysis.md" >}}) | Analyze project codebase structure, architecture, key files, and dependencies. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) |
| [Project Planning]({{< relref "skills/project-planning.md" >}}) | Orchestrate comprehensive project planning with issues, architecture diagrams, dependency maps, and timelines. | [LLPM]({{< relref "bundles/llpm.md" >}}) |
| [Repairing Project Setup]({{< relref "skills/repairing-project-setup.md" >}}) | Audit a repo's agent setup against what Setting Up a Project would generate and repair only the gaps. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) |
| [Setting Up a Project]({{< relref "skills/setting-up-a-project.md" >}}) | Author CLAUDE.md with project purpose, tech stack, and development practices. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) |
| [SGAI Goal Authoring]({{< relref "skills/sgai-goal.md" >}}) | Compose GOAL.md files for SGAI workspaces through interactive conversation. | — |
| [Supervising Conductor Workspaces]({{< relref "skills/supervising-conductor-workspaces.md" >}}) | Dispatch a Conductor workspace per issue and supervise their PRs until every one has merged. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) |
| [Supervising Paradev Workspaces]({{< relref "skills/supervising-paradev-workspaces.md" >}}) | Dispatch a Paradev workspace per issue and supervise their PRs until every one has merged. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) |
| [Timeline Planning]({{< relref "skills/timeline-planning.md" >}}) | Generate Mermaid Gantt charts for project timelines with phases, dependencies, and milestones. | [LLPM]({{< relref "bundles/llpm.md" >}}) |
| [Working on an Epic]({{< relref "skills/working-on-an-epic.md" >}}) | Coordinate an epic through parallel agent workspaces, one per child issue. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) |
| [Working on an Issue]({{< relref "skills/working-on-an-issue.md" >}}) | Hands-off implementation of GitHub issues, reviewed at the PR. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) |

### Requirements & Planning

| Skill | Description | Also in |
|-------|-------------|---------|
| [Context-Aware Questions]({{< relref "skills/context-aware-questions.md" >}}) | Identify information gaps in project context and generate actionable questions to surface missing requirements. | [LLPM]({{< relref "bundles/llpm.md" >}}), [Chat]({{< relref "bundles/chat.md" >}}) |
| [Idea to Design]({{< relref "skills/idea-to-design.md" >}}) | Transform raw idea notes into comprehensive design documents with research and decisions. | [LLPM]({{< relref "bundles/llpm.md" >}}) |
| [Requirement Elicitation]({{< relref "skills/requirement-elicitation.md" >}}) | Adaptive conversational wizard for eliciting project requirements across functional, nonfunctional, and edge-case dimensions. | [LLPM]({{< relref "bundles/llpm.md" >}}), [Chat]({{< relref "bundles/chat.md" >}}) |
| [Writing Product Specs]({{< relref "skills/writing-product-specs.md" >}}) | Write comprehensive product specification documents. | [LLPM]({{< relref "bundles/llpm.md" >}}), [Chat]({{< relref "bundles/chat.md" >}}) |
| [Writing User Stories]({{< relref "skills/writing-user-stories.md" >}}) | Write properly formatted user stories for task definition. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}), [LLPM]({{< relref "bundles/llpm.md" >}}), [Chat]({{< relref "bundles/chat.md" >}}) |
| [Writing Verification Plans]({{< relref "skills/writing-verification-plans.md" >}}) | Create real-world acceptance testing procedures. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}), [LLPM]({{< relref "bundles/llpm.md" >}}) |

### Project Management

| Skill | Description | Also in |
|-------|-------------|---------|
| [At-Risk Detection]({{< relref "skills/at-risk-detection.md" >}}) | Proactively identify at-risk issues and PRs: stale items, blocked work, deadline risks, scope creep, and unassigned high-priority items. | [LLPM]({{< relref "bundles/llpm.md" >}}) |
| [Prepare Meeting Agenda]({{< relref "skills/prepare-meeting-agenda.md" >}}) | Generate meeting agendas from recent issues, PRs, and notes for sprint planning, retros, and standups. | [LLPM]({{< relref "bundles/llpm.md" >}}) |
| [Stakeholder Tracking]({{< relref "skills/stakeholder-tracking.md" >}}) | Define stakeholder personas and track their goals to ensure all perspectives are addressed. | [LLPM]({{< relref "bundles/llpm.md" >}}) |
| [Stakeholder Updates]({{< relref "skills/stakeholder-updates.md" >}}) | Craft clear, concise stakeholder communications with appropriate context and framing. | [LLPM]({{< relref "bundles/llpm.md" >}}), [Chat]({{< relref "bundles/chat.md" >}}) |
| [Triage New Issues]({{< relref "skills/triage-new-issues.md" >}}) | Review new GitHub issues, assess priority and urgency, suggest labels, and recommend assignees. | [LLPM]({{< relref "bundles/llpm.md" >}}) |

### Documentation & Communication

| Skill | Description | Also in |
|-------|-------------|---------|
| [Architecture Diagramming]({{< relref "skills/architecture-diagramming.md" >}}) | Generate Mermaid architecture diagrams showing system components, layers, and data flows. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}), [Chat]({{< relref "bundles/chat.md" >}}) |
| [Build FAQ from Issues]({{< relref "skills/build-faq-from-issues.md" >}}) | Extract common questions from closed GitHub issues and generate an FAQ document with answers. | — |
| [Markdown Formatting]({{< relref "skills/markdown-formatting.md" >}}) | Format AI outputs into consistent, readable Markdown for PRs, issues, docs, and notes. | [Chat]({{< relref "bundles/chat.md" >}}) |
| [Mermaid Diagrams]({{< relref "skills/mermaid-diagrams.md" >}}) | Guide for creating syntactically correct Mermaid diagrams that render properly on GitHub. | [Project Foundations]({{< relref "bundles/project-foundations.md" >}}), [Chat]({{< relref "bundles/chat.md" >}}) |
| [Research Topic and Summarize]({{< relref "skills/research-topic-summarize.md" >}}) | Research topics via web search, synthesize detailed summaries with sources and screenshots. | [Chat]({{< relref "bundles/chat.md" >}}) |
| [Summarize Conversation Thread]({{< relref "skills/summarize-conversation-thread.md" >}}) | Summarize GitHub issue and PR threads into key decisions, action items, and next steps. | [Chat]({{< relref "bundles/chat.md" >}}) |

### Personal & Utilities

| Skill | Description | Also in |
|-------|-------------|---------|
| [Daily Planning Ritual]({{< relref "skills/daily-planning-ritual.md" >}}) | Interactive daily planning across work and personal life dimensions. | [Chat]({{< relref "bundles/chat.md" >}}) |

## How to use it

Install this bundle when you want one install that covers the full development lifecycle, from the first requirements conversation to a merged pull request. It is the only bundle that includes [Build FAQ from Issues]({{< relref "skills/build-faq-from-issues.md" >}}) and [SGAI Goal Authoring]({{< relref "skills/sgai-goal.md" >}}). Each skill in the bundle points back to its canonical definition under `skills/`, so bundle and standalone installs stay in sync.

## Other bundles

If you only need part of the library, a smaller bundle keeps the agent's skill list short:

- [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) — taking a project from concept to merged work with coding agents.
- [LLPM]({{< relref "bundles/llpm.md" >}}) — product-management and project-management skills.
- [Chat]({{< relref "bundles/chat.md" >}}) — skills for chat agents that have no repository, `git`, or `gh` CLI.

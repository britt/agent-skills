---
title: "Chat (Bundle)"
description: "A curated bundle for chat agents rather than coding agents: writing, research, diagrams, requirements, and daily planning"
weight: 40
aliases:
  - /skills/chat/
---

Most skills in this library assume a repository, a `git` history, and an authenticated `gh` CLI. A chat agent has none of those. This bundle is the subset that works with nothing but the conversation, a web search, connectors, and at most a scratch filesystem.

## Where it runs

| Surface | Supported |
|-------|:---------:|
| Claude.ai | ✓ |
| Claude Desktop | ✓ |
| Other chat agents with connectors | ✓ |
| Coding agents | ✓ |

## Install

```bash
# Claude Code
/plugin marketplace add britt/agent-skills
/plugin install chat@britts-agent-skills

# Codex CLI
codex plugin marketplace add britt/agent-skills
codex plugin install chat@britts-agent-skills
```

For Claude.ai and other chat surfaces, download the `chat-<version>.zip` archive from the [Releases page](https://github.com/britt/agent-skills/releases/). It carries a ready-to-upload zip for each skill, so you can add them one at a time. In Cursor, add `britt/agent-skills` as a team marketplace and install `chat` from **Customize**. See the [home page]({{< relref "_index.md" >}}) for every installation method.

## Included Skills

| Skill | Description |
|-------|-------------|
| [Architecture Diagramming]({{< relref "skills/architecture-diagramming.md" >}}) | Generate Mermaid architecture diagrams showing system components, layers, and data flows. |
| [Context-Aware Questions]({{< relref "skills/context-aware-questions.md" >}}) | Identify information gaps in project context and generate actionable questions to surface missing requirements. |
| [Daily Planning Ritual]({{< relref "skills/daily-planning-ritual.md" >}}) | Interactive daily planning across work and personal life dimensions. |
| [Estimating Work Items]({{< relref "skills/estimating-work-items.md" >}}) | Size issues and epics with story points on a powers-of-two scale, recorded as a label, an Estimate section, and a project field. |
| [Issue Decomposition]({{< relref "skills/issue-decomposition.md" >}}) | Decompose project descriptions into well-structured GitHub issues with user stories, acceptance criteria, and estimates. |
| [Markdown Formatting]({{< relref "skills/markdown-formatting.md" >}}) | Format AI outputs into consistent, readable Markdown for PRs, issues, docs, and notes. |
| [Mermaid Diagrams]({{< relref "skills/mermaid-diagrams.md" >}}) | Guide for creating syntactically correct Mermaid diagrams that render properly on GitHub. |
| [Requirement Elicitation]({{< relref "skills/requirement-elicitation.md" >}}) | Adaptive conversational wizard for eliciting project requirements across functional, nonfunctional, and edge-case dimensions. |
| [Research Topic and Summarize]({{< relref "skills/research-topic-summarize.md" >}}) | Research topics via web search, synthesize detailed summaries with sources and screenshots. |
| [Stakeholder Updates]({{< relref "skills/stakeholder-updates.md" >}}) | Craft clear, concise stakeholder communications with appropriate context and framing. |
| [Summarize Conversation Thread]({{< relref "skills/summarize-conversation-thread.md" >}}) | Summarize GitHub issue and PR threads into key decisions, action items, and next steps. |
| [Writing Product Specs]({{< relref "skills/writing-product-specs.md" >}}) | Write comprehensive product specification documents. |
| [Writing User Stories]({{< relref "skills/writing-user-stories.md" >}}) | Write properly formatted user stories with Given-When-Then acceptance criteria and an INVEST quality checklist. |

## How to use it

Install the bundle when the agent you are talking to writes, researches, and plans rather than edits code. Two skills reach beyond the conversation: `research-topic-summarize` needs a web search tool, and `daily-planning-ritual` reads calendar, mail, and document connectors. Everything else runs on what you paste into the chat.

Each skill in the bundle points back to its canonical definition under `skills/`, so bundle and standalone installs stay in sync.

## Other bundles

- [Britt's Agent Skills]({{< relref "bundles/britts-agent-skills.md" >}}) — every skill in the library in one install, including everything in this bundle.
- [LLPM]({{< relref "bundles/llpm.md" >}}) — the full product- and project-management set for coding agents, including the GitHub-backed skills this bundle leaves out. Shares Context-Aware Questions, Estimating Work Items, Issue Decomposition, Requirement Elicitation, Stakeholder Updates, Writing Product Specs, and Writing User Stories with this bundle.
- [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) — for coding agents working in a repository. Shares Architecture Diagramming, Estimating Work Items, Issue Decomposition, Mermaid Diagrams, and Writing User Stories with this bundle.

See all [Bundles]({{< relref "bundles/_index.md" >}}) side by side.

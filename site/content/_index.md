---
title: "Britt's Agent Skills"
description: "Learn how to install and use Britt's Agent Skills across supported coding agents"
---

Coding agents are smart, but left alone they improvise: skipping verification, inventing their own project structure, redoing work you already explained last week. Britt's Agent Skills fixes that by giving agents a library of proven workflows to follow instead of guessing — how to set up a project, break down issues into stories, plan a timeline, run a verification pass — so the process stays consistent whoever's driving and whichever agent is doing the work. Install just the bundle your team needs, across Claude Code, Codex CLI, Cursor, or OpenCode, and stop re-teaching the same playbook every session.

---

## Bundles

### [Britt's Agent Skills]({{< relref "bundles/britts-agent-skills.md" >}}) (`britts-agent-skills`)

Every skill bundled together for AI-assisted development: project setup, product specs, user stories, verification plans, daily planning, and more.

### [Project Foundations]({{< relref "bundles/project-foundations.md" >}}) (`project-foundations`)

A curated bundle for taking a project from concept to merged work: project setup and analysis, issue decomposition, story-point and change-footprint estimates, user stories, verification plans, architecture/dependency/Mermaid diagrams, and agent-driven work on issues and epics.

### [LLPM]({{< relref "bundles/llpm.md" >}}) (`llpm`)

LLPM's product-management and project-management skills: requirements, specs, user stories, stakeholders, meetings, triage, risk, timelines, and dependency/critical-path planning.

### [Chat]({{< relref "bundles/chat.md" >}}) (`chat`)

For chat agents rather than coding agents: writing and communication, research, diagrams, requirements, specs, and daily planning. Nothing in it needs a repository, `git`, or the `gh` CLI.

Compare them side by side on the [Bundles]({{< relref "bundles/_index.md" >}}) page, or browse the [Skills]({{< relref "skill-list.md" >}}) index for the full catalog of individual skills.

---

## Installation Methods

### Claude Code

Claude Code installs skills through the plugin marketplace.

```bash
/plugin marketplace add britt/agent-skills
/plugin install britts-agent-skills@britts-agent-skills
/plugin install project-foundations@britts-agent-skills
/plugin install llpm@britts-agent-skills
/plugin install chat@britts-agent-skills
```

### Codex CLI

Codex CLI installs the repository through its plugin marketplace.

```bash
codex plugin marketplace add britt/agent-skills
codex plugin install britts-agent-skills@britts-agent-skills
codex plugin install project-foundations@britts-agent-skills
codex plugin install llpm@britts-agent-skills
codex plugin install chat@britts-agent-skills
```

### Cursor

Cursor adds the repository through its dashboard based marketplace flow and installs the same bundles from there.

1. Open **Dashboard → Plugins → Team Marketplaces → Add Marketplace → Import from Repo**
2. Point it at `britt/agent-skills`
3. Install `britts-agent-skills`, `project-foundations`, `llpm`, or `chat` from **Customize**

### Shared `.agents/skills/` Path

Codex CLI, OpenCode, and Cursor can also read a shared `.agents/skills/` directory. Use this fallback when a marketplace flow is not available.

```bash
git clone https://github.com/britt/agent-skills.git ~/.agent-skills-src
mkdir -p ~/.agents/skills
for dir in ~/.agent-skills-src/skills/*/; do
  ln -s "$dir" ~/.agents/skills/"$(basename "$dir")"
done
```

### Claude.ai

Claude.ai uses project knowledge uploads.

1. Download the skill zip from the [Releases page](https://github.com/britt/agent-skills/releases/)
2. Open the target project in Claude.ai
3. Upload the zip file under **Project knowledge**

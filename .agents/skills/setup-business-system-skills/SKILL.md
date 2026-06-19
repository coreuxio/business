---
name: setup-business-system-skills
description: Configure this repo for the business-system skills: local issues, session conventions, triage state vocabulary, and business-context docs.
disable-model-invocation: true
---

# Setup Business-System Skills

Scaffold or review the per-repo configuration that the business-system skills assume:

- **Local work tracker** - where goals, issues, tasks, and questions live.
- **Triage state vocabulary** - the strings used for incoming work and blockers.
- **Business context docs** - where canonical business facts, glossary terms, and decision notes live.
- **Session convention** - how agent sessions preserve continuity without becoming source of truth.

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; do not assume:

- `AGENTS.md`
- `system/config.yml`
- `business/`
- `issues/`
- `tasks/`
- `questions/`
- `sessions/`
- `docs/agents/` if present
- `.git/config` only to detect optional external sync targets

### 2. Present findings and ask

Summarize what is present and missing. Then walk the user through these decisions one at a time.

#### Section A - Work tracker

Explainer: The work tracker is where goals and executable work live. This template defaults to local Markdown files because repository files are canonical.

Options:

- **Local repository files** - issues in `issues/`, tasks in `tasks/` and `departments/*/tasks/`, questions in `questions/`. Recommended default.
- **External sync** - local files remain canonical, but a GitHub, GitLab, Linear, Jira, or other tracker is used as a view or collaboration surface.

If external sync is chosen, record the provider and sync expectations. Do not make the external tracker more authoritative than local files.

#### Section B - Triage vocabulary

Explainer: Triage moves raw work through a small state machine so humans and agents know what can be acted on.

Default roles:

- `needs-triage` - owner or maintainer needs to evaluate.
- `needs-info` - waiting on more information.
- `ready-for-agent` - fully specified and safe for an agent.
- `ready-for-human` - needs human judgment, approval, or access.
- `wontfix` - will not be actioned.

Ask whether the repo should use different strings. If not, keep the defaults.

#### Section C - Business context docs

Explainer: Skills need to know where business facts, terminology, and decisions live.

Default layout:

- business facts: `business/*.md`
- glossary: `business/glossary.md`
- broad decisions: `business/decisions.md`
- issue-specific decisions: `issues/<issue-slug>/decision-notes.md`
- session continuity: `sessions/YYYY-MM-DDTHHMMSSZ-topic.md`

Ask only if the repo needs a different layout.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add to `AGENTS.md`.
- `docs/agents/work-tracker.md`
- `docs/agents/triage-labels.md`
- `docs/agents/business-context.md`

Let them edit before writing.

### 4. Write

Update `AGENTS.md` in-place. If an `## Agent skills` block already exists, replace only that block.

Seed docs are available in this skill folder:

- [issue-tracker-local.md](./issue-tracker-local.md)
- [issue-tracker-github.md](./issue-tracker-github.md)
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md)
- [triage-labels.md](./triage-labels.md)
- [business-context.md](./business-context.md)

For other external tools, write the sync policy from the user's description.

### 5. Done

Tell the user setup is complete and which files now define the local conventions. Mention that re-running this skill is only necessary if the work tracker, sync policy, or business-context layout changes.

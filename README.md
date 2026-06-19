# Business System Template v1

This repository is a reusable, Git-backed operating system for a small business or project.

It stores business facts, department responsibilities, protocols, skills, tasks, questions, planning artifacts, session notes, and approved outputs as plain files. Git is the system of record. Local files are canonical.

Start with `AGENTS.md`. It explains how humans and AI agents should work in this system.

## First Run

1. Open this repository with your preferred AI agent, editor, or terminal workflow.
2. Ask the agent to read `AGENTS.md`.
3. Work the starter task in `tasks/todo/task-00000000-001-start-foundational-business-context.md`.
4. The starter task creates a session file, creates a foundational business-context issue, runs a grilling session, and updates `business/` with confirmed facts.
5. Commit the resulting business-system baseline.

Codex CLI is one practical way to run this manually, but the framework is runner-neutral. Any agent or app can use it if it follows the repository rules.

## Core Folders

- `business/`: stable business facts, offers, audience, brand, and constraints.
- `departments/`: department charters, roles, protocols, skills, and tasks.
- `protocols/`: operating rules.
- `skills/`: repeatable workflows for humans and agents.
- `tasks/`: company-level executable tasks.
- `issues/`: goal-level planning folders.
- `questions/`: unresolved and answered questions.
- `sessions/`: continuity notes for each working session.
- `projects/`: draft planning work.
- `outputs/`: approved deliverables and blueprints.
- `system/`: config, schemas, and reusable templates.

## Git Model

In this template repository, `main` is the stable reusable starter. In a live business instance created from this template, choose and record the active working branch in `system/config.yml`.

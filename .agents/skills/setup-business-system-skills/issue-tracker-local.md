# Work Tracker: Local Repository Files

Goals, issues, questions, sessions, and tasks live as Markdown files in this repository.

## Conventions

- Goal-level planning lives in `issues/<issue-slug>/`.
- Executable company-level tasks live in `tasks/<status>/`.
- Department-owned tasks live in `departments/<department>/tasks/<status>/`.
- Open questions live in `questions/open/`.
- Answered questions move to `questions/answered/`.
- Session continuity lives in `sessions/YYYY-MM-DDTHHMMSSZ-topic.md`.

## When a skill says "publish to the work tracker"

Create or update local files under `issues/`, `tasks/`, or `questions/` according to `AGENTS.md`.

## When a skill says "fetch the relevant ticket"

Read the referenced local issue folder, task file, or question file. Local files remain canonical even if an external tracker is configured.

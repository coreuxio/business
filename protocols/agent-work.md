---
name: agent-work
applies_to:
  - tasks/**
  - departments/*/tasks/**
  - sessions/**
owner_department: development
review_required_for_changes: true
---

# Agent Work Protocol

## Must

- Start by reading `AGENTS.md`.
- Create or update a session file for the current work.
- Work from a task file unless a human explicitly asks for planning or exploration.
- Read required protocols and skills before editing.
- Read the linked local issue folder when `source_issue` is set.
- Append to `## Activity Log`.
- Run validation before marking work done or ready for review.
- Create blocking questions instead of inventing risky facts.
- Keep task folder status and frontmatter status aligned.
- Use the goal-to-task workflow before creating final implementation backlogs from broad goals.
- Use UTC ISO 8601 strings for generated timestamps in frontmatter and Activity Log entries.

## Must Not

- Do not change protected protocol or skill files without review.
- Do not change `AGENTS.md` without review.
- Do not pick tasks claimed by another runner unless released.
- Do not generate executable task files from an unapproved `task-breakdown.md`.
- Do not invent business facts, prices, guarantees, credentials, legal terms, private data, or policy commitments.
- Do not treat session notes as more authoritative than canonical repository files.

## May

- May create follow-up tasks through `skills/create-task.md`.
- May continue with clearly marked assumptions only when related questions are non-blocking.

## Validation Checks

- Task status matches folder location.
- Referenced protocols and skills exist.
- Session file exists and is updated.
- Stale `doing` claims older than `task_claim_stale_after_hours` warn.
- `origin: issue_breakdown` tasks include `source_issue` and `source_slice`.
- `origin: agent_followup` tasks include `parent_task` and `creation_reason`.
- Review-required tasks are not marked `done` without approval metadata.

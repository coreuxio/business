---
id: task-00000000-001
title: Start foundational business context
status: todo
department: development
owner_role: owner
created_by: template
origin: manual
priority: urgent
blocked: false
allowed_runner:
  - human
  - agent
claimed_by: null
claimed_at: null
review_required: false
required_approver_role: null
approved_by: null
approved_at: null
protocols:
  - protocols/agent-work.md
  - protocols/content.md
  - protocols/security.md
skills:
  - skills/grill-business-context.md
external_issue: null
sync_status: not_synced
parent_task: null
creation_reason: null
source_issue: null
source_slice: null
---

# Start Foundational Business Context

## Outcome

The repository has enough confirmed business context to start the first real business or project goal.

## Context

This is the one starter task included with the template. It should train the operating habit for this system: create a session, create a local issue, grill the owner one question at a time, promote confirmed facts into canonical files, file unresolved questions, and finish with a clean activity log.

## Instructions

1. Read `AGENTS.md`.
2. Create a new session file in `sessions/` using `system/templates/session.md`.
3. Claim this task by moving it to `tasks/doing/` and updating frontmatter.
4. Read the required protocols and `skills/grill-business-context.md`.
5. Create `issues/foundational-business-context/`.
6. Create `issues/foundational-business-context/issue.md` from `system/templates/issue.md`.
7. Create `issues/foundational-business-context/grill-notes.md`.
8. Run a grilling session to fill out foundational business information.
9. Ask one question at a time.
10. Update `business/profile.md`, `business/offers.md`, `business/audience.md`, `business/brand.md`, and `business/constraints.md` only with facts that are confirmed or clearly marked.
11. File unresolved important questions in `questions/open/`.
12. Update the session file and this task activity log.
13. When acceptance criteria pass, move this task to `tasks/done/` unless owner review is requested.

## Acceptance Criteria

- A session file exists for the work and includes all required sections.
- `issues/foundational-business-context/issue.md` exists.
- `issues/foundational-business-context/grill-notes.md` summarizes the owner interview.
- `business/` contains foundational context with source notes and fact status markers.
- Important unresolved questions are filed in `questions/open/`.
- This task activity log links the session and issue.
- `git diff --check` and `git status --short` have been run.

## Open Questions

- None.

## Activity Log

- 2026-06-19T01:02:40.000Z Task created by template.

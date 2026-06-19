# Agent Operating Guide

This file is the starting point for any human or AI agent working in this business-system repository.

## System Of Record

- Git is the system of record.
- Local files are canonical.
- Session files are continuity notes, not source-of-truth records.
- Do not treat application databases, chat history, email, third-party tools, or issue trackers as more authoritative than repository files.
- In this template repository, `main` is the stable reusable starter.
- In a live business instance, record the active working branch in `system/config.yml`.

## Where To Look First

1. Read this file.
2. Check the current branch and local git status.
3. Read recent relevant files in `sessions/`.
4. Create a new session file for this working session unless one already exists for the current task.
5. Find a task file in:
   - `tasks/todo/` for company-level work.
   - `departments/*/tasks/todo/` for department-owned work.
6. Read the selected task frontmatter and body.
7. Read every protocol listed in the task.
8. Read every skill listed in the task.
9. If `source_issue` is set, read the matching `issues/<issue-slug>/` folder.
10. Read relevant business, department, project, and output files before editing.

## Repository Map

- `business/`: stable business facts, offers, audience, brand, and constraints.
- `departments/`: department charters, roles, protocols, skills, and tasks.
- `protocols/`: operating rules. These are protected and require review when changed.
- `skills/`: repeatable human and agent workflows. These are protected and require review when changed.
- `tasks/`: company-level executable tasks.
- `departments/*/tasks/`: department-owned executable tasks.
- `issues/`: goal-level planning folders that may sync one-to-one with external issue trackers.
- `questions/`: first-class unresolved and answered questions.
- `sessions/`: per-session continuity notes.
- `projects/`: draft planning work.
- `outputs/`: approved deliverables and blueprints.
- `system/`: config, schemas, and templates.

## Sessions

Create one session file per working session in `sessions/`.

Use this naming pattern:

```text
sessions/YYYY-MM-DDTHHMMSSZ-short-topic.md
```

Use UTC timestamps. Session files must include frontmatter with:

- `started_at`
- `agent`
- `task`
- `issue`
- `status`

Session files must include these sections:

- `Goal`
- `Context Read`
- `Decisions`
- `Assumptions`
- `Open Questions`
- `Files Changed`
- `Validation`
- `Next Steps`

Update the session file as work progresses and before ending work.

Sessions preserve continuity between manual agent runs. They are not canonical authority. Promote durable facts, decisions, blockers, and task state into `business/`, `issues/`, `questions/`, and task activity logs.

## Picking Work

Tasks are Markdown files with YAML frontmatter. Prefer tasks in this order:

1. `priority: urgent`
2. `priority: high`
3. `priority: normal`
4. `priority: low`

Within the same priority, pick the oldest id first.

Only pick a task when:

- `status: todo`
- `blocked: false`
- `allowed_runner` includes your runner type
- the task is not claimed by someone else
- all required protocols and skills exist

Do not pick a task from `doing/` unless it is explicitly released or a human directs you to take over.

## Task State

Task state is represented twice:

- folder location: `todo/`, `doing/`, `review/`, or `done/`
- frontmatter: `status`

They must match.

Generated timestamps must use UTC ISO 8601 strings, such as `2026-06-18T18:30:00.000Z`.

To claim a task:

1. Move the task file from `todo/` to `doing/`.
2. Set `status: doing`.
3. Set `claimed_by`.
4. Set `claimed_at`.
5. Append an entry to `## Activity Log`.
6. Update the session file.

To finish a task:

- If human review is required, move it to `review/` and set `status: review`.
- If no review is required and acceptance criteria pass, move it to `done/` and set `status: done`.
- Do not move review-required work to `done/` without approval metadata.

## Task Origins

Tasks include an `origin` field:

- `manual`: created directly by a human or agent outside an approved issue breakdown.
- `issue_breakdown`: generated from an approved local issue task breakdown.
- `agent_followup`: created by an agent while doing another task.

Rules:

- `origin: issue_breakdown` requires `source_issue` and `source_slice`.
- `origin: agent_followup` requires `parent_task` and `creation_reason`.
- Manual and discovery tasks may leave `source_issue`, `source_slice`, and `parent_task` as `null`.

## Local Issues

Local issue folders live under `issues/` and keep goal-level planning stable in one place.

Issue folder shape:

```text
issues/<issue-slug>/
  issue.md
  grill-notes.md
  prd.md
  business-logic-architecture-review.md
  business-logic-architecture-review.html
  task-breakdown.md
```

Create only the artifacts that the issue needs. Do not create empty planning artifacts just to match the full shape.

Issue status lives only in `issue.md` frontmatter. Do not move issue folders through status directories.

Issue status workflow:

```text
planning -> grilled -> architecture_reviewed -> prd_ready -> breakdown_ready -> tasks_created -> done
```

If `architecture_review_required: false`, the `architecture_reviewed` step may be skipped.

## Goal-To-Task Workflow

Implementation backlogs should not be created directly from vague goals.

Use this workflow:

```text
goal
-> goal-focused grilling session
-> business-logic architecture review, if required
-> PRD
-> vertical-slice task breakdown
-> approval
-> local task files
-> optional external issue sync
```

PRDs are Markdown-only and use `system/templates/prd.md`.

Task breakdowns use `system/templates/task-breakdown.md` and must be approved before slices become executable task files.

Business-logic architecture reviews use both:

- `business-logic-architecture-review.md` as canonical source.
- `business-logic-architecture-review.html` as committed visual companion when a visual review is useful.

## Business-Logic Architecture Review

Require a business-logic architecture review before PRD synthesis when a goal changes:

- workflows
- departments
- protocols
- modules
- permissions
- data models

Use the vocabulary:

- module
- interface
- depth
- seam
- adapter
- leverage
- locality

The review should identify business modules, check whether their interface is shallow, locate scattered behavior, and recommend deeper seams where useful.

## Questions And Blockers

Questions are first-class files.

- Open questions live in `questions/open/`.
- Answered questions live in `questions/answered/`.
- Blocking questions use `blocking: true`.
- Answering the last open blocking question linked to a task may clear that task's `blocked` field; if other open blocking questions remain, keep the task blocked.

Agents may continue with clearly marked assumptions for non-blocking questions. Agents must stop or route to a human for blocking questions.

Do not invent business facts, prices, guarantees, credentials, legal terms, private data, policy commitments, or claims of approval.

## Protocols, Skills, And Review

Protected paths:

- `AGENTS.md`
- `protocols/**`
- `skills/**`
- `departments/*/protocols.md`

Changes to protected paths require review before becoming active.

In early single-owner use, explicit owner approval in the working session is sufficient review. Record the approval in the session file and relevant task activity log.

Read protocols as enforceable operating rules. Pay attention to `Must`, `Must Not`, `May`, and `Validation Checks`.

## Website Blueprint Rules

Website outputs are Markdown blueprints, not deployed code.

- Draft planning lives in `projects/website/`.
- Approved website blueprint files live in `outputs/website/`.
- Approved policy documents live in `outputs/policies/`.
- Policy drafts live in `projects/website/policies/` and require explicit human approval before publication.

Functional pages and modules must define workflows, roles, data needs, permissions, integrations, edge cases, affected departments, and open questions.

## Validation

When automation exists, run the configured validator before marking work done or ready for review.

Until automation exists, manually check:

- task folder status matches frontmatter status
- referenced protocols and skills exist
- required approval metadata exists before review-required work reaches `done`
- stale `doing` claims older than `task_claim_stale_after_hours` are treated as warnings
- generated tasks have source issue and slice metadata
- agent follow-up tasks have parent task and creation reason
- issue status follows the local issue workflow
- session file is updated
- no secrets or private sensitive data are committed

At minimum, run:

```text
git diff --check
git status --short
```

## Git And Commits

Use predictable commit messages:

```text
task(task-20260618-014): draft homepage blueprint
system: update system overview
protocol: update website rules
```

Commit when a change materially affects structure, protocols, schemas, templates, tasks, issues, or outputs. Batch pure overview-only updates when possible.

## Before Ending Work

1. Update the session file.
2. Update the task activity log.
3. Move the task to the correct status folder if appropriate.
4. Update linked issue artifacts if the work changes planning state.
5. Run validation or manual checks.
6. Report commits and any remaining blockers.

---
name: grill-business-context
department: development
allowed_roles:
  - owner
  - department_owner
  - agent
inputs:
  - business/profile.md
  - business/offers.md
  - business/audience.md
  - business/brand.md
  - business/constraints.md
  - system/templates/issue.md
  - system/templates/session.md
required_protocols:
  - protocols/agent-work.md
  - protocols/content.md
  - protocols/security.md
outputs:
  - business/**
  - issues/foundational-business-context/**
  - questions/open/**
  - sessions/**
---

# Grill Business Context

## When To Use

Use when interviewing the owner to establish foundational business context before starting real project work.

## Steps

1. Read `AGENTS.md`, the current session file, and required protocols.
2. Create `issues/foundational-business-context/` from `system/templates/issue.md` if it does not exist.
3. Create or update `issues/foundational-business-context/grill-notes.md`.
4. Ask one question at a time.
5. For each answer, classify durable facts as confirmed, assumption, or needs_review.
6. Update the relevant file in `business/` when a fact is stable enough to become canonical.
7. Create files in `questions/open/` for unresolved blocking or important non-blocking questions.
8. Keep session decisions, assumptions, open questions, and next steps current.
9. Stop when `business/` has enough confirmed context for the first real project or when a blocking question prevents progress.

## Completion Check

The foundational issue exists, grill notes summarize the interview, `business/` contains confirmed starter context with source notes, unresolved questions are filed, and the starter task activity log points to the session and issue.

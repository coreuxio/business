---
id: task-00000000-002
title: Create design system
status: todo
department: design
owner_role: designer
created_by: template
origin: manual
priority: high
blocked: false
allowed_runner:
  - human
  - agent
claimed_by: null
claimed_at: null
review_required: true
required_approver_role: department_owner
approved_by: null
approved_at: null
protocols:
  - protocols/agent-work.md
  - protocols/content.md
  - departments/design/protocols.md
skills:
  - skills/create-design-system.md
external_issue: null
sync_status: not_synced
parent_task: null
creation_reason: null
source_issue: null
source_slice: null
---

# Create Design System

## Outcome

The repository has a reusable cross-channel design system that can guide website work, social media, infographics, AI-generated image prompts, slide/deck visuals, internal documents, and future branded outputs.

## Context

This is the second starter task in the template flow. It should run after `task-00000000-001-start-foundational-business-context.md` has created enough confirmed business details to support visual decisions.

The design system should use shadcn semantic tokens as its technical base so light and dark mode designs can switch token values and still look appropriate.

## Instructions

1. Read `AGENTS.md`.
2. Create a new session file in `sessions/` using `system/templates/session.md`.
3. Claim this task by moving it to `departments/design/tasks/doing/` and updating frontmatter.
4. Read the required protocols and `skills/create-design-system.md`.
5. Confirm foundational business context exists in `business/profile.md`, `business/offers.md`, `business/audience.md`, `business/brand.md`, and `business/constraints.md`.
6. If required business details are missing, create open questions instead of guessing.
7. Create or update `assets/brand/README.md`.
8. Organize logo, color, and reference assets under `assets/brand/`.
9. Draft or update `outputs/design-system.md` as a cross-channel design-system blueprint.
10. Use shadcn semantic tokens for light and dark mode.
11. Include OKLCH token values and HEX fallbacks when colors are known.
12. Document logo slots and approval status.
13. Include typography, layout, composition, component patterns, accessibility, channel guidance, AI prompt guidance, and blueprint recipes.
14. Update `business/brand.md` only with confirmed durable brand facts.
15. Create follow-up tasks for missing logos, logo exploration, or unresolved visual decisions when needed.
16. File unresolved important decisions in `questions/open/`.
17. Update the session file and this task activity log.
18. When acceptance criteria pass, move this task to `departments/design/tasks/review/` and set `status: review`.

## Acceptance Criteria

- A session file exists for the work and includes all required sections.
- `assets/brand/README.md` exists and explains where logo, color, and reference assets belong.
- `outputs/design-system.md` exists and is cross-channel, not website-only.
- The design system uses shadcn semantic tokens as its technical token schema.
- The token table is complete, with light and dark values present or marked `needs_decision`.
- Known colors include OKLCH values and HEX fallbacks.
- Logo slots are documented with approval status.
- Typography, layout, composition, component patterns, accessibility, channel guidance, AI prompt guidance, and blueprint recipes are included.
- Confirmed durable brand facts are reflected in `business/brand.md`.
- Important unresolved decisions are filed in `questions/open/`.
- This task is moved to `departments/design/tasks/review/`, not `done`, until approved by the design department owner.
- `git diff --check` and `git status --short` have been run.

## Open Questions

- None.

## Activity Log

- 2026-06-29T20:42:36.000Z Task created by template planning session.

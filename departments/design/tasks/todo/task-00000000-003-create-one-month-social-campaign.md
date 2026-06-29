---
id: task-00000000-003
title: Create one-month social campaign
status: todo
department: design
owner_role: designer
created_by: template
origin: manual
priority: normal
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
  - skills/create-social-campaign.md
external_issue: null
sync_status: not_synced
parent_task: null
creation_reason: null
source_issue: null
source_slice: null
---

# Create One-Month Social Campaign

## Outcome

The repository has a first one-month social media campaign blueprint with selected channels, conversion goals, a four-week posting plan, captions, detailed AI image or video prompts, asset needs, approval checks, and metrics to watch.

## Context

This is the third starter task in the template flow. It should run after foundational business context exists and `outputs/design-system.md` has enough approved visual guidance for campaign prompt creation.

The campaign should include stories, carousel posts, image posts, and video posts. One campaign item may publish to multiple social channels, with shared prompts and channel-specific overrides where needed.

## Instructions

1. Read `AGENTS.md`.
2. Create a new session file in `sessions/` using `system/templates/session.md`.
3. Claim this task by moving it to `departments/design/tasks/doing/` and updating frontmatter.
4. Read the required protocols and `skills/create-social-campaign.md`.
5. Confirm required context exists in `business/profile.md`, `business/audience.md`, `business/offers.md`, `business/brand.md`, `business/social.md`, and `outputs/design-system.md`.
6. Read `business/constraints.md` before drafting public-facing captions or calls to action.
7. If required business details, social channel facts, conversion goals, or design-system decisions are missing, create open questions instead of guessing.
8. Ask the owner which social channels the business wants to use.
9. Update `business/social.md` with confirmed durable social facts, including selected channels, handles or URLs, owner-approved conversion goals, reusable CTAs, and content boundaries.
10. Create or update `outputs/social-campaigns/first-month-campaign.md` using `system/templates/social-campaign.md`.
11. Plan a four-week campaign with 20 campaign items.
12. Use the default format mix unless the owner adjusts it: 4 carousel posts, 6 image posts, 6 short video posts/reels/shorts, and 4 story sets.
13. For each campaign item, choose one primary conversion goal and 1-3 matching metrics.
14. For each campaign item, complete the required fields from `skills/create-social-campaign.md`.
15. For each visual item, write an extensive, detailed, model-portable AI prompt that follows `outputs/design-system.md`.
16. Keep captions separate from generated image or video prompts.
17. Use a separate `text_overlay` field when visible text should appear inside generated media.
18. Document shared base prompts and channel-specific overrides for cross-posted items.
19. Create an asset checklist for required source materials.
20. File unresolved important decisions in `questions/open/`.
21. Update the session file and this task activity log.
22. When acceptance criteria pass, move this task to `departments/design/tasks/review/` and set `status: review`.

## Acceptance Criteria

- A session file exists for the work and includes all required sections.
- `business/social.md` exists and stores confirmed durable social facts gathered during onboarding.
- `outputs/design-system.md` exists and has enough campaign-ready visual guidance.
- `system/templates/social-campaign.md` exists as the reusable campaign blueprint template.
- `outputs/social-campaigns/README.md` exists.
- `outputs/social-campaigns/first-month-campaign.md` exists and follows the campaign template structure.
- The campaign blueprint includes campaign summary, source context, selected channels, conversion goals, campaign themes, posting calendar, post library, AI prompt library, asset checklist, approval checklist, metrics to watch, open questions, and source notes.
- The campaign includes 20 campaign items across four weeks.
- Stories, carousel posts, image posts, and video posts are represented.
- Every campaign item has the required post fields.
- Every campaign item has one primary conversion goal driven by owner input.
- Every campaign item has 1-3 metrics to watch.
- Every visual item has an extensive, detailed, model-portable AI prompt.
- Cross-post overrides are documented where needed.
- Captions are separate from generated image or video prompts.
- Unresolved important decisions are filed in `questions/open/`.
- No finished image or video media files are generated or committed.
- This task is moved to `departments/design/tasks/review/`, not `done`, until approved by the design department owner.
- `git diff --check` and `git status --short` have been run.

## Open Questions

- None.

## Activity Log

- 2026-06-29T21:16:54.000Z Task created by template planning session.

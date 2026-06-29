---
name: create-social-campaign
department: design
allowed_roles:
  - owner
  - department_owner
  - designer
  - agent
inputs:
  - business/profile.md
  - business/audience.md
  - business/offers.md
  - business/brand.md
  - business/constraints.md
  - business/social.md
  - outputs/design-system.md
required_protocols:
  - protocols/agent-work.md
  - protocols/content.md
  - departments/design/protocols.md
outputs:
  - business/social.md
  - outputs/social-campaigns/first-month-campaign.md
  - questions/open/**
  - sessions/**
---

# Create Social Campaign

## When To Use

Use after foundational business context and the design system exist, when the business needs its first one-month social media campaign blueprint.

This skill creates a plan and copy-ready AI prompts. It does not generate or commit finished image or video assets.

## Required Context

Before planning the campaign, confirm these files exist and contain enough usable context:

- `business/profile.md`
- `business/audience.md`
- `business/offers.md`
- `business/brand.md`
- `business/social.md`
- `outputs/design-system.md`

Also read `business/constraints.md` before drafting public-facing copy or calls to action.

If required context is missing or too vague, create open questions instead of guessing.

## Supported Channels

Version 1 supports:

- Instagram.
- Facebook.
- LinkedIn.
- TikTok.
- YouTube Shorts.
- X.

Ask the owner which channels the business wants to use. Store confirmed durable channel facts in `business/social.md`.

## Campaign Scope

Create a four-week campaign with 20 planned campaign items:

- 5 campaign items per week.
- 4 carousel posts.
- 6 image posts.
- 6 short video posts, reels, or shorts.
- 4 story sets.

The format mix is the default. The owner may adjust it during planning.

One campaign item may publish to multiple channels. Use one shared base prompt for cross-posted items, then add channel-specific overrides where format, crop, behavior, caption, or creative treatment differs.

## Steps

1. Read `AGENTS.md`, the current session file, required protocols, and this skill.
2. Confirm the required context files exist.
3. Review `outputs/design-system.md` for campaign-ready visual guidance. If important visual decisions are missing or marked `needs_decision`, create open questions instead of inventing brand rules.
4. Review `business/social.md` for active channels, handles, reusable CTAs, approved conversion goals, posting constraints, and content boundaries.
5. Ask the owner one question at a time for missing channel, conversion goal, CTA, schedule, audience, offer, or campaign theme decisions.
6. Update `business/social.md` only with confirmed durable facts, such as selected channels, handles, owner-approved conversion goals, reusable CTAs, and content boundaries.
7. Create or update `outputs/social-campaigns/first-month-campaign.md` using `system/templates/social-campaign.md`.
8. Define the selected channels for this campaign.
9. Define the owner-approved conversion goals for this campaign. Conversion goals may use common options such as book a call, send a DM, visit website, join email list, request quote, buy now, register for event, download resource, follow account, or share/save post.
10. Plan four weekly campaign themes.
11. Create 20 campaign items and assign each item a week and day slot.
12. For each item, choose one primary conversion goal and 1-3 matching metrics.
13. For each item, complete the required post fields.
14. For each visual item, write an extensive, detailed, model-portable AI prompt that follows the approved design system.
15. Keep full captions separate from generated image or video prompts.
16. Use a separate `text_overlay` field only when visible text should appear inside the generated image or video.
17. Include shared base prompts and channel overrides for cross-posted items.
18. Create an asset checklist for logos, source photos, product images, testimonials, video clips, screenshots, or other inputs needed later.
19. File unresolved important facts in `questions/open/`.
20. Move the task to review when the completion check passes; do not mark it done without the required design owner approval.

## Required Campaign Item Fields

Each campaign item must include:

- Item ID.
- Week and day slot.
- Post format.
- Campaign theme.
- Target audience.
- Offer or proof point.
- Conversion goal.
- Primary CTA.
- Channels.
- Cross-posting notes.
- Caption draft.
- Visual direction.
- AI image or video prompt.
- Negative prompt or style exclusions.
- Design-system tokens or references used.
- Required assets.
- Accessibility notes.
- Metrics to watch.
- Approval status.
- Open questions.

## Prompt Requirements

AI prompts should be copy-and-paste ready for multiple image or video models.

Each prompt should be detailed enough that different models can produce visually similar outputs. Include:

- Brand colors and design-system token references.
- Layout and composition.
- Format and aspect ratio.
- Visual hierarchy.
- Tone and mood.
- Subject matter.
- Scene or background.
- Lighting.
- Typography direction when relevant.
- Logo or asset placement when relevant.
- Channel-specific crop, motion, or formatting notes.
- Style exclusions and negative prompts.

When visible text is required, include a separate `text_overlay` field with exact words, placement, size hierarchy, color or token guidance, and typography direction.

## Metrics

Choose metrics by conversion goal. Default metric options include:

- Reach.
- Impressions.
- Saves.
- Shares.
- Comments.
- Profile visits.
- Link clicks.
- DMs.
- Calls booked.
- Quote requests.
- Purchases.
- Email signups.
- Video views.
- Average watch time.
- Follower growth.

Each campaign item should name the 1-3 metrics that best match its primary conversion goal.

## Completion Check

- `business/social.md` exists.
- `outputs/design-system.md` exists.
- `outputs/social-campaigns/first-month-campaign.md` exists.
- The campaign blueprint includes campaign summary, source context, selected channels, conversion goals, campaign themes, posting calendar, post library, AI prompt library, asset checklist, approval checklist, metrics to watch, open questions, and source notes.
- 20 campaign items are present.
- Required post fields are complete for every item.
- Every campaign item has one primary conversion goal.
- Every campaign item has 1-3 metrics to watch.
- Every visual item has a detailed, model-portable AI prompt.
- Cross-post overrides are documented where needed.
- Confirmed durable social facts have been promoted to `business/social.md`.
- Unresolved important facts are filed in `questions/open/`.
- No finished media files were generated or committed.
- `git diff --check` and `git status --short` have been run.

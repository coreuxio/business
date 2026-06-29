---
name: create-design-system
department: design
allowed_roles:
  - owner
  - department_owner
  - designer
  - agent
inputs:
  - business/profile.md
  - business/offers.md
  - business/audience.md
  - business/brand.md
  - business/constraints.md
  - assets/brand/**
  - outputs/design-system.md
required_protocols:
  - protocols/agent-work.md
  - protocols/content.md
  - departments/design/protocols.md
outputs:
  - outputs/design-system.md
  - assets/brand/**
  - business/brand.md
  - questions/open/**
  - sessions/**
---

# Create Design System

## When To Use

Use after foundational business context exists and the business needs a reusable design system for website, social media, infographics, AI-generated visual prompts, slide/deck visuals, and internal documents.

## Steps

1. Read `AGENTS.md`, the current session file, required protocols, and this skill.
2. Confirm that `business/profile.md`, `business/offers.md`, `business/audience.md`, `business/brand.md`, and `business/constraints.md` contain enough confirmed context for visual decisions.
3. If business name, audience, offers, tone, visual preferences, competitors or references, or existing assets are missing, create open questions instead of guessing.
4. Create or update `assets/brand/README.md` and organize reusable source assets under `assets/brand/logos/`, `assets/brand/colors/`, and `assets/brand/references/`.
5. Inventory logo slots for primary, horizontal, icon or symbol, light-background, dark-background, single-color, and social/avatar variants.
6. Mark each logo slot with file path, usage rules, minimum size, clear space, and approval status.
7. Ask the owner one question at a time for unresolved brand palette, typography, asset, or usage decisions.
8. Define a compact brand palette first: primary, secondary or support, accent, neutral direction, success, warning, error, and chart palette.
9. Map the confirmed palette into shadcn semantic tokens for light and dark mode.
10. Store token values as OKLCH for CSS usage and HEX fallbacks for non-web tools.
11. Use complete token tables; mark unresolved values as `needs_decision`.
12. Include shadcn-compatible CSS variable snippets for `:root` and `.dark` when values are known.
13. Define typography slots for `display`, `heading`, `body`, `mono`, and `caption`, including families, scale, weights, line heights, usage rules, and fallbacks.
14. Define layout and composition guidance for spacing, border radius, shadow and elevation, grid behavior, image treatment, icon style, and composition patterns.
15. Define lightweight component patterns for buttons, cards, forms, badges, alerts, navigation, content sections, stat blocks, quote or testimonial blocks, and CTA blocks.
16. Include accessibility requirements for contrast, readable type sizes, focus/ring behavior, motion restraint, alt text, and non-color-only chart or infographic meaning.
17. Include channel guidance for website, social media, infographics, AI image and design prompts, slide/deck visuals, and internal documents.
18. Include blueprint recipes for homepage sections, service cards, CTA blocks, Instagram square posts, story or reel covers, LinkedIn post graphics, simple infographics, stat cards, carousel slides, and presentation title slides.
19. Include AI prompt ingredients for brand colors, typography mood, logo usage constraints, visual motifs, composition rules, forbidden styles, aspect ratios, and example snippets.
20. Update `business/brand.md` only with confirmed durable brand facts.
21. Create follow-up tasks for missing logos, logo exploration, or unresolved visual decisions when needed.
22. Move the task to review when the completion check passes; do not mark it done without the required design owner approval.

## Completion Check

- `outputs/design-system.md` exists and is cross-channel, not website-only.
- The design system uses shadcn semantic tokens as its technical token schema.
- The token table is complete, with light and dark values present or marked `needs_decision`.
- Known colors include OKLCH values and HEX fallbacks.
- Logo slots are documented with approval status.
- Typography, layout, composition, component patterns, accessibility, channel guidance, AI prompt guidance, and blueprint recipes are included.
- Confirmed brand facts have been promoted to `business/brand.md`.
- Important unresolved decisions are filed in `questions/open/`.
- `git diff --check` and `git status --short` have been run.

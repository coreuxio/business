---
name: website
applies_to:
  - projects/website/**
  - outputs/website/**
owner_department: development
review_required_for_changes: true
---

# Website Protocol

## Must

- Every page must define audience, page goal, SEO strategy, and section goals.
- Every claim must be supported by business context or marked as an assumption.
- Functional pages and modules must capture workflows, data needs, permissions, and affected departments.
- Blueprint promotion must require approval from affected departments.
- Website planning must preserve existing blueprint content and approval metadata instead of replacing files wholesale.

## Must Not

- Do not invent services, guarantees, prices, credentials, legal terms, or business logic.
- Do not treat blueprint Markdown as deployed website code.
- Do not overwrite existing website blueprint files wholesale.

## May

- May create open questions when business context is missing.
- May create department tasks when a module affects another department.

## Validation Checks

- Page files include frontmatter, page strategy, SEO strategy, sections, and open questions.
- Module files include purpose, roles, workflows, data model, permissions, integrations, edge cases, and open questions.

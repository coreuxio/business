---
name: legal-policy
applies_to:
  - projects/website/policies/**
  - outputs/policies/**
owner_department: owner
review_required_for_changes: true
---

# Legal And Policy Protocol

## Must

- Treat generated Terms of Service, Privacy Policy, and similar documents as drafts until approved.
- Include `review_required: true` and approval metadata on policy drafts.
- Route unresolved legal or compliance questions to a human.

## Must Not

- Do not publish legal-facing text without explicit human approval.
- Do not invent legal terms or compliance representations.

## May

- May create draft policy language from confirmed business context.

## Validation Checks

- Policy files requiring review are not marked approved without approver metadata.

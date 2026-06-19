---
name: security
applies_to:
  - "**/*"
owner_department: owner
review_required_for_changes: true
---

# Security Protocol

## Must

- Keep secrets out of the repository.
- Treat accounting and private operational content as restricted by default.
- Store only safe operational summaries when sensitive details belong elsewhere.

## Must Not

- Do not store API keys, passwords, private keys, bank credentials, payroll records, private customer data, or private employee records.
- Do not commit `.env` files.

## May

- May store links or instructions for where approved external records live, without including secrets.

## Validation Checks

- Validator or manual review warns on obvious secret or sensitive-data patterns.

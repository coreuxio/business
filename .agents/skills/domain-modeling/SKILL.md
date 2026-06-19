---
name: domain-modeling
description: Build and sharpen a business-system domain model. Use when the user wants to pin down business terminology, record an important operating decision, or when another skill needs to maintain shared business language.
---

# Domain Modeling

Actively build and sharpen the business domain model as you design. This is for changing the model, not merely reading it.

## File structure

Use `business/glossary.md` as the main glossary. Create it lazily, only when the first term is resolved.

Use decision notes sparingly. Prefer the relevant issue folder when the decision belongs to one goal:

```text
issues/<issue-slug>/decision-notes.md
```

If the decision is broad business context rather than issue-specific, use:

```text
business/decisions.md
```

Create decision files lazily, only when there is a durable decision to record.

## During the session

### Challenge against the glossary

When the user uses a term that conflicts with `business/glossary.md`, call it out immediately.

Example: "Your glossary defines Client as a paying customer, but you seem to mean Lead here. Which term should be canonical?"

### Sharpen fuzzy language

When the user uses vague or overloaded terms, propose a precise canonical term.

Example: "You are saying account. Do you mean Customer, User, Vendor, or Billing Account? Those are different concepts."

### Discuss concrete scenarios

When business relationships are being discussed, stress-test them with realistic scenarios. Probe edge cases that force precise boundaries between audiences, offers, departments, tasks, approvals, and policies.

### Cross-reference canonical files

When the user states how something works, check whether canonical files agree. Prefer:

- `business/**`
- `departments/**`
- `protocols/**`
- `skills/**`
- relevant `issues/**`
- relevant `tasks/**`

If you find a contradiction, surface it and ask which source should change.

### Update `business/glossary.md` inline

When a term is resolved, update `business/glossary.md` right there. Do not batch these up. Use the format in [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md).

`business/glossary.md` is a glossary, not a spec, scratch pad, policy file, or decision log.

### Offer decision notes sparingly

Only offer to create a decision note when all three are true:

1. **Hard to reverse** - changing the decision later has meaningful cost.
2. **Surprising without context** - a future operator or agent would wonder why this choice was made.
3. **A real trade-off** - there were genuine alternatives and the chosen direction matters.

If any of the three is missing, skip the decision note. Use the format in [DECISION-NOTE-FORMAT.md](./DECISION-NOTE-FORMAT.md).

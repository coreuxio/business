# Decision Note Format

Decision notes live in the relevant issue folder when possible:

```text
issues/<issue-slug>/decision-notes.md
```

For broad business-system decisions, use:

```text
business/decisions.md
```

Create the file lazily, only when the first durable decision is needed.

## Template

```md
# Decision Notes

## YYYY-MM-DD - Short Decision Title

Context: one or two sentences about the situation.

Decision: one or two sentences naming the chosen direction.

Reason: one or two sentences explaining the trade-off.

Status: accepted
```

## Optional fields

Add these only when useful:

- `Owner:` who approved or owns the decision.
- `Rejected options:` alternatives worth remembering.
- `Review trigger:` when this decision should be reconsidered.

## When to offer a decision note

All three must be true:

1. Hard to reverse.
2. Surprising without context.
3. A real trade-off.

Do not create decision notes for obvious, temporary, or purely stylistic choices.

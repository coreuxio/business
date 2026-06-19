---
name: to-prd
description: Turn the current conversation into a local business PRD or planning brief. No interview: synthesize what has already been discussed.
disable-model-invocation: true
---

# To PRD

This skill takes the current conversation, repository context, and settled decisions and produces a local PRD. Do not interview the user; synthesize what you already know. If important decisions are missing, list them as open questions instead of inventing answers.

## Process

1. Read the current session file, relevant `business/**`, relevant issue folder, and any decision notes. Use `business/glossary.md` vocabulary when it exists.
2. Identify the highest useful validation seam for the work: the business behavior, workflow, approval, output, or policy that proves the goal is solved.
3. Write the PRD to the relevant local issue folder as `prd.md`. If no issue exists, create the PRD content for the user to place after the issue is created.
4. If the work affects workflows, departments, protocols, modules, permissions, or data models, mark that a business-logic architecture review is required before task breakdown.

Use `system/templates/prd.md` when present. Otherwise use this shape:

```markdown
# PRD

## Problem Statement

The problem the business, owner, customer, or team is facing.

## Solution

The proposed operating or deliverable change.

## User Stories

1. As an actor, I want a capability, so that I get a benefit.

## Business Decisions

- Settled offer, audience, workflow, department, approval, policy, or output decisions.

## Validation Decisions

- What must be checked manually or through automation.
- Which artifacts prove the work is complete.
- Which departments or owner roles must approve it.

## Out Of Scope

What this PRD intentionally excludes.

## Further Notes

Useful context that does not belong above.
```

Do not publish externally unless the repo is explicitly configured for external sync.

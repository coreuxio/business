# Out-of-Scope Knowledge Base

The `.out-of-scope/` directory stores persistent records of rejected or deferred business-system requests. It serves two purposes:

1. **Institutional memory** - why a request was rejected.
2. **Deduplication** - when similar requests return, the prior decision can be surfaced.

## Directory structure

```text
.out-of-scope/
  public-pricing.md
  same-day-delivery.md
  customer-portal.md
```

One file per concept, not per request.

## File format

```markdown
# Public Pricing

This business does not publish package prices until the accounting owner approves pricing rules in `business/offers.md`.

## Why this is out of scope

Publishing prices before approval would create customer expectations that the production and accounting departments have not accepted.

## Prior requests

- issues/example-pricing-request
```

## Naming

Use a short, descriptive kebab-case name for the concept.

## When to check `.out-of-scope/`

During triage, read `.out-of-scope/*.md` when evaluating a new request. Match by concept similarity, not exact keyword.

## When to write to `.out-of-scope/`

Only write here when an enhancement or request is rejected as `wontfix`. Do not write here for work that is already done, merely blocked, or deferred until more information arrives.

## Updating or removing out-of-scope files

If the owner changes their mind, update or delete the file and let the new request proceed through normal triage.

# Business Glossary Format

The canonical glossary lives at `business/glossary.md`.

## Structure

```md
# Business Glossary

Shared business language for this repository.

## Language

**Customer**:
A person or organization that pays for the business's offer.
_Avoid_: Client, buyer, account

**Lead**:
A person or organization that may become a customer but has not bought yet.
_Avoid_: Prospect, inquiry

**Offer**:
A product, service, package, or program the business can sell or deliver.
_Avoid_: Deal, thing we sell
```

## Rules

- Be opinionated. When multiple words exist for the same concept, pick the best one and list others under `_Avoid_`.
- Keep definitions tight. One or two sentences max.
- Define business concepts, not implementation details.
- Only include terms that matter to this business system.
- Group terms under subheadings when natural clusters emerge.

## Source notes

When a term came from an owner interview, issue, policy, or output, add a short source note below the definition:

```md
_Source_: owner interview 2026-06-19
```

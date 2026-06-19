# Business Context Docs

How the business-system skills should consume this repo's canonical business documentation.

## Before planning or editing, read these

- `business/profile.md`
- `business/offers.md`
- `business/audience.md`
- `business/brand.md`
- `business/constraints.md`
- `business/glossary.md` if it exists
- `business/decisions.md` if it exists
- relevant `departments/**`
- relevant `issues/**`
- relevant `tasks/**`
- recent relevant `sessions/**`

If optional files do not exist, proceed silently. The `/domain-modeling` skill creates glossary and decision files lazily when terms or decisions actually get resolved.

## Source of truth

Local repository files are canonical. Session files are continuity notes only. External trackers, chats, email, or app data are supporting context unless their contents are promoted into repository files.

## Use the glossary's vocabulary

When your output names a business concept, use the term as defined in `business/glossary.md`. If a needed concept is missing, either ask the user to resolve the term or invoke `/domain-modeling`.

## Flag decision conflicts

If your output contradicts `business/decisions.md` or an issue's `decision-notes.md`, surface it explicitly and ask whether the decision should be revisited.

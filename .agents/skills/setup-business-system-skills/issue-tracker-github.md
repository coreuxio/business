# External Sync: GitHub

Local repository files remain canonical. GitHub Issues can be used as an optional collaboration view.

## Conventions

- Create local issue and task files first.
- Sync only approved summaries or task briefs to GitHub.
- Record the GitHub issue number or URL in local frontmatter when synced.
- Do not treat GitHub comments as source of truth until relevant decisions or facts are promoted back into repository files.

## Useful commands

- Create an issue: `gh issue create --title "..." --body "..."`
- Read an issue: `gh issue view <number> --comments`
- List issues: `gh issue list --state open`
- Comment on an issue: `gh issue comment <number> --body "..."`
- Apply or remove labels: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- Close an issue: `gh issue close <number> --comment "..."`

## When a skill says "publish externally"

Create a GitHub issue that points back to the canonical local files.

# External Sync: GitLab

Local repository files remain canonical. GitLab Issues can be used as an optional collaboration view.

## Conventions

- Create local issue and task files first.
- Sync only approved summaries or task briefs to GitLab.
- Record the GitLab issue number or URL in local frontmatter when synced.
- Do not treat GitLab comments as source of truth until relevant decisions or facts are promoted back into repository files.

## Useful commands

- Create an issue: `glab issue create --title "..." --description "..."`
- Read an issue: `glab issue view <number> --comments`
- List issues: `glab issue list`
- Comment on an issue: `glab issue note <number> --message "..."`
- Apply or remove labels: `glab issue update <number> --label "..."` / `--unlabel "..."`
- Close an issue: `glab issue close <number>`

## When a skill says "publish externally"

Create a GitLab issue that points back to the canonical local files.

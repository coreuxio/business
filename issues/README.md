# Local Issues

Local issue folders capture goal-level planning. Each issue folder can map one-to-one to an external issue tracker when sync is enabled.

Use this shape when the artifacts are needed:

```text
issues/<issue-slug>/
  issue.md
  grill-notes.md
  prd.md
  business-logic-architecture-review.md
  business-logic-architecture-review.html
  task-breakdown.md
```

Do not create empty artifacts just to fill the shape. Start with `issue.md` and `grill-notes.md`, then add PRDs, architecture reviews, and task breakdowns when the goal needs them.

Local issue folder paths are stable. Use the `status` field in each `issue.md` frontmatter as the source of truth instead of moving issue folders between status directories.

Use `system/templates/business-logic-architecture-review.md` when a goal affects workflows, departments, protocols, modules, permissions, or data.

PRDs are Markdown-only by default. Use `system/templates/prd.md` when synthesizing local PRDs from settled grilling decisions.

Use `system/templates/task-breakdown.md` when turning a PRD into proposed vertical slices.

Task breakdowns require approval before proposed slices can become executable local task files.

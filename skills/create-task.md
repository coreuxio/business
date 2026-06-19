---
name: create-task
department: all
allowed_roles:
  - department_owner
  - agent
inputs:
  - system/templates/task.md
required_protocols:
  - protocols/agent-work.md
outputs:
  - tasks/**
  - departments/*/tasks/**
---

# Create Task

## When To Use

Use when creating a new local task file for a human or agent.

## Steps

1. Identify the owning department.
2. Pick the next task id.
3. Create the task from `system/templates/task.md`.
4. Link required protocols and skills.
5. Add acceptance criteria.
6. Add an activity log entry.
7. Update the current session file.

## Completion Check

Task file exists in a `todo/` folder, frontmatter status is `todo`, and referenced protocols and skills exist.

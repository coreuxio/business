---
name: to-issues
description: Break a plan, PRD, or planning brief into independently grabbable local issues or tasks using business vertical slices.
disable-model-invocation: true
---

# To Issues

Break a plan into independently grabbable business slices. A slice should deliver a narrow but complete path through the relevant business artifacts, departments, approvals, and outputs.

## Process

### 1. Gather context

Work from the current conversation, session file, source issue, PRD, decision notes, and relevant canonical files. If the user passes a path, read it fully.

### 2. Explore the business system

Read the relevant `business/`, `departments/`, `protocols/`, `skills/`, `issues/`, `questions/`, and `tasks/` files. Use glossary terms when available. Respect existing decision notes.

Look for work that should happen before slicing, such as resolving a blocking question, clarifying an owner approval, or deepening a shallow workflow module.

### 3. Draft vertical slices

Each slice must be:

- independently grabbable
- narrow
- complete
- verifiable
- assigned to a department or company-level owner
- clear about approvals and blockers

Business slices cut through all relevant artifacts. For example: update business facts, define the workflow, create the task, note approvals, and add validation in one slice when those pieces belong together.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each slice, show:

- **Title**
- **Target department**
- **Blocked by**
- **User stories covered**
- **Acceptance criteria**
- **Creates task**

Ask whether the granularity, dependencies, and ownership are right. Iterate until approved.

### 5. Create local artifacts

After approval, write or update `task-breakdown.md` in the source issue folder. Create executable task files only when approval is recorded in the breakdown.

Use `system/templates/task-breakdown.md` and `system/templates/task.md` when present.

Do not publish externally unless the repo is explicitly configured for external sync.

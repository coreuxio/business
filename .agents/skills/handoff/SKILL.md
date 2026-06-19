---
name: handoff
description: Compact the current conversation into a handoff document for another agent or future session to pick up.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. If this repository has a `sessions/` folder, update the current session file first, then save the handoff in `sessions/` unless the user asks for a temporary file.

Include a "suggested skills" section in the document, which suggests skills that the agent should invoke.

Do not duplicate content already captured in canonical artifacts such as business files, PRDs, plans, decision notes, issues, tasks, session files, commits, or diffs. Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.

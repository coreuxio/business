---
name: triage
description: Move local issues, questions, tasks, owner requests, and blockers through triage states, then write human-ready or agent-ready briefs.
disable-model-invocation: true
---

# Triage

Move raw work through a small state machine so the repository stays actionable.

## Reference docs

- [AGENT-BRIEF.md](AGENT-BRIEF.md) - how to write durable agent and human briefs.
- [OUT-OF-SCOPE.md](OUT-OF-SCOPE.md) - how to maintain rejected or deferred business requests.

## Roles

Two category roles:

- `bug` - something in the business system is wrong, stale, contradictory, or unusable.
- `enhancement` - new or improved business-system behavior, content, workflow, protocol, or output.

Five state roles:

- `needs-triage` - owner or maintainer needs to evaluate.
- `needs-info` - waiting on more information.
- `ready-for-agent` - fully specified and safe for an agent.
- `ready-for-human` - requires human judgment, approval, access, or sensitive context.
- `wontfix` - will not be actioned.

Every triaged item should have one category and one state. If states conflict, ask before changing anything.

## Invocation

The user invokes `/triage` and describes what they want in natural language.

Examples:

- "Show me anything that needs my attention."
- "Let's triage this open question."
- "Move this task to ready-for-agent."
- "What's blocked?"

## Show what needs attention

Inspect local repository files and present buckets, oldest first:

1. Open questions in `questions/open/`.
2. Tasks marked `blocked: true`.
3. Tasks in `todo/` without enough context for an agent.
4. Issues in `planning` or `needs-triage` states.
5. Session notes with unresolved next steps that were not promoted.

Show counts and one-line summaries. Let the maintainer pick.

## Triage a specific item

1. **Gather context.** Read the full local issue, question, task, session note, and relevant canonical files. Do not re-ask resolved questions.
2. **Check authority.** Identify which local file is canonical for the fact, decision, task state, or approval.
3. **Recommend.** Tell the maintainer your category and state recommendation with reasoning.
4. **Verify if possible.** For stale or contradictory artifacts, inspect the referenced files. For a claimed blocker, confirm whether it still blocks progress.
5. **Grill if needed.** If the item needs fleshing out, run `/grilling` and `/domain-modeling` together.
6. **Apply the outcome if authorized.**
   - `ready-for-agent` - write an agent brief.
   - `ready-for-human` - write a human brief explaining the needed judgment, access, or approval.
   - `needs-info` - write focused questions.
   - `wontfix` - record the reason in the issue, task, question, or out-of-scope file.
   - `needs-triage` - leave a clear triage note and next step.

## Needs-info template

```markdown
## Triage Notes

**What we have established:**

- point 1
- point 2

**What we still need:**

- question 1
- question 2
```

Questions must be specific and actionable.

## Resuming a previous session

Read prior triage notes and recent session files. Check whether any outstanding questions were answered elsewhere before asking again.

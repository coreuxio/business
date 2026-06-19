---
name: ask-bob
description: Ask which business-system skill or flow fits your situation. A router over the user-invoked skills in this template.
disable-model-invocation: true
---

# Ask Bob

You don't remember every skill, so ask.

A **flow** is a path through the skills. Most work follows the main flow, and a few on-ramps merge into it.

## The main flow: business goal -> operating output

The route most business-system work travels. You have a goal and want it turned into approved repository artifacts: business facts, issues, PRDs, task breakdowns, tasks, protocols, skills, website blueprints, or other operating outputs.

1. **`/grill-with-docs`** - sharpen the goal by interview. Start here when the work lives in this repository: it keeps business language and decision notes current as the conversation settles.
2. **Branch - can you settle every question in conversation?** If a question needs to be tried rather than debated, detour through a prototype, bridged by **`/handoff`** in both directions:
   - **`/handoff`** out, then open a fresh session against that file,
   - **`/prototype`** to answer the question with a throwaway workflow rehearsal, worksheet, offer model, customer journey, or mock operating artifact,
   - **`/handoff`** back what you learned, and reference it from the original goal thread.
3. **Branch - is this a multi-session change?**
   - **Yes** -> **`/to-prd`** (turn the settled thread into a business PRD/planning brief) -> **`/to-issues`** (split it into independently grabbable local issues or tasks). Start a fresh session for each approved slice.
   - **No** -> work the task in the same context window, updating the session file and canonical artifacts as you go.

### Context hygiene

Keep steps 1-3 in **one unbroken context window** when possible so the grilling, PRD, and task breakdown build on the same thinking. Each execution slice then starts fresh, working from the approved issue or task.

If a session gets long or loses clarity, use `/handoff` and continue in a fresh thread. Also keep the repository's `sessions/` file current; the handoff is for crossing context windows, while the session file is the durable continuity record for this repo.

## On-ramps

A starting situation that generates work, then merges onto the main flow.

- **Questions, owner requests, blockers, or follow-ups piling up** -> **`/triage`**. It moves local issues, questions, and tasks through triage states and produces agent-ready briefs or human-owner follow-ups.

  Triage is for raw incoming work. Issues and tasks produced by `/to-issues` should already be agent-ready, so do not re-triage them unless new information invalidates the plan.

## Business-system health

Not project work - upkeep.

- **`/improve-business-system-architecture`** - run when the repository feels harder to operate than it should. It surfaces shallow ownership, scattered decisions, unclear approvals, duplicated workflow rules, and weak seams between departments or artifacts. Picking one candidate generates a goal you can take into `/grill-with-docs`.

## Crossing sessions

- **`/handoff`** - when a thread is full or you need to branch off, this compacts the conversation into a markdown file. Open a new session and reference that file to carry the context across. Use it when you want a fresh context but need the current conversation preserved.
- **`/compact`** (built-in) - stay in the same conversation, letting earlier turns be summarized. Use it at intentional breaks between phases when you do not need verbatim history.

## Standalone

Off the main flow entirely.

- **`/grill-me`** - the same relentless interview as `/grill-with-docs`, but for a plan or decision that does not need repository artifacts yet.
- **`/teach`** — learn a concept over multiple sessions, using the current directory as a stateful workspace.
- **`/writing-great-skills`** — reference for writing and editing skills well.

## Precondition

**`/setup-business-system-skills`** - run before first serious use if the repo's local issue, session, and business-context conventions need to be adapted.

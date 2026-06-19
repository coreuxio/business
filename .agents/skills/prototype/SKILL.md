---
name: prototype
description: Create a throwaway business prototype to answer a workflow, offer, customer-experience, or operating-model question before committing it to canonical files.
disable-model-invocation: true
---

# Prototype

A prototype is a throwaway artifact that answers a business question. The question decides the shape.

## Pick a branch

Identify which question is being answered from the user's prompt, repository context, or a quick clarifying question:

- **"Does this workflow or operating model make sense?"** -> [WORKFLOW.md](WORKFLOW.md). Rehearse a process, task flow, approval path, handoff, offer model, or decision tree using a lightweight artifact.
- **"What should this feel like for the customer, owner, or team?"** -> [EXPERIENCE.md](EXPERIENCE.md). Create several alternate customer journeys, page outlines, service experiences, scripts, or mock operating artifacts.

If the question is ambiguous and the user is not reachable, default to the branch that best matches the source artifact: protocols/tasks usually mean workflow; brand/website/customer material usually means experience. State the assumption at the top of the prototype.

## Rules that apply to both

1. **Throwaway from day one.** Put prototypes under `projects/` or the relevant issue folder, and mark them clearly as prototypes.
2. **One question only.** A prototype answers a specific uncertainty. Split broad uncertainty into separate prototypes.
3. **Use real business context.** Pull facts from `business/`, `departments/`, `protocols/`, `issues/`, and `tasks/`. Mark assumptions.
4. **No fake authority.** Do not promote prototype content into `outputs/`, `business/`, protocols, or skills until the answer is accepted.
5. **Surface the decision.** The final prototype should make the trade-off visible enough for the owner to accept, reject, or revise it.
6. **Delete, archive, or absorb when done.** Once the question is answered, either delete the prototype, keep it in the issue as evidence, or promote the accepted decision into canonical files.

## When done

Capture the answer somewhere durable: the issue's grill notes, a decision note, the current session file, or the task activity log. If the user is unavailable, leave a clear `Verdict needed` section with the exact decision still required.

# Writing Agent And Human Briefs

A brief is a structured note that makes an issue, question, or task ready for the next actor. It should be durable enough that the item can sit for days or weeks and still be clear.

## Principles

### Durable over overly specific

Reference stable local artifacts, not fragile line numbers.

- Do name canonical files, departments, roles, protocols, skills, and expected outputs.
- Do state the business behavior or decision needed.
- Do not assume the current conversation will be available.
- Do not rely on private context that is not in the repository.

### Behavioral, not procedural

Describe what the business system should accomplish, not every editing step.

Good:

> The accounting department should own approval of public pricing references before they appear in website blueprints.

Weak:

> Open the pricing file and add a sentence.

### Complete acceptance criteria

Every brief needs concrete, verifiable acceptance criteria.

### Explicit scope boundaries

State what is out of scope to prevent unnecessary adjacent work.

## Template

```markdown
## Brief

**Category:** bug / enhancement
**State:** ready-for-agent / ready-for-human
**Summary:** one-line description of what needs to happen

**Current situation:**
Describe the current repository state or business-system gap.

**Desired outcome:**
Describe what should be true when the work is complete.

**Canonical context:**
- `business/...` - why it matters
- `departments/...` - owner or approval role
- `protocols/...` - relevant rule
- `issues/...` or `tasks/...` - source work

**Acceptance criteria:**
- [ ] Specific, testable criterion 1
- [ ] Specific, testable criterion 2
- [ ] Specific, testable criterion 3

**Out of scope:**
- Thing that should not change
- Adjacent work that belongs in a separate task
```

## Ready-for-human notes

Use `ready-for-human` when the next step requires:

- owner approval
- sensitive context
- legal, financial, or HR judgment
- credentials or private systems
- business risk acceptance
- taste or strategy judgment that cannot be delegated

Say exactly what the human must decide.

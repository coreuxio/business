---
name: improve-business-system-architecture
description: Scan a business-system repository for shallow ownership, scattered workflow rules, unclear approvals, and weak seams, then present improvement candidates.
disable-model-invocation: true
---

# Improve Business-System Architecture

Surface business-system friction and propose **deepening opportunities**: changes that make departments, workflows, protocols, skills, and planning artifacts easier for humans and agents to operate.

Use this vocabulary exactly:

- module
- interface
- implementation
- depth
- deep
- shallow
- seam
- adapter
- leverage
- locality

In this repository, a module might be a department, protocol, skill, issue workflow, task workflow, website blueprint process, policy workflow, or offer workflow.

## Process

### 1. Explore

Read the relevant business context and operating files first:

- `AGENTS.md`
- `business/**`
- `departments/**`
- `protocols/**`
- `skills/**`
- relevant `issues/**`
- relevant `tasks/**`
- recent relevant `sessions/**`

Explore organically and note where you experience friction:

- Where does understanding one workflow require bouncing between many files?
- Where is ownership shallow: the interface is nearly as complex as the actual work?
- Where do approval rules, task rules, or business claims repeat in multiple places?
- Where do session notes contain durable facts that were never promoted?
- Where do departments depend on each other without a clear seam?
- Where would an agent need private context to do the work safely?

Apply the deletion test to anything that looks shallow: would deleting it concentrate complexity in a more meaningful place, or just move the same confusion elsewhere?

### 2. Present candidates as an HTML report

Write a self-contained HTML file to the OS temp directory so nothing lands in the repo unless the user asks. Resolve the temp dir from `$TMPDIR`, falling back to `/tmp` (or `%TEMP%` on Windows), and write to `<tmpdir>/business-system-review-<timestamp>.html`.

For each candidate, show:

- **Artifacts** - files or folders involved
- **Problem** - why the current business-system architecture creates friction
- **Solution** - what would change
- **Benefits** - explained in terms of locality, leverage, approvals, and agent usability
- **Before / After diagram** - side-by-side, showing the shallow current shape and the deeper proposed module
- **Recommendation strength** - `Strong`, `Worth exploring`, or `Speculative`

End with a top recommendation.

See [HTML-REPORT.md](HTML-REPORT.md) for report structure and diagram guidance.

Do not propose exact file edits yet. After the report is ready, ask the user which candidate they want to explore.

### 3. Grilling loop

Once the user picks a candidate, run `/grilling` to walk the decision tree:

- What is the module?
- What is its interface?
- What sits behind the seam?
- Which department owns it?
- Which protocols or skills change?
- What approval is needed?
- What checks or manual validation prove it works?

Use `/domain-modeling` as decisions crystallize:

- Add new business terms to `business/glossary.md`.
- Record durable decisions in the relevant issue's `decision-notes.md` or `business/decisions.md`.
- File blocking questions in `questions/open/`.

If the candidate becomes real work, route it through the normal goal-to-task workflow.

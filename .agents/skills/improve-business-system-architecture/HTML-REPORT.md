# HTML Report Format

The business-system architecture review is rendered as a single self-contained HTML file in the OS temp directory. Tailwind and Mermaid may come from CDNs. Mermaid handles graph-shaped relationships; hand-built divs and inline SVG handle editorial before/after visuals.

## Scaffold

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Business-system architecture review - {{system name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
    <style>
      .seam { stroke-dasharray: 4 4; }
      .leak { stroke: #dc2626; }
      .deep { background: linear-gradient(135deg, #0f172a, #1e293b); }
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="candidates" class="space-y-10">...</section>
      <section id="top-recommendation">...</section>
    </main>
  </body>
</html>
```

## Header

System name, date, and a compact legend:

- solid box = module
- dashed line = seam
- red arrow = leakage
- thick dark box = deep module

Go straight into candidates.

## Candidate card

Each candidate is one `<article>`:

- **Title** - short, names the deepening, such as "Consolidate offer approval".
- **Badge row** - recommendation strength plus affected department or workflow.
- **Artifacts** - monospaced list of files or folders involved.
- **Before / After diagram** - the centerpiece.
- **Problem** - one sentence about the operating friction.
- **Solution** - one sentence about what changes.
- **Wins** - short bullets, such as "approval locality", "one source for claims", "agent-safe task intake".
- **Decision conflict callout** - one line if the candidate contradicts a prior decision note.

No long explanation. If a diagram needs a paragraph, redraw it.

## Diagram patterns

### Mermaid graph

Use a Mermaid graph when the point is dependency or handoff confusion.

```html
<div class="rounded-lg border border-slate-200 bg-white p-4">
  <pre class="mermaid">
    flowchart LR
      A[Offer request] --> B[Design notes]
      A --> C[Production notes]
      B -.claim leak.-> D[Website copy]
      C -.approval leak.-> D
      classDef leak stroke:#dc2626,stroke-width:2px;
      class B,C,D leak
  </pre>
</div>
```

### Ownership swimlane

Use horizontal lanes for departments. Before: work crosses lanes without an explicit handoff. After: a named seam and approval artifact connects the lanes.

### Source-of-truth stack

Show duplicated facts across sessions, issues, tasks, and business files. After: facts flow into one canonical file and artifacts reference it.

### Interface mass diagram

Two rectangles per module: interface surface area and implementation. Before: interface nearly equals implementation. After: narrow interface, deeper implementation.

## Tone

Plain English. Use the architecture vocabulary exactly:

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

Do not drift into generic words when a precise term applies. Wins should name the gain: "locality: approvals live in one module", "leverage: one task template covers all departments", "interface shrinks; protocol absorbs the scattered rules".

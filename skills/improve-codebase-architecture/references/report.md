# Report

One HTML file in the temp directory, in CMMD's look. The diagrams carry the argument. If a diagram needs a paragraph to make sense, redraw it.

## Build

1. Paste the **cmmd-visual-style** skill's `assets/tokens.css` into the page's `<style>` and write every color, font and radius against its names. No Tailwind, no colors picked by eye.
2. Load Mermaid from a pinned version and put the line from `assets/mermaid-init.txt` first in every Mermaid block, so diagrams render in CMMD's colors. That theme is light only, so the page sets `data-theme="light"` on `<html>` and stays light when the viewer's system is dark.
3. Put each diagram in a `<div class="mermaid">`, not a `<pre>`, and run Mermaid only after `document.fonts.ready`. Otherwise Mermaid sizes the boxes in a fallback font and clips the labels.
4. Before you open it, run `node <cmmd-visual-style>/scripts/inline-fonts.mjs <page.html> <page.html>` so the page renders in CMMD's fonts from disk. The page lives in the temp directory, so the inlined fonts never reach a repo.

```html
<!doctype html>
<html lang="en" data-theme="light">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Architecture review</title>
  <style>
    /* tokens.css goes here */
    body { background: var(--color-bg-primary); color: var(--color-text-primary); font-family: var(--font-family-sans); margin: 0; }
    main { max-width: 1040px; margin: 0 auto; padding: 48px 16px; }
    h1, h2, h3 { font-family: var(--font-family-heading); font-weight: 500; letter-spacing: 0; }
    .title { background: var(--brand-horizon); background-position: var(--brand-horizon-position); background-size: var(--brand-horizon-size); filter: saturate(1.16); border-radius: var(--brand-radius-2xl); padding: 40px 24px; }
    .card { background: var(--color-bg-secondary); border-radius: var(--brand-radius-2xl); padding: 16px; }
    .callout { background: var(--color-bg-tertiary); border-radius: var(--brand-radius-md); padding: 8px 12px; }
    .pair { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
    @media (max-width: 720px) { .pair { grid-template-columns: 1fr; } }
    .label { font-size: 12px; font-weight: 500; letter-spacing: 0.08em; text-transform: uppercase; color: var(--color-text-secondary); }
    code, .files { font-family: var(--font-family-mono); font-size: 13px; }
  </style>
  <script type="module">
    import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11.4.1/dist/mermaid.esm.min.mjs";
    mermaid.initialize({ startOnLoad: false, securityLevel: "strict" });
    await document.fonts.ready;
    await mermaid.run();
  </script>
</head>
<body>
  <main>
    <header class="title"><!-- repo, reviewed SHA and date --></header>
    <p><!-- legend --></p>
    <section id="core"><!-- the request trace, then core candidates --></section>
    <section id="candidates"><!-- the rest, ranked --></section>
    <section id="top"><!-- top recommendation --></section>
  </main>
</body>
</html>
```

## Header

The title block is the one place the Horizon appears. It holds the repo name, the reviewed commit SHA and its date. Under it, a one-line legend: a box is a module, a dashed line is a seam, a red arrow is a leak across a seam, a thick dark box is a deep module. No introduction.

## Core trace

The first diagram is the request trace from the core review, as a Mermaid sequence diagram: in CMMD one Sidekick chat turn from the client to the streamed reply, elsewhere the request the core serves. Draw only the processes it really crosses. Shade the hops that only pass data along. Put the hop count and pass-through count above it.

## Candidate card

One `<article class="card">` per candidate, in rank order. Cards sit on paper by tone alone: no border, no shadow.

- **Title.** Names the deepening, in domain words: "Give connector auth one module", not "Refactor ConnectorAuthService".
- **Badges.** Strength (Strong in `--color-success`, Worth exploring in `--color-warning`, Speculative in `--color-text-secondary`), the dependency category, and "Core" when it is in Sidekick, chat, connectors or Brain.
- **Files.** The paths, in mono.
- **Evidence row.** Churn, fixes, callers, hops, deletion test result, proof coverage. Numbers, not adjectives.
- **Before and after.** Side by side in `.pair`, about 320px tall. See the diagram types below.
- **Problem.** One sentence on what hurts.
- **Change.** One sentence on what would merge, hide or move, and where the seam would sit.
- **Wins.** Short bullets in the vocabulary's words: "locality: connector auth bugs land in one module", "leverage: one interface for 4 callers", "tests cross one seam instead of 3".
- **ADR callout.** Only when the candidate goes against an ADR or a repo rule: one line in a `.callout` box, its label in `--color-warning`, saying which ADR and why it is worth reopening.

## Diagram types

Pick the one that fits each candidate, and vary them across the report.

- **Mermaid flowchart.** For "X calls Y calls Z". Color a leak edge with `linkStyle <n> stroke:#dc2626,stroke-width:2px`, where `<n>` is the edge's position counting from 0 and `#dc2626` is `--color-error`. Mermaid does not read CSS variables, so use the hex. Give the deep module a thick border with `classDef deep stroke:#171717,stroke-width:3px` (`#171717` is ink).
- **Mermaid sequence.** For "before: 6 round trips, after: 1".
- **Stack of bands.** Hand-built divs, one band per layer a call passes through. Before: many thin bands that each do little. After: one thick band named for what it now owns.
- **Interface against implementation.** Two bars per module, one for the size of its interface and one for its implementation. Shallow: the bars are nearly the same height. Deep: a short interface bar over a tall implementation bar.
- **Collapse.** Before: nested boxes for a call tree. After: one box, with the calls that became internal shown faded inside it.

## Top recommendation

One larger card at the end: which candidate to do first, one sentence on why, and a link to its card.

## Words

Use the vocabulary's words: module, interface, implementation, depth, deep, shallow, seam, adapter, leverage, locality. Never component, service or unit for a module, API or signature for an interface, or boundary for a seam. Don't write "easier to maintain" or "cleaner". Say what gets one place to change or one seam to test. Sentence case headings, no em dashes, no emoji.

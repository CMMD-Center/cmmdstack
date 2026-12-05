---
name: cmmd-visual-style
description: CMMD's V11 look for anything an agent renders, with its tokens, fonts, logo, app glyphs, chart colors and a Mermaid theme. Use before making a video, slide, HTML page, PDF, chart, rendered diagram or image, including the visuals in ketchup, ketchup-video, how, teach and pr.
---

# CMMD visual style

Everything an agent draws for CMMD looks like the CMMD app: ink on warm paper, Google Sans headings
over Roboto, hairline rules, soft lift instead of heavy borders, and color spent in only a few
places. Use the files here; do not pick colors or fonts by eye.

| File | What it is |
|---|---|
| [`assets/tokens.css`](assets/tokens.css) | Every token, light and dark, with the app's names. Paste it into a page's `<style>` |
| [`assets/tokens.json`](assets/tokens.json) | The same values for scripts and renderers that are not CSS |
| [`assets/mermaid-init.txt`](assets/mermaid-init.txt) | The first line of a Mermaid diagram, so it renders in CMMD's colors |
| [`assets/mermaid-init-dark.txt`](assets/mermaid-init-dark.txt) | The same line for a diagram on a dark page |
| [`assets/brand/`](assets/brand/) | The D Horizon Mirror symbol and wordmark, and the V11 app glyphs |
| [`scripts/inline-fonts.mjs`](scripts/inline-fonts.mjs) | Inlines CMMD's fonts into an HTML file before you render it from disk |
| [`scripts/tokens.mjs`](scripts/tokens.mjs) | Reads `tokens.css` into `{ light, dark }` for scripts |

## The look

V11 is binding. CMMD's `DESIGN.md` describes it, and the app's `shared/brand/v11-identity.ts`,
`shared/brand/v11-palette.ts` and `client/src/styles/brand-v11.css` define it. These rules follow
them. Where this file and CMMD's disagree, CMMD's wins; fix this file.

- **Ground and ink.** Paper `--color-bg-primary`, cards `--color-bg-secondary`, quiet panels
  `--color-bg-tertiary`, ink `--color-text-primary`. Secondary text is `--color-text-secondary`,
  never a gray you mixed. One filled ink element per row or bar; everything else is a quiet fill or
  plain text.
- **Type.** Headings in `--font-family-heading` at weight 500 with letter-spacing 0. Never bold:
  hierarchy comes from size and space. Body in `--font-family-sans`, code and commands in
  `--font-family-mono`. Small uppercase labels are 12px, weight 500, 0.08em tracking, in
  `--color-text-secondary`. No other fonts.
- **Depth from tone.** A card is `--color-bg-secondary` on `--color-bg-primary` or
  `--color-bg-tertiary`, with no border and no shadow. Draw one hairline
  (`--color-border-default`) only where the layer changes, and never on a card that already sits on
  a different tone. Only things that float, such as a menu or popover in a mockup, take
  `--brand-shadow-lg`.
- **Corners.** 4px on controls (`--brand-radius-md`), 6px on menu items and rows
  (`--brand-radius-lg`), 10px on cards and panels (`--brand-radius-2xl`), 4px on anything inside a
  container so corners nest, 8px on app tiles. Avatars are rounded rectangles, never circles.
- **Status.** `--color-success`, `--color-warning`, `--color-error` and `--color-info`, only when
  there is a status to report.
- **App tiles.** The `--brand-tile-*` pairs mark which app you are in: warm for Sidekick and
  Meetings, violet for Brain and Capture, blue for Comms and The List. Use them only on an app's own
  tile or glyph, never for emphasis, status, highlights or notes.
- **The Horizon.** The three hues (`--brand-warm`, `--brand-pink`, `--brand-cool`) mark a moment:
  an arrival, a commitment or a finish. Use the Still field (`--brand-horizon`) once per piece, on
  its cover or title block. Set `background-position: var(--brand-horizon-position)`,
  `background-size: var(--brand-horizon-size)` and `filter: saturate(1.16)` with it, as the app does.
  Never as a card background, a section divider, a glow around content, or anything that repeats.
- **One meaning per color.** A color or shape means the same thing everywhere in one piece.
- **Motion.** Only to show a change of state: 150ms on `--brand-ease`. Nothing scales, bounces,
  pulses, shimmers or loops, and `prefers-reduced-motion` drops it to 0.01ms.
- **Logo.** Use the files in `assets/brand/`; never redraw or retype it. The lockup is the symbol beside
  the wordmark, the symbol 66/80 of the wordmark's height with a 22/80 gap. Swap the master fill
  `#171717` for `currentColor` to recolor it, which a dark view needs. App names get their V11 glyph
  from `assets/brand/icons/`.
- **Never** gradients other than the Horizon, emoji or Unicode symbols as icons, glass or blur, text
  in a gradient, colored side borders, sparkle or glow styling on agent output, or a font the tokens
  do not name.

## By output

**HTML page or PDF.** Paste `tokens.css` into the page and write against its names. Before rendering
from disk, run `node scripts/inline-fonts.mjs page.html /tmp/page-fonts.html`, render the temporary
file (headless Chrome `--print-to-pdf` or `--screenshot`), then delete it. Check the PDF embeds
`GoogleSans` and `Roboto` with `pdffonts`; a fallback font means the inlining did not run.
cmmdstack's tip sheet (`docs/tip-sheet.src.html`, built by `scripts/build-tip-sheet.mjs`) is the
worked example.

**Video slides** (ketchup-video and the like). Build each slide as a 1920x1080 HTML page on
`--color-bg-primary`, render the frames with headless Chrome after inlining the fonts, and join them
with ffmpeg. Headings at least 56px in the heading font; labels at least 28px. The subtitle strip
is `--color-bg-secondary` with a hairline top rule, its text 30px `--color-text-primary` in the sans
font, and the symbol at 24px in its right end. Use the Still Horizon on the first slide only, and
the glow (`--brand-horizon-glow`, at opacity 0.9) at most once, under a black closing slide. Keep
approved brand lines word for word, set the line breaks yourself, and never leave one word alone on
a last line.

**Mermaid.** Put the line from `assets/mermaid-init.txt` first inside the code block, or
`assets/mermaid-init-dark.txt` when the diagram will be seen on a dark page. Chat views that ignore
it still render the diagram.

**Charts.** Series take `--chart-1` to `--chart-6` in order; one series is `--chart-1` (ink). Gridlines
`--color-border-subtle`, axis text `--color-text-secondary` in the sans font with tabular numbers.
Highlight one series with color and keep the rest ink or `--color-text-secondary` rather than
coloring all of them.

**Dark.** When the output will be seen in a dark view, use the dark values: `tokens.css` switches on
`prefers-color-scheme: dark`, and `tokens.json` has them under `dark`. A page that must stay light,
such as one with a light-only Mermaid diagram, sets `data-theme="light"` on `<html>`.

**Claude artifacts and other published pages.** Follow the host's page rules for structure (title,
allowed script hosts, light and dark handling), and this skill for every color, font, corner and
shadow. Where the host's design guidance disagrees on the look, this skill wins.

The logo and glyph files are CMMD's marks. The MIT license on cmmdstack does not cover them.

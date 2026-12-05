# Render a chart

Render each `.mmd` file that you show with the npm package `pele@1.9.0`, and give the user the SVG. Install Pele once, outside the repo. Write each SVG next to its `.mmd` file, with the same name. The API is at https://pele.run/api. Pass `{ limit: 1_000_000, outputLimit: 8_000_000, maxEdges: 10_000 }` as the options of `render`. Pele's defaults are smaller than a chart of 500 states can be. When Pele throws a `PeleError`, show the user the Mermaid text and the error.

## Colors

Pele ignores Mermaid `theme` and `themeVariables`. Set its `--pele-*` CSS variables on `.pele`. https://pele.run/theming lists them. The command gives each state the color class of its group, such as `class sN teal`. It marks each bad state with `class sN breaks` or `class sN mayBreak`, each state on the shortest path to a bug with `class sN bugPath`, and each state that a PROPERTY counterexample repeats forever with `class sN repeats`. Pele puts these classes on the state's node. Color the classes with CSS.

The `.mmd` file has a `classDef` line for `breaks` and for `mayBreak`, so that any Mermaid viewer shows the bug marks. It has no `classDef` for the group colors, `bugPath`, or `repeats`. Pele writes each `classDef` color as a `style` attribute on the node, and a `style` attribute wins over a normal CSS rule. So the rules for the marks below use `!important`. Without it, a dark theme keeps the light mark colors. A bug mark sets the fill and the text, and `bugPath` and `repeats` set the border. Put the mark rules after the group colors, so that a mark shows over the group color.

Use these colors. They are CMMD's V11 tokens from the [**cmmd-visual-style**](../../cmmd-visual-style/SKILL.md) skill: groups tint a chart color into the card, bad states use the error and warning colors, and the bug path uses the info color. Put them in a `<style>` element at the start of each SVG. Each SVG then follows the light or dark setting of the viewer.

```css
.pele {
  --pele-bg: #ffffff;
  --pele-fg: #171717;
  --pele-muted: #525252;
  --pele-line: #6b6b6b;
  --pele-surface: #fbfbfa;
  --pele-surface-alt: #f6f6f4;
  --pele-border: #d4d4d0;
}
.pele .blue rect { fill: color-mix(in srgb, #0064d1 14%, #ffffff); }
.pele .orange rect { fill: color-mix(in srgb, #a35f00 14%, #ffffff); }
.pele .purple rect { fill: color-mix(in srgb, #9043b6 14%, #ffffff); }
.pele .yellow rect { fill: color-mix(in srgb, #8a5300 10%, #ffffff); }
.pele .teal rect { fill: color-mix(in srgb, #22833b 14%, #ffffff); }
.pele .tan rect { fill: color-mix(in srgb, #171717 8%, #ffffff); }
.pele .pink rect { fill: color-mix(in srgb, #d12546 14%, #ffffff); }
.pele .breaks rect {
  fill: #ffffff !important;
  stroke: #dc2626 !important;
  stroke-width: 2.5px !important;
}
.pele .breaks text {
  fill: #dc2626 !important;
}
.pele .mayBreak rect {
  fill: #ffffff !important;
  stroke: #8a5300 !important;
  stroke-width: 2.5px !important;
}
.pele .mayBreak text {
  fill: #8a5300 !important;
}
.pele .bugPath rect {
  stroke: #1d5fbf !important;
  stroke-width: 2.5px !important;
}
.pele .repeats rect {
  stroke: #9043b6 !important;
  stroke-width: 2.5px !important;
  stroke-dasharray: 6 3;
}
@media (prefers-color-scheme: dark) {
  .pele {
    --pele-bg: #1c1c1e;
    --pele-fg: #ffffff;
    --pele-muted: #8d8d93;
    --pele-line: #8d8d93;
    --pele-surface: #000000;
    --pele-surface-alt: #2c2c2e;
    --pele-border: #48484a;
  }
  .pele .blue rect { fill: color-mix(in srgb, #0a84ff 24%, #1c1c1e); }
  .pele .orange rect { fill: color-mix(in srgb, #ff9f0a 24%, #1c1c1e); }
  .pele .purple rect { fill: color-mix(in srgb, #bf5af2 24%, #1c1c1e); }
  .pele .yellow rect { fill: color-mix(in srgb, #ff9f0a 14%, #1c1c1e); }
  .pele .teal rect { fill: color-mix(in srgb, #30d158 24%, #1c1c1e); }
  .pele .tan rect { fill: #2c2c2e; }
  .pele .pink rect { fill: color-mix(in srgb, #ff375f 24%, #1c1c1e); }
  .pele .breaks rect {
    fill: #1c1c1e !important;
    stroke: #ff453a !important;
  }
  .pele .breaks text {
    fill: #ff453a !important;
  }
  .pele .mayBreak rect {
    fill: #1c1c1e !important;
    stroke: #ff9f0a !important;
  }
  .pele .mayBreak text {
    fill: #ff9f0a !important;
  }
  .pele .bugPath rect {
    stroke: #0a84ff !important;
  }
  .pele .repeats rect {
    stroke: #bf5af2 !important;
  }
}
```

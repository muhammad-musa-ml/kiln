# Review a dashboard in six measurable passes

Researched 2026-12-01.

## Strengths and best use

One screen and six small passes make design decisions easy to review. Use the method to improve hierarchy and legibility while keeping the underlying task stable. The reel is a visual demonstration. Its final shot changes the displayed data and copy, so it does not isolate the effect of styling.

## Apply the six passes

1. **Spacing.** Use a shared rhythm for card gaps and padding, such as 8, 16 and 24 CSS pixels. A 16px gap already fits that rhythm. Treat 4px as an optional detail step. [Material baseline grids](https://m1.material.io/layout/metrics-keylines.html) illustrate this choice in density-independent units.
2. **Color.** The approximate reel accent `#EA4A28` measures 3.81:1 on white and 3.29:1 on its warm background `#F1EEE9`. For normal text, `#C23A15` gives 5.37:1 and 4.64:1 respectively. Recheck rendered colors and adjacent chart elements. [Text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) and [non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) cover different cases.
3. **Icons.** Use one family, such as [Lucide](https://lucide.dev/guide/). Give icon-only buttons accessible names, keep helpful visible labels and hide decorative icons from assistive technology.
4. **Type.** Use a small weight scale, for example 400, 600 and 700 with [Inter](https://github.com/rsms/inter). The reel leaves its weight values unspecified. Verify readable labels and wrapping at narrow widths.
5. **Depth.** Use restrained borders and shadows. Maintain clear control boundaries and a distinct keyboard focus indicator.
6. **Motion.** Animate only meaningful changes. Render final metric values immediately for [reduced motion](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion). Keep the accessible value stable during any visual count-up.

## Public tooling

Damir Sokolovsky's [Unslop skill](https://github.com/heydamir/unslop) documents a separate nine-pass audit and is licensed CC BY 4.0. The reel creator's prompt is distributed by DM and remains unavailable here. The publisher and [Claude Code install documentation](https://code.claude.com/docs/en/plugins/install) support the commands below. Review the skill in a scratch project before installation.

```sh
claude plugin install unslop --marketplace heydamir/unslop --scope local
```

Use `/unslop` in Claude Code. In Codex, the publisher documents this prompt for installation, followed by `$unslop` in a fresh session.

```text
$skill-installer install https://github.com/heydamir/unslop/tree/main/skills/unslop
```

## Project idea

Improve an original dashboard with fixed sample data. Save screenshots at phone and desktop widths, log one change per pass, and test finding a metric, using the primary action by keyboard, and reading the final results with reduced motion. Keep accessibility observations beside the comparative screenshots.

## Reusable prompt

```text
Audit an original dashboard in six passes: spacing, color, icons, type, depth, motion. Freeze the data, copy, and task. For each pass show the change and what it improves. Check contrast against adjacent rendered colors, keyboard access, and immediate final values with reduced motion.
```

## Original sources
- https://www.instagram.com/reel/DfEu7TDPiVO/

# Performance

Tailwind on the v4 line is fast by default: the Oxide engine builds quickly, and
generated CSS is small because only used utilities are emitted and identical
utilities are shared rather than duplicated. Most performance problems are not the
framework; they are a handful of avoidable pitfalls (chiefly dynamic class names)
and the usual web-performance factors (fonts, images, critical path) that Tailwind
touches but does not own. Warn against premature optimization: measure before you
change anything. Confirm current behavior against the official docs (see
`official-sources.md`).

## How the generated CSS stays small

Tailwind emits CSS only for utilities it detects in your source, and repeated
utilities across a thousand elements produce one rule, not a thousand. This is
why utility-first CSS tends to grow sub-linearly with the app: new markup mostly
reuses existing utilities. The practical consequence is that hand-written custom
CSS, not utilities, is usually where stylesheet bloat comes from. Prefer tokens
and utilities over accumulating bespoke CSS (see
`references/theme-and-design-tokens.md`).

## The dynamic-class pitfall (most important)

Content detection reads class names as literal text in your files. A class name
assembled at run time is invisible to it, so its CSS is never generated:

```js
// Broken: the full class name never appears literally in source.
const color = "red";
const cls = `bg-${color}-500`; // detection cannot see "bg-red-500"
```

The fix is to keep whole class names present as literal strings and select among
them:

```js
// Works: both full class names exist literally in source.
const cls = danger ? "bg-red-500" : "bg-green-500";
```

For variant components, map a prop to complete class strings (a lookup object of
full class names), which is both detectable and readable (see
`references/component-architecture.md`). If you truly need a value that cannot be
enumerated, use an arbitrary value with a CSS variable
(`style="--v: ...; bg-[var(--v)]"`) rather than string-building a utility name.
This pitfall is the top cause of both "my utility does not apply in production"
bugs and, when worked around badly with `safelist`-style broad inclusion, of
bloated CSS.

## Duplication and dead CSS

- Duplication in generated output is rare because utilities are shared; duplication
  in hand-written CSS is not. Audit custom stylesheets for repeated declarations
  that should be tokens or utilities.
- Dead CSS mostly comes from custom rules whose selectors no longer match any
  markup, and from `@apply`-built classes that outlived their usage. Utilities are
  self-pruning (unused ones are never generated); bespoke CSS is not. Periodically
  remove unreferenced custom rules.

## Fonts

Fonts are frequently the largest and most render-blocking asset, and Tailwind does
not manage font loading. Practical guidance:

- Self-host and preload the critical font, subset it to the characters you need,
  and use `font-display: swap` (or an appropriate strategy) to avoid invisible
  text while loading.
- Prefer a system font stack (`--font-sans` mapped to system UI fonts) when brand
  does not require a custom face; it is the fastest possible option.
- Limit the number of families and weights. Each additional weight is another
  file. This is a design-token decision (see
  `references/theme-and-design-tokens.md`) with a direct performance cost.

## Images

Also outside Tailwind, but Tailwind's layout utilities interact with them:

- Reserve space with `aspect-*` (and width/height) so images do not cause layout
  shift as they load (a CLS factor). See `references/layout.md`.
- Use responsive image techniques (`srcset`, modern formats) and lazy-load
  offscreen images. Your framework's image component often handles this.

## Critical path and first paint

- Keep the entry CSS lean; it is typically render-blocking. Because utilities are
  shared and only-as-used, this is usually fine by default. The risk is a large
  hand-written layer or a heavy plugin adding CSS you do not use.
- For theming, prevent a flash of the wrong theme by setting the theme before
  first paint (see `references/dark-mode.md`); a flash is a perceived-performance
  problem as much as a correctness one.

## Premature optimization

Do not restructure a setup for performance without evidence. The Oxide engine and
shared-utility model mean most apps have small, fast CSS without intervention.
Before optimizing:

1. Measure the actual generated CSS size and the real page metrics (a bundle
   analyzer and a Lighthouse or field-data run).
2. Identify the real cost (often fonts or images or third-party scripts, not
   Tailwind's CSS).
3. Fix the measured problem, and re-measure.

Micro-managing utility usage to shave bytes usually costs more in readability than
it saves, because the CSS was already small. Spend the effort where the
measurement points.

## What to check in a review

- Any run-time string-built class names that detection cannot see (the top
  pitfall)?
- Is stylesheet weight coming from a large hand-written or `@apply` layer rather
  than utilities?
- Are there dead custom rules and orphaned `@apply` classes?
- Fonts: self-hosted, subset, limited families and weights, non-blocking load?
- Images: space reserved with `aspect-*`, responsive, lazy where appropriate?
- Is any proposed optimization backed by a measurement, or is it premature?
</content>

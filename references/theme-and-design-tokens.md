# Theme and Design Tokens

The theme is the single source of truth for your visual language. On the v4 line,
you define it in CSS with `@theme`, and each token becomes both a CSS custom
property and a matching utility. Getting the token layer right is the highest
-leverage decision in a Tailwind setup, because it determines whether a visual
change is one edit or a thousand. Confirm token namespaces and behavior against
the official docs before relying on specifics (see `official-sources.md`).

## `@theme` basics

```css
@import "tailwindcss";

@theme {
  --color-brand-500: oklch(0.62 0.19 255);
  --color-brand-600: oklch(0.55 0.19 255);
  --spacing: 0.25rem;
  --radius-card: 0.75rem;
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
}
```

Two things happen for each token. It is emitted as a CSS custom property (so
`var(--color-brand-500)` works anywhere, including in hand-written CSS and
third-party components), and it generates utilities in the matching namespace
(so `bg-brand-500`, `text-brand-500`, `rounded-card`, and `font-sans` exist).
This dual nature is why `@theme` is preferred over a plain `:root` block of
custom properties: plain custom properties give you variables but not utilities.

The token namespace determines which utilities are generated. For example
`--color-*` feeds color utilities, `--font-*` feeds font-family utilities,
`--radius-*` feeds border-radius utilities, `--breakpoint-*` feeds responsive
variants, and `--container-*` feeds container-query and max-width utilities. Use
the documented namespaces so utilities generate as expected.

## Why tokens over hardcoded values

A hardcoded `bg-[#1e3a8a]` or `mt-[13px]` is invisible to the design system. It
cannot be themed, it drifts from its neighbors, and changing the brand means
finding every literal. A token (`bg-brand-800`, `mt-3`) draws from a constrained,
named scale, so the value is consistent by construction and changeable in one
place. Arbitrary values (`[...]`) are a legitimate escape hatch for a genuine
one-off, but a codebase full of them signals a missing token. See
`references/anti-patterns.md` (hardcoded colors, inconsistent spacing).

## Color

The v4 line ships an `oklch()` default palette. OKLCH is perceptually uniform, so
lightness steps look evenly spaced to the eye, and it can express colors outside
sRGB on capable displays. When defining brand colors, prefer `oklch()` for the
same reasons, but any valid CSS color works.

Design your color tokens in two layers, especially once theming or dark mode is
involved:

- Primitive (physical) colors: the raw palette, named by hue and step, for
  example `--color-blue-500`, `--color-slate-900`. These rarely change.
- Semantic (functional) colors: names by role, for example
  `--color-surface`, `--color-foreground`, `--color-primary`,
  `--color-border`, `--color-danger`. These reference primitives (or are set per
  theme) and are what components should use.

Components referencing semantic tokens (`bg-surface`, `text-foreground`) can be
re-themed by swapping what the semantic tokens point to, without touching a
single component. This is the backbone of dark mode and multi-brand. See
`references/dark-mode.md` and `references/design-systems.md`. The tradeoff is one
more layer of indirection; for a single-brand, light-only site it may be
unnecessary, so introduce the semantic layer when a second theme or brand is on
the horizon, not preemptively for its own sake.

`color-mix()` (available in the v4 line) lets you derive related colors (hovers,
subtle backgrounds) from a base token without defining every step by hand, which
keeps the palette small and consistent. Use it deliberately; deriving everything
can make the actual rendered color hard to predict.

## Spacing

Prefer a single spacing base that generates a consistent scale, so margins,
padding, gaps, and sizes all draw from the same rhythm. A common approach is one
`--spacing` base from which the numeric scale is derived, giving predictable
`p-4`, `gap-6`, `mt-2` values. Consistency here is what makes a UI feel aligned;
ad hoc pixel values are the most common source of subtle visual noise. Reserve
arbitrary spacing for true exceptions.

## Typography

Define font families (`--font-*`), and treat your type scale (sizes, line
heights, weights, tracking) as tokens or as a small set of composed utilities.
For long-form content, the official typography plugin (`@tailwindcss/typography`,
providing `prose` classes) is worth considering, but it is an opt-in dependency,
not a default; add it when you render author-controlled HTML (markdown, a CMS),
not for app chrome.

## Radius, shadow, and other scales

Radius (`--radius-*`) and shadow tokens should be small, named, and semantic
where it helps (`--radius-card`, `--radius-pill`). A named radius shared by cards,
inputs, and buttons keeps the product coherent and makes a global rounding change
trivial. The same logic applies to shadows, borders, and z-index (see
`references/layout.md` for a z-index strategy).

## Breakpoints and container

Breakpoint tokens (`--breakpoint-*`) define your responsive variants. Container
tokens (`--container-*`) drive both max-width utilities and container-query sizes.
Keep the breakpoint set small and intentional; a proliferation of custom
breakpoints is harder to reason about than a few well-chosen ones. Container
queries (covered in `references/responsive-and-container-queries.md`) are often a
better fit than viewport breakpoints for reusable components, because the
component responds to its own width rather than the viewport's.

## Multiple themes, multi-brand, and white-label

The token architecture is what makes these tractable. The pattern:

1. Define primitives once.
2. Define semantic tokens that reference primitives.
3. Override the semantic tokens per theme or brand, scoped by a selector (for
   example `[data-theme="dark"]`, `[data-brand="acme"]`), or per tenant at run
   time by setting the custom properties on a root element.

Because semantic tokens are plain CSS custom properties, a brand or tenant theme
is just a different set of values for the same variable names, and components
never change. White-label products can even set these variables at run time from
tenant configuration. Depth, including run-time theming and the versioning of the
token contract, is in `references/design-systems.md`.

Do not build the full multi-brand machinery for a single-brand product. It adds
indirection with no payoff until a second brand exists. The migration from
single to multi-brand is mostly "introduce a semantic layer", which is
incremental, so deferring it is safe.

## `@config` back-compat

A JavaScript `theme` config still works through `@config "./tailwind.config.js";`.
This is a legitimate bridge while migrating, or when a tool expects the JS shape.
For new work on the v4 line, prefer `@theme` so tokens live with the rest of your
CSS configuration and generate custom properties automatically. Avoid maintaining
the same tokens in both places, which invites drift (see
`references/anti-patterns.md`, design token duplication).

## What to check in a review

- Are tokens the source of truth, or are raw hex and pixel values scattered in
  markup?
- Is there a semantic color layer where theming or dark mode exists, or do
  components reference primitives directly?
- Is the spacing scale consistent, or are there many arbitrary values?
- Are radius, shadow, and typography tokenized and reused?
- Is the same token defined in two places (`@theme` and a JS config)?
- Are breakpoints few and intentional?
</content>

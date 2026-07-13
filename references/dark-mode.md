# Dark Mode

Dark mode is a theming problem, and the token architecture is how you solve it
cleanly: components reference semantic tokens, and dark mode swaps what those
tokens point to. This reference covers the two strategies, persistence, the SSR
flash problem and its fix, and how dark mode generalizes to multiple themes.
Confirm the current variant syntax against the official docs (see
`official-sources.md`).

## Two strategies

### Preference-based (the default)

On the v4 line, the `dark:` variant responds to `prefers-color-scheme` out of the
box. `dark:bg-surface` applies when the operating system requests dark. This is
the simplest option and the right default when you do not need a user-facing
toggle: the UI follows the system, there is no state to store, and there is no
flash because the media query is evaluated by the browser before paint.

### Class or selector based (opt-in)

When you want an in-app toggle (light, dark, or follow-system), switch to a
selector strategy with a custom variant:

```css
@custom-variant dark (&:where(.dark, .dark *));
```

Now `dark:` activates when a `.dark` class is present on an ancestor (commonly
`<html>`), which you control from JavaScript. Use this when users must be able to
choose a theme independent of their system setting. The `:where(...)` keeps the
selector's specificity at zero so it does not fight your other styles.

## Structuring the tokens

Define semantic tokens once, then override them in the dark scope. Components use
the semantic names and never branch:

```css
@theme {
  --color-surface: white;
  --color-foreground: oklch(0.2 0 0);
}

.dark {
  --color-surface: oklch(0.2 0 0);
  --color-foreground: oklch(0.95 0 0);
}
```

A component written as `bg-surface text-foreground` is now correct in both modes
with no `dark:` utilities at all, because the token values changed underneath it.
This scales far better than sprinkling `dark:` variants across every element:
those variants are easy to forget on one element (producing a half-dark
component), and they double the class list. Reserve explicit `dark:` utilities
for the occasional element that needs a bespoke dark treatment beyond the token
swap. See `references/design-systems.md` and
`references/theme-and-design-tokens.md`.

Re-verify contrast in the dark palette. A foreground and background pair that
passes in light mode can fail in dark mode (see `references/accessibility.md`).

## Persistence

For a user-chosen theme, persist the choice (commonly `localStorage`, or a cookie
when the server must know it for SSR) and reapply it on load by toggling the class
on `<html>`. Offer three states where it matters: light, dark, and follow-system;
the follow-system option reads `prefers-color-scheme` and updates if the system
changes. A cookie is preferable to `localStorage` when you want the server to
render the correct theme on the first response (see the flash section).

## The SSR flash problem

With a class strategy, the server does not know the user's stored preference
unless you tell it, so the first paint can be light and then snap to dark once
client JavaScript runs. This flash of the wrong theme is jarring. Two fixes:

- Cookie plus server render. Store the preference in a cookie, read it on the
  server, and render the `.dark` class (or a `data-theme` attribute) on `<html>`
  in the initial HTML. The correct theme paints immediately, no flash. This is the
  most robust option for server-rendered frameworks (SvelteKit, Next.js, Nuxt,
  Astro, Laravel, Rails).
- Inline pre-paint script. Emit a tiny synchronous script in the document head
  that reads the stored preference and sets the class before the body renders.
  This runs before first paint and avoids the flash without a cookie, at the cost
  of a small blocking script and a reliance on client storage. Suitable for static
  or client-rendered apps.

Both work; choose the cookie approach when the server already renders HTML, and
the inline-script approach for purely static or SPA deployments. Avoid setting the
theme only in a mounted or effect callback, because that runs after paint and is
exactly what causes the flash.

## Multiple themes

Dark mode is the two-theme case of a general pattern. For more themes (brand
themes, high-contrast, per-tenant), use a `data-theme` attribute instead of a
single boolean class and override the semantic tokens per value:

```css
[data-theme="dark"] { --color-surface: oklch(0.2 0 0); /* ... */ }
[data-theme="midnight"] { --color-surface: oklch(0.15 0.03 265); /* ... */ }
```

Set `data-theme` on the root, using the same persistence and flash-prevention
techniques. This unifies dark mode, multi-brand, and white-label under one
mechanism (see `references/design-systems.md`), which is why investing in the
semantic token layer pays off once a second theme appears.

## What to check in a review

- Is the strategy appropriate: preference-based when no toggle is needed,
  class/`data-theme` when users choose?
- Is dark mode driven by a semantic token swap, or by `dark:` variants scattered
  on every element (easy to miss one)?
- Does contrast hold in the dark palette, not just light?
- Is a user choice persisted and reapplied, with a follow-system option where it
  matters?
- Is the first paint flash-free (cookie plus server render, or a pre-paint inline
  script), rather than set in a post-paint effect?
- For more than two themes, is a `data-theme` attribute used with per-theme token
  overrides?
</content>

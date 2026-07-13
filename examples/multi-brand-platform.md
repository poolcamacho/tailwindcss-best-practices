# Example: Multi-brand Platform

**Profile.** One codebase, several owned brands sharing a component set (for
example a group of related products or regional brands). Each brand has its own
colors, and sometimes its own radius and typography, but the same components and
behavior.

**Recommended approach.** A three-layer token architecture (primitives, semantic,
brand overrides), with brands expressed as `data-brand` overrides of the semantic
layer. Components reference only semantic tokens, so they never know which brand
they render. Version the token contract because multiple teams depend on it.

## Structure

```
platform/
├── styles/
│   ├── tokens.css         # primitives + default semantic tokens
│   ├── brands.css         # per-brand semantic overrides
│   └── app.css            # @import "tailwindcss"; @import "./tokens.css"; ...
├── packages/
│   └── ui/                # shared components (semantic tokens only)
└── apps/                  # brand-specific apps or routes
```

## Token layers

```css
/* tokens.css */
@theme {
  /* primitives */
  --color-blue-600: oklch(0.55 0.19 255);
  --color-emerald-600: oklch(0.6 0.15 160);

  /* default (brand A) semantic tokens */
  --color-primary: var(--color-blue-600);
  --color-primary-foreground: white;
  --radius-card: 0.75rem;
}
```

```css
/* brands.css */
[data-brand="acme"] {
  --color-primary: var(--color-emerald-600);
  --radius-card: 0.25rem;
}
```

Set `data-brand="acme"` on the root element and the entire tree re-themes.
Components stay untouched:

```html
<button class="rounded-card bg-primary px-4 py-2 text-primary-foreground">
  Continue
</button>
```

See `../references/design-systems.md`.

## Rules that keep it maintainable

- Components reference semantic tokens only. A primitive color utility in a shared
  component is a bug (it will not re-theme). See `../references/anti-patterns.md`
  (theme inconsistencies).
- If a brand needs a color the primitives lack, add it as a primitive, then point
  the brand's semantic token at it. Do not hardcode it in the brand override.
- Version the token set. Renames get a deprecation alias for a release, not a hard
  cut, so consuming apps migrate on their own schedule.

## Why this shape

- Confining brand differences to the semantic layer means one component set serves
  every brand with zero per-brand component code.
- Versioning the contract lets multiple teams share tokens without surprise
  breakage.

## Score anchor

A clean version deserves 9 out of 10, provided components never reference
primitives directly and the token contract is versioned.
</content>

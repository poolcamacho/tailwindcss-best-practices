# Example: Design System

**Profile.** A first-class design system owned by a platform or design-engineering
team and consumed across many products and teams. The tokens are a versioned
contract, and the system includes documentation and a component gallery.

**Recommended approach.** The full token architecture (primitives, semantic,
optional component-scoped), a documented naming convention, versioning of the
token contract, theming as first-class (light, dark, and brand or high-contrast
themes via `data-theme`), and a living gallery that renders every component in
every theme so regressions are visible.

## Structure

```
design-system/
├── tokens/
│   ├── primitives.css     # raw palette and scales
│   ├── semantic.css       # role tokens referencing primitives
│   └── themes.css         # [data-theme=...] overrides (dark, high-contrast, brands)
├── components/            # primitives and composites (semantic tokens only)
├── docs/                  # token reference, usage rules, ADRs
└── gallery/               # renders each component in each theme
```

## Token layers

```css
/* primitives.css */
@theme {
  --color-slate-50: oklch(0.98 0 0);
  --color-slate-900: oklch(0.21 0.02 260);
  --color-blue-600: oklch(0.55 0.19 255);
  --spacing: 0.25rem;
}
```

```css
/* semantic.css: what components use */
@theme {
  --color-surface: var(--color-slate-50);
  --color-foreground: var(--color-slate-900);
  --color-primary: var(--color-blue-600);
  --color-primary-foreground: white;
  --color-ring: var(--color-blue-600);
}
```

```css
/* themes.css */
[data-theme="dark"] {
  --color-surface: var(--color-slate-900);
  --color-foreground: var(--color-slate-50);
}
[data-theme="hc"] {
  --color-foreground: black;
  --color-surface: white;
  --color-ring: black;
}
```

Foregrounds are paired with backgrounds so contrast is structural, verified once
per theme (see `../references/accessibility.md` and
`../references/design-systems.md`).

## The token contract

- Document each semantic token: its meaning and when to use it.
- Version the token set (semver on the package, a changelog). Additive changes are
  low-risk; renames get a deprecation alias for a release; value changes are
  announced because they are visible everywhere at once.
- Enforce the rule that components reference semantic tokens only, never
  primitives.

## The gallery

A living gallery (Storybook or equivalent) that renders each component in each
theme is worth the investment at this scale: it turns a token or component
regression into a visible diff instead of a production surprise. For a small team
this would be over-engineering, but a shared design system is exactly where it
pays off.

## Why this shape

- A versioned, documented token contract lets many teams depend on the system
  safely.
- Theming through `data-theme` unifies dark mode, high-contrast, and brands under
  one mechanism.
- The gallery makes consistency and accessibility enforceable, not aspirational.

## Score anchor

A clean version deserves 9 to 10 out of 10 when the token contract is documented
and versioned, themes are contrast-verified, and the gallery covers each component
in each theme.
</content>

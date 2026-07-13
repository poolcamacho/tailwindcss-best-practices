# Example: SaaS Application

**Profile.** A single-brand product app with an authenticated dashboard, a
marketing surface, light and dark modes, and one team. Shipping fast, one brand,
uncertain future component count.

**Recommended approach.** Tokens in `@theme` with a small semantic layer (so dark
mode is a token swap, not scattered `dark:` variants). Components as the reuse
unit. No plugins beyond a genuine need. Do not build multi-brand machinery yet.

## Structure (framework-agnostic)

```
app/
├── styles/
│   └── app.css            # @import "tailwindcss"; @theme; @custom-variant dark
├── components/
│   ├── ui/                # Button, Input, Card, Dialog (primitives)
│   └── app/               # AppShell, Sidebar, Nav (composed)
├── features/
│   ├── billing/           # feature-owned components
│   └── settings/
└── routes-or-pages/       # framework routing
```

## Entry CSS

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));

@theme {
  /* primitives */
  --color-blue-600: oklch(0.55 0.19 255);
  --color-slate-900: oklch(0.21 0.02 260);

  /* semantic (light defaults) */
  --color-surface: white;
  --color-foreground: var(--color-slate-900);
  --color-primary: var(--color-blue-600);
  --color-primary-foreground: white;
  --color-border: oklch(0.92 0.01 260);

  --radius-card: 0.75rem;
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
}

.dark {
  --color-surface: oklch(0.19 0.02 260);
  --color-foreground: oklch(0.96 0 0);
  --color-border: oklch(0.32 0.02 260);
}
```

## Component composition

```html
<!-- Button reads semantic tokens, so it is correct in both themes -->
<button
  class="inline-flex items-center gap-2 rounded-card bg-primary
         px-4 py-2 text-primary-foreground
         focus-visible:outline-2 focus-visible:outline-offset-2
         focus-visible:outline-primary
         motion-safe:transition-colors">
  Save changes
</button>
```

## Why this shape

- Semantic tokens mean `bg-surface text-foreground` components work in light and
  dark with no per-element `dark:` variants (see `../references/dark-mode.md`).
- Primitives vs semantics keeps a future rebrand to one edit (see
  `../references/theme-and-design-tokens.md`).
- Components carry behavior and accessibility; no `.btn` class layer (see
  `../references/component-architecture.md`).

## Score anchor

A clean version of this deserves 8 out of 10. It does not need multi-brand tokens
or a component gallery at this size; do not dock it for their absence.
</content>

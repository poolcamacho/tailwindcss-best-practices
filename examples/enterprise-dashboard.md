# Example: Enterprise Dashboard

**Profile.** Data-dense internal or B2B dashboard: tables, charts, filters,
resizable panels, many widgets. Multiple teams, long lifespan, accessibility and
density matter.

**Recommended approach.** A disciplined semantic token system, container queries
for widgets (they live in variable-width slots), a named z-index scale for
overlays and popovers, and strong focus and contrast discipline. Documentation
weight is higher here because several teams share the system.

## Structure

```
app/
├── styles/
│   └── app.css            # tokens, semantic layer, z-index scale, container sizes
├── components/
│   ├── ui/                # primitives (Button, Menu, Popover, Table)
│   └── widgets/           # dashboard widgets (container-query aware)
└── features/              # per-domain areas
```

## Container-query widgets

A widget appears in a wide main column and a narrow side rail. It should respond
to its own width, not the viewport:

```html
<section class="@container rounded-card border border-border bg-surface p-4">
  <div class="grid grid-cols-1 gap-4 @md:grid-cols-2 @xl:grid-cols-3">
    <!-- metric tiles -->
  </div>
</section>
```

See `../references/responsive-and-container-queries.md`.

## Named z-index scale

```css
@theme {
  --z-base: 0;
  --z-sticky: 100;
  --z-dropdown: 200;
  --z-overlay: 300;
  --z-toast: 400;
}
```

Use `z-[var(--z-dropdown)]` (or a small custom utility) so a new popover slots
into the right layer instead of escalating to `z-[9999]`. See
`../references/layout.md`.

## Density and accessibility

- Pair every semantic background with a verified foreground so dense tables stay
  legible in both themes (see `../references/accessibility.md`).
- Use `focus-visible:` rings on every interactive cell and control; keyboard
  navigation of tables and menus is a hard requirement here.

## Why this shape

- Container queries keep widgets correct in any slot, which viewport breakpoints
  cannot express.
- A named z-index scale prevents the stacking arms race that data-dense UIs invite.
- The semantic layer plus documentation lets multiple teams stay consistent.

## Score anchor

A clean version deserves 8 to 9 out of 10, higher if the token contract is
versioned and a component gallery renders each widget in each theme.
</content>

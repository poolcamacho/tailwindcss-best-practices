# Responsive Design and Container Queries

Tailwind offers two axes of responsiveness: viewport breakpoints (respond to the
window) and container queries (respond to a parent's width). Using the right one
for each situation is what keeps reusable components from breaking in unexpected
places. Confirm current utility names and the container-query syntax against the
official docs (see `official-sources.md`).

## Mobile-first breakpoints

Tailwind's responsive variants are mobile-first. An unprefixed utility applies at
all sizes; a prefixed one (`md:`, `lg:`) applies at that breakpoint and up. Write
the base (smallest) case first, then layer larger-screen overrides:

```html
<div class="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3">...</div>
```

Why mobile-first: the smallest layout is the fallback everywhere, and each
breakpoint adds capability as space allows. Writing desktop-first (overriding
downward) inverts the mental model and produces more, and more fragile,
overrides.

Breakpoints are tokens (`--breakpoint-*`), so keep the set small and intentional.
A handful of well-chosen breakpoints is easier to reason about than many custom
ones. Add a custom breakpoint only for a real, recurring layout need.

## Consistency across similar components

A frequent review finding is inconsistent responsive behavior: one card grid
switches to two columns at `md`, a sibling grid at `lg`, a third uses arbitrary
values. Pick conventions for common patterns (when grids reflow, how the app
shell collapses its sidebar) and apply them uniformly. Inconsistent breakpoints
make a UI feel unaligned as the viewport changes, even when each component is
individually reasonable. See `references/anti-patterns.md` (inconsistent
responsive behavior).

## Container queries

Container queries (`@container`, built into the v4 line with no plugin) let an
element respond to the width of a marked ancestor rather than the viewport:

```html
<div class="@container">
  <div class="grid grid-cols-1 @md:grid-cols-2 @lg:grid-cols-3">...</div>
</div>
```

Mark a container, then use container variants (`@sm:`, `@md:`, `@lg:`, sized by
`--container-*` tokens) on descendants.

### When container queries fit better than breakpoints

- Reusable components that appear in different-width slots. A card in a wide main
  column and the same card in a narrow sidebar should adapt to their own width,
  not the viewport. Viewport breakpoints cannot express "two columns when I have
  room", only "two columns when the window is wide", which is wrong in the
  sidebar.
- Design-system components shipped to unknown layouts, where you cannot predict
  the surrounding page.
- Dashboard widgets and any drag-resizable or slot-based UI.

### When viewport breakpoints are still the right tool

- Page-level layout that genuinely depends on the device and window: the overall
  shell, whether the primary navigation is a sidebar or a bottom bar, global
  reading measure.
- Anything keyed to the viewport itself, such as a full-height hero.

The two compose: a viewport breakpoint can set the page skeleton while container
queries handle the components inside each region. Do not treat container queries
as a wholesale replacement; they are the better default for component-internal
responsiveness and a poor fit for device-level decisions.

The tradeoff: a container query needs a marked container ancestor, which is a
small amount of extra structure, and deeply nested containers can get hard to
trace. Mark containers at meaningful layout boundaries, not on every element.

## Other responsive-adjacent variants

Tailwind also exposes variants for user and device conditions that belong in the
responsive conversation:

- `motion-reduce` and `motion-safe` for reduced-motion preferences (see
  `references/accessibility.md`).
- `dark` for color scheme (see `references/dark-mode.md`).
- `print` for print styles.
- Orientation and other media variants where the docs support them.

Use these to adapt to the user's context rather than assuming a single
environment.

## What to check in a review

- Is the codebase consistently mobile-first, or are there desktop-first override
  chains?
- Are breakpoints few, tokenized, and used consistently across similar
  components?
- Do reusable components that appear in multiple widths use container queries, or
  do they break in narrow slots because they key off the viewport?
- Are container markers placed at meaningful boundaries, not sprinkled
  everywhere?
- Are motion, color-scheme, and print variants used where the context warrants?
</content>

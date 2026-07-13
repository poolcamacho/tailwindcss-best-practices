# Example: Component Library

**Profile.** A reusable component package (`ui`) consumed by several apps, possibly
across frameworks or at least across teams. Ships components that must look correct
in unknown surrounding layouts and unknown themes.

**Recommended approach.** Components reference semantic tokens they do not define,
so the consuming app supplies the theme. Use container queries so components adapt
to their slot rather than assuming a viewport. Accept an overriding `class` and
merge it correctly. Keep the package framework-neutral where possible, isolating
framework glue at the edges.

## Structure

```
packages/ui/
├── src/
│   ├── styles/
│   │   └── tokens.css     # semantic token names the library expects (with safe defaults)
│   ├── Button.tsx
│   ├── Card.tsx
│   └── Menu.tsx
└── package.json
```

## Components consume tokens they do not own

The library declares the semantic tokens it depends on with safe defaults, and the
consuming app overrides them:

```css
/* packages/ui tokens.css: defaults the app can override */
@theme {
  --color-primary: oklch(0.55 0.19 255);
  --color-primary-foreground: white;
  --radius-card: 0.5rem;
}
```

```tsx
// Button accepts and merges an overriding class (tailwind-merge via cn)
export function Button({ class: cls, ...props }) {
  return (
    <button
      class={cn(
        "inline-flex items-center gap-2 rounded-card bg-primary px-4 py-2",
        "text-primary-foreground focus-visible:outline-2 focus-visible:outline-offset-2",
        cls
      )}
      {...props}
    />
  );
}
```

`cn` (clsx plus `tailwind-merge`) ensures a consumer's `px-6` overrides the base
`px-4` rather than both landing in the class list. See
`../references/component-architecture.md`.

## Container queries for slot-agnostic components

The library cannot know the width of the slot it renders into, so components that
reflow should use container queries, not viewport breakpoints. See
`../references/responsive-and-container-queries.md`.

## Content detection in consumers

Each consuming app must scan the library's source so its utilities are generated.
The app adds `@source "../node_modules/@org/ui/src";` (or the workspace path) to
its entry CSS. See `../references/installation-and-build.md`.

## Framework neutrality

Keep the token layer and utility usage framework-neutral. Isolate framework-specific
pieces (the `cn` helper, an image wrapper) so the same design intent can port. See
`../references/anti-patterns.md` (framework-specific assumptions).

## Why this shape

- Consuming apps own the theme, so one library serves many brands.
- Class merging makes components genuinely extensible without specificity fights.
- Container queries let components behave correctly in any layout.

## Score anchor

A clean version deserves 8 to 9 out of 10, higher if it documents the token
contract it expects and renders each component in a gallery across themes.
</content>

# Example: White-label Application

**Profile.** One application served to many tenants, each with its own brand set
at run time from tenant configuration (colors, logo, radius). Unlike the
multi-brand platform, the brands are not known at build time.

**Recommended approach.** The same three-layer token architecture, but the brand
values are injected at run time as CSS custom properties on the root element,
sourced from tenant config. Curate and validate what tenants can set so they
cannot produce inaccessible UI. Prevent a first-paint flash by rendering the
tenant tokens server-side.

## Structure

```
app/
├── styles/
│   └── app.css            # primitives + default semantic tokens
├── server/
│   └── theme.ts           # resolve tenant config -> curated token values
└── components/            # semantic tokens only
```

## Run-time theming (flash-free)

Resolve the tenant's curated tokens on the server and emit them as inline custom
properties on the root of the initial HTML, so the correct brand paints on first
render:

```html
<!-- server-rendered root -->
<html style="--color-primary: oklch(0.55 0.19 255); --color-primary-foreground: white; --radius-card: 0.5rem;">
  <!-- components read var(--color-primary) via bg-primary, etc. -->
</html>
```

Because semantic tokens are plain custom properties, the components are unchanged;
only the values differ per tenant. See `../references/design-systems.md` and
`../references/dark-mode.md` for the same flash-prevention technique.

## Curate and validate the tenant surface

- Expose a small, safe set of tokens (brand color, foreground, radius, logo), not
  the full primitive palette. This prevents a tenant from breaking layout or
  legibility.
- Validate tenant colors for contrast against their paired foreground where you
  can, and fall back to a safe default if a value fails. Accessibility must not be
  a tenant's mistake to make. See `../references/accessibility.md`.
- Derive hovers and subtle states from the tenant's base color with `color-mix()`
  so tenants supply one color, not a whole scale.

## Why this shape

- Run-time custom properties make per-tenant branding a data problem, not a build
  problem.
- Server-rendering the tokens avoids the flash of the default brand.
- A curated, validated surface keeps flexibility from becoming inaccessibility.

## Score anchor

A clean version deserves 9 out of 10, provided first paint is flash-free and the
tenant token surface is curated and contrast-validated.
</content>

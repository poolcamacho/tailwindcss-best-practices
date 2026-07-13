# Design Systems

How to turn a Tailwind setup into a design system that scales across components,
teams, brands, and tenants. The core idea is a disciplined token architecture:
components speak in semantic names, and the mapping from semantic names to
concrete values is where brands, themes, and versions live. Confirm token
namespace behavior against the official docs (see `official-sources.md`).

## Token layers

A durable design system separates tokens into layers:

1. Primitive tokens (the raw palette and scales): `--color-blue-500`,
   `--color-slate-900`, the spacing base, the radius and shadow steps. These are
   physical facts about your palette and rarely change.
2. Semantic tokens (roles): `--color-surface`, `--color-foreground`,
   `--color-primary`, `--color-primary-foreground`, `--color-border`,
   `--color-muted`, `--color-danger`. These reference primitives and express
   intent. Components use only these.
3. Component-scoped tokens (optional): where a component needs its own knob, a
   token scoped to that component that defaults to a semantic value. Use sparingly;
   most components should read semantic tokens directly.

Why the layers matter: components that reference semantic tokens are re-themed by
changing what the semantic tokens point to, with zero component edits. This is
what makes dark mode, multi-brand, and white-label tractable. The cost is one
layer of indirection, so introduce the semantic layer when a second theme or
brand is realistically coming, not preemptively for a single-brand, single-theme
product.

## Semantic color naming

Name by role and pair foregrounds with backgrounds so contrast is guaranteed by
construction. A common, self-documenting convention:

- `surface` and `foreground` for the base page.
- `primary` and `primary-foreground`, `secondary` and `secondary-foreground` for
  actions.
- `muted` and `muted-foreground` for de-emphasized regions.
- `border`, `input`, `ring` for structure and focus.
- `success`, `warning`, `danger` (each with a `-foreground`) for status.

Because each background has a designated foreground, components pick a matched
pair (`bg-primary text-primary-foreground`) and stay legible across themes. This
directly supports the contrast requirements in `references/accessibility.md`.

## Naming conventions

Consistency in token names is what lets a large team use the system without a
lookup table. Decide and document:

- Casing and separators for token names (for example
  `--color-primary-foreground`).
- The primitive-vs-semantic boundary, so no one references a primitive color from
  a component.
- Utility naming that follows from tokens (`bg-primary`, `text-foreground`),
  which happens for free when tokens use the documented namespaces.

Inconsistent naming (`--color-brandPrimary` next to `--color-brand-primary`) is a
small friction on every use and signals the absence of a convention, which
invites more drift. See `references/anti-patterns.md` (naming inconsistencies).

## Versioning the token contract

Once more than one app or team consumes the tokens, the token set is a contract.
Treat changes to it deliberately:

- Additive changes (new tokens) are low-risk.
- Renames and removals are breaking; provide a deprecation path (keep the old
  token as an alias for a release) rather than a hard cut.
- Value changes (shifting a brand color) are visible everywhere at once, which is
  the point, but they should be a reviewed, announced event.

Version the token file (semver on the package, or a changelog) so consumers can
adopt changes on their own schedule. In a monorepo, the shared token CSS is that
contract; see `references/installation-and-build.md`.

## Documentation

A design system that lives only in code is folklore. Document, proportionate to
the team:

- The token reference: what each semantic token means and when to use it.
- The component inventory: what exists, its variants, and its accessibility
  contract.
- The rules: semantic over primitive, when to add a token vs an arbitrary value,
  and the theming mechanism.

For larger teams, a living component gallery (Storybook or an equivalent) that
renders each component in each theme is worth the investment, because it makes
regressions visible. For a small team, a single markdown page can be enough. Match
the documentation weight to the number of people who must agree.

## Multi-brand

Multiple brands sharing one component set is a semantic-token override problem:

```css
@theme {
  /* primitives + default (brand A) semantic tokens */
  --color-primary: var(--color-blue-600);
}

[data-brand="acme"] {
  --color-primary: var(--color-emerald-600);
  --color-primary-foreground: white;
}
```

Set `data-brand` on a root element and the whole tree re-themes. Components never
change. Keep brand overrides to the semantic layer; if a brand needs different
primitives, add them as primitives and point the brand's semantic tokens at them.

## White-label

White-label goes one step further: the brand values come from tenant
configuration, possibly at run time. Because semantic tokens are CSS custom
properties, a server can render them into a root style, or the client can set
them from an API response:

- Server-side: emit the tenant's token values as inline custom properties on the
  root element during SSR, so the correct brand paints on first render with no
  flash.
- Client-side: set the custom properties from configuration after load
  (acceptable when a brief default-then-brand transition is tolerable).

Constrain what tenants can set. Expose a curated set of semantic tokens (brand
color, logo, radius), not the full primitive palette, so tenant themes cannot
produce inaccessible or broken UI. Validate tenant colors for contrast where you
can. This keeps a white-label product both flexible and safe. See
`references/dark-mode.md` for the same flash-prevention technique applied to
themes.

## What to check in a review

- Is there a primitive-vs-semantic token separation, and do components reference
  semantic tokens?
- Are foregrounds paired with backgrounds so contrast is structural?
- Are token names consistent and documented?
- For multi-consumer systems, is the token set versioned and changed
  deliberately?
- For multi-brand or white-label, are overrides confined to the semantic layer,
  is the tenant surface curated, and is first-paint theming flash-free?
- Does the system's documentation match the team size, or does the system exist
  only in code?
</content>

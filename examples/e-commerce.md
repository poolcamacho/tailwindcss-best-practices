# Example: E-commerce Storefront

**Profile.** Product listings, product detail, cart, and checkout. Conversion and
Core Web Vitals are business-critical. Many product cards, media-heavy, often
seasonal theming.

**Recommended approach.** Tokens with a semantic layer (seasonal or promotional
themes are a token swap), container queries for product cards (they appear in
grids, carousels, and recommendation rails of different widths), rigorous image
handling for LCP and CLS, and accessible, keyboard-operable controls for cart and
checkout.

## Structure

```
store/
├── styles/
│   └── app.css            # tokens, semantic layer, optional seasonal themes
├── components/
│   ├── ui/                # Button, Price, Badge, QuantityStepper
│   └── product/           # ProductCard, Gallery, AddToCart
└── features/
    ├── cart/
    └── checkout/
```

## Product card with container queries

The same `ProductCard` sits in a 4-column grid, a narrow rail, and a wide featured
slot. Container queries keep it correct everywhere:

```html
<article class="@container rounded-card border border-border bg-surface">
  <img class="aspect-square w-full object-cover" src="..." alt="..." />
  <div class="p-3 @sm:p-4">
    <h3 class="text-sm @sm:text-base font-medium text-foreground">Product</h3>
    <p class="text-primary">$49</p>
  </div>
</article>
```

`aspect-square` reserves image space to prevent layout shift (a CLS factor). See
`../references/responsive-and-container-queries.md` and `../references/layout.md`.

## Seasonal theming

```css
[data-theme="sale"] {
  --color-primary: var(--color-red-600);
  --color-primary-foreground: white;
}
```

Set `data-theme="sale"` on the root during a promotion and the whole store
re-accents with no component edits. See `../references/design-systems.md`.

## Conversion-critical performance and accessibility

- Optimize product imagery (responsive `srcset`, modern formats, lazy-load
  offscreen) since images dominate LCP here (see `../references/performance.md`).
- Cart and checkout controls must be real semantic buttons and inputs with visible
  `focus-visible:` focus and labels; a broken keyboard flow loses sales and
  excludes users (see `../references/accessibility.md`).

## Why this shape

- Container queries let one card component serve every merchandising slot.
- Semantic tokens make seasonal campaigns a configuration change.
- Image and focus discipline protects both conversion and accessibility.

## Score anchor

A clean version deserves 8 to 9 out of 10, weighted toward measured Core Web
Vitals and an accessible checkout.
</content>

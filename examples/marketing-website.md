# Example: Marketing Website

**Profile.** Mostly static content-driven pages: landing, pricing, blog, docs.
SEO and first-paint speed matter most. Few interactive components, often built
with Astro, Next, Nuxt, or a static generator.

**Recommended approach.** Keep it simple. Tokens for the brand, utilities in
markup, viewport breakpoints (page-level layout genuinely depends on the device),
and careful font and image handling because performance is the product here. A
semantic layer is optional if there is no dark mode; add it only if a toggle is
planned.

## Structure

```
site/
├── styles/
│   └── app.css            # @import "tailwindcss"; @theme (brand tokens)
├── components/            # Hero, PricingTable, Nav, Footer
└── content/               # markdown blog and docs
```

## Entry CSS

```css
@import "tailwindcss";

@theme {
  --color-brand-600: oklch(0.55 0.2 265);
  --color-ink: oklch(0.2 0.01 260);
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
  --container-prose: 42rem;
}
```

## Long-form content

For author-controlled HTML (markdown blog, docs), consider the official typography
plugin (`@tailwindcss/typography`, the `prose` classes). It is an opt-in
dependency justified here because you render content you did not hand-write:

```html
<article class="prose mx-auto max-w-prose">
  <!-- rendered markdown -->
</article>
```

Do not add it for app chrome; it earns its place only for long-form content. See
`../references/component-architecture.md`.

## Performance focus

- Fonts are usually the largest render-blocking asset. Self-host, subset, limit
  weights, and load non-blocking (see `../references/performance.md`).
- Reserve image space with `aspect-*` to avoid layout shift on hero and card
  images (see `../references/layout.md`).
- The generated CSS is small by default because utilities are shared; keep the
  hand-written layer minimal so the render-blocking CSS stays lean.

## Why this shape

- Viewport breakpoints fit page-level layout that really does depend on the device.
- Minimal custom CSS plus shared utilities keeps first paint fast.
- The typography plugin is the rare justified dependency, scoped to content.

## Score anchor

A clean version deserves 8 out of 10. Simplicity is correct here; a heavy token
system or container queries would be over-engineering for mostly static pages.
</content>

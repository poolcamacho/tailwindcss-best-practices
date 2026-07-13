# Installation and Build

How to install and wire up Tailwind CSS on the v4 line, how to choose a build
integration, and how the pieces fit together in single apps and monorepos. The
goal is a setup that is fast, boring, and hard to misconfigure. Confirm the
current package names and steps against the official docs before you rely on
them (see `official-sources.md`).

## The entry CSS

On the v4 line, the entry stylesheet imports Tailwind once:

```css
/* app.css */
@import "tailwindcss";
```

This single import replaces the three v3 directives (`@tailwind base;`,
`@tailwind components;`, `@tailwind utilities;`), which are removed in the v4
line. If you see those directives in a project that also uses the v4 packages,
that is a migration artifact to fix.

Design tokens and customizations live in this same file via `@theme`,
`@custom-variant`, `@utility`, and `@source`. The CSS file, not a JavaScript
config, is the default home for configuration. See
`references/theme-and-design-tokens.md`.

## Choosing a build integration

There are three first-party integrations. Choose by the build you already have,
not by preference in the abstract.

### Vite plugin: `@tailwindcss/vite`

Use this when the project uses Vite (which covers most modern SvelteKit, React,
Vue, Nuxt, Astro, and SolidStart setups). It is the fastest path and integrates
with Vite's dev server and HMR directly.

```js
// vite.config.js
import { defineConfig } from "vite";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss()],
});
```

Then import the entry CSS from your app. Why prefer it: it avoids a separate
PostCSS pass, and it wires content detection and rebuilds into the bundler you
already run. When not: if your stack does not use Vite, or a platform mandates a
PostCSS pipeline.

### PostCSS plugin: `@tailwindcss/postcss`

Use this when the toolchain is PostCSS-based and not Vite (some Webpack, some
Rails and Laravel asset pipelines, some older or custom setups).

```js
// postcss.config.js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

Why: it fits existing PostCSS pipelines with minimal disruption. When not: if
Vite is present, the Vite plugin is simpler and faster.

### Standalone CLI: `@tailwindcss/cli`

Use this when there is no JavaScript bundler at all, or you want to generate CSS
as a build step outside a bundler (for example a server-rendered app whose asset
pipeline is not JS-based, or a quick prototype).

```bash
npx @tailwindcss/cli -i ./src/app.css -o ./dist/app.css --watch
```

Why: zero bundler dependency. When not: if you already run Vite or PostCSS, one
of those is a better fit than a second parallel build.

## Content detection

On the v4 line, content detection is automatic in the common case: the engine
scans your project for class usage without an explicit `content` array. This
removes a frequent source of v3 misconfiguration (utilities silently missing
because a path was not listed).

Use `@source` in the entry CSS when detection needs help:

- Add a path that automatic detection does not reach (for example a sibling
  package in a monorepo, or a directory outside the default roots):

  ```css
  @source "../packages/ui/src";
  ```

- Exclude a path that should not be scanned (for example generated files or a
  large vendored directory):

  ```css
  @source not "../legacy/vendor";
  ```

Detection reads class strings as they literally appear in files. Classes
assembled by string concatenation at run time are not visible to it. That is a
performance-and-correctness pitfall covered in `references/performance.md`; the
short rule is to keep full class names present as literal text.

## Framework integration notes (brief)

The core setup is the same everywhere: install the packages, add the integration,
import the entry CSS. Framework-specific details are minor and should not drive
architecture. Confirm current steps in each framework's and Tailwind's docs.

- SvelteKit, Nuxt, Astro, SolidStart, React with Vite, Vue with Vite: use
  `@tailwindcss/vite`, and import the entry CSS in the root layout or entry
  module.
- Next.js: follow the current official guide for the App Router; it typically
  uses the PostCSS integration, with the entry CSS imported in the root layout.
- Angular: integrate through the CLI's styles pipeline per the current guide.
- Laravel and Rails: use the Vite plugin if the project uses Vite (Laravel's
  default), or the PostCSS plugin or CLI for a non-Vite asset pipeline.

In component-based frameworks, the component is your primary reuse unit for
repeated patterns, which shapes when to reach for `@apply` or custom utilities.
See `references/component-architecture.md`.

## Monorepos

A shared UI package consumed by several apps is the common monorepo shape. The
considerations:

- Token source of truth. Define tokens once in a shared CSS file (an `@theme`
  block, or a themable set of CSS variables) and import it into each app's entry
  CSS. This keeps brand and scale decisions in one place. See
  `references/design-systems.md`.
- Content detection across packages. Each app must scan the shared package's
  source so its utilities are generated. Add an `@source` pointing at the shared
  package's source directory in each consuming app's entry CSS.
- Build ownership. Decide whether each app builds its own CSS (simplest, some
  duplication) or the shared package ships prebuilt CSS (more coordination, less
  duplication). For most teams, per-app builds with shared tokens and shared
  source scanning are simpler and fast enough on the Oxide engine. Measure before
  optimizing (see `references/performance.md`).
- Versioning the shared tokens. Treat the token file as a versioned contract, so
  a token change is a deliberate, reviewable event rather than a surprise across
  apps. See `references/design-systems.md`.

## What to check in a review

- Entry CSS uses `@import "tailwindcss";` and not the removed `@tailwind`
  directives.
- Exactly one build integration is wired (Vite plugin, PostCSS, or CLI), matched
  to the stack, not two competing ones.
- Any `@config` pointer is intentional (a deliberate back-compat bridge), not an
  accidental leftover that duplicates tokens now living in `@theme`.
- `@source` rules exist where detection needs them (monorepo packages, unusual
  paths) and nowhere gratuitous.
- No run-time string-built class names that detection cannot see.
</content>

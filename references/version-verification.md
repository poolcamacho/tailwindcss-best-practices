# Version Verification

This file records the version facts this skill was built against, and the rule
for re-verifying them at run time.

## Verification record

- Verification date: 2026-07-13.
- Method: official documentation and release notes, accessed via the web.
- Pinned latest stable Tailwind CSS: v4.3.1 (published June 2026).
- Line status: the v4 line has been generally available and production-ready
  since early 2025. It is the current stable major.

The exact pinned version above is recorded here on purpose. In prose elsewhere in
this skill, refer to "the current stable Tailwind CSS (v4 line)" rather than a
hardcoded number, so the guidance does not go stale between releases.

## Feature stability classification

As of the verification date, the following are stable in the v4 line and safe to
recommend by default:

- CSS-first entry point: `@import "tailwindcss";`.
- `@theme { ... }` for design tokens, exposed as CSS custom properties that also
  generate utilities.
- Build integrations: `@tailwindcss/vite`, `@tailwindcss/postcss`, and the
  standalone CLI `@tailwindcss/cli`.
- Automatic content detection, with `@source` to add or exclude paths.
- The Oxide engine and modern-CSS foundations: cascade layers, `@property`,
  `color-mix()`, an `oklch()` default color palette.
- Built-in container queries (`@container`) with no plugin.
- Dark mode via `prefers-color-scheme` by default, and a class or selector
  strategy via `@custom-variant dark (&:where(.dark, .dark *));`.
- `@utility` for custom utilities and `@custom-variant` for custom variants.

Back-compat (supported, but not the default for new work):

- JavaScript configuration through `@config "./tailwind.config.js";`. Prefer
  CSS-first `@theme` for new projects, and treat a JS-config-only v4 setup as a
  migration candidate rather than a defect.

Deprecated or removed (flag on sight):

- The `@tailwind base;`, `@tailwind components;`, and `@tailwind utilities;`
  directives are removed in the v4 line. Their presence indicates a v3-era
  setup.
- The JS-config-first workflow as the default authoring model.
- Some utilities were renamed or removed, and some default values changed
  between v3 and v4. Do not invent specifics. Direct readers to the official
  upgrade guide for the authoritative list.

## Migration tooling

- `npx @tailwindcss/upgrade` performs most of a v3 to v4 migration
  automatically, including entry-file directives, config translation, and many
  class renames. Always review its diff and test before shipping.
- Upgrade guide: https://tailwindcss.com/docs/upgrade-guide.

## Run-time re-verification rule

Version numbers and feature stability change. Before relying on the facts above:

1. Re-verify the latest stable version and feature stability against the
   official documentation and release notes (see `official-sources.md`).
2. Record the date and method of that verification in the review output
   (sections 14 and 15 of the report format).
3. If documentation access is unavailable at run time, state this explicitly,
   use the pinned facts above as a labeled fallback, and do NOT claim you
   verified against current-year documentation when you did not. An honest "I
   could not reach the docs, so this reflects the state as of 2026-07-13" is
   correct; a false claim of fresh verification is not.
</content>

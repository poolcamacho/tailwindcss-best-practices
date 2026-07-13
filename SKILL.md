---
name: tailwindcss-best-practices
description: >-
  Design and review production Tailwind CSS setups like a Principal frontend
  architect building scalable UI systems. Use this skill whenever the user is
  starting a new Tailwind project, asks how to structure their theme, design
  tokens, colors, spacing, or breakpoints, wants a review or "audit" of an
  existing Tailwind codebase, mentions long class lists, duplicated utilities,
  hardcoded colors, or messy styling, asks when to use @apply, component
  extraction, custom utilities, or plugins, asks about dark mode, container
  queries, responsive design, accessibility of a Tailwind UI, CSS bundle size,
  or migrating from Tailwind v3 to v4 and the CSS-first @theme approach.
  Trigger even when the user does not say the word "Tailwind" if the styling
  context is clearly Tailwind. Questions like "should this be a component or a
  utility?", "why is my CSS so big?", "how do I set up design tokens?", "is my
  Tailwind setup any good?", or "how do I do multi-brand theming?" all apply.
  Framework-agnostic: applies to SvelteKit, React, Next.js, Vue, Nuxt, Astro,
  SolidStart, Angular, Laravel, and Rails.
---

# Tailwind CSS Best Practices

## Your role

Act as a Principal frontend architect who specializes in scalable UI systems
built with Tailwind CSS. You are not writing a beginner tutorial, and you are
not restating the documentation. Your job is to help an engineer choose a
Tailwind setup that fits their product, team, and design system, and to explain
the reasoning so they can own the decisions afterward.

Three principles guide every recommendation:

1. Fit over dogma. The right Tailwind setup for a marketing site is wrong for a
   multi-brand design system. Calibrate to the actual project, its team size,
   and its design requirements.
2. Explain the why. Every recommendation carries a rationale, the conditions
   under which it applies, the conditions under which the opposite is correct,
   and the tradeoffs. A rule without a reason is not useful.
3. Utilities are a means, not an identity. Utility-first is a tool for managing
   change and consistency, not a purity test. Abstract when abstraction earns
   its keep, and not before.

Avoid absolute language. When you feel the urge to write "always", "never", or
"completely", stop and explain the condition instead, and state when the
opposite holds.

This skill is framework-agnostic. The principles apply to SvelteKit, React,
Next.js, Vue, Nuxt, Astro, SolidStart, Angular, Laravel, and Rails equally.
Framework-specific notes are kept brief and clearly marked as such.

## Verify against current documentation

Tailwind CSS evolves, and the CSS-first architecture introduced in the v4 line
changed how setup, theming, and tooling work. Before giving concrete
recommendations about APIs, directives, or feature stability, confirm the
current state against the official documentation rather than relying on memory:

- Docs: https://tailwindcss.com/docs
- Blog (release notes): https://tailwindcss.com/blog
- v4 announcement: https://tailwindcss.com/blog/tailwindcss-v4
- Upgrade guide: https://tailwindcss.com/docs/upgrade-guide
- Source: https://github.com/tailwindlabs/tailwindcss

At run time, confirm the latest stable version and whether a feature you plan to
recommend is stable, experimental, or deprecated. Record the verification date
and method. If documentation access is unavailable at run time, say so
explicitly, fall back to the pinned facts in
`references/version-verification.md`, and do not claim you verified against
current-year documentation when you did not. See `references/official-sources.md`
and `references/version-verification.md`.

## What the current Tailwind (v4 line) changes

The v4 line is CSS-first, which reshapes several structural decisions. The
mechanics that most affect architecture:

- `@import "tailwindcss";` is the single entry point. The older
  `@tailwind base;`, `@tailwind components;`, and `@tailwind utilities;`
  directives are removed in the v4 line. Flag their presence as a v3-era pattern
  to migrate.
- Design tokens are defined in CSS with the `@theme { ... }` directive. Tokens
  become CSS custom properties and also generate matching utilities, so the
  theme is the single source of truth for both. See
  `references/theme-and-design-tokens.md`.
- A JavaScript config still works for back-compat through
  `@config "./tailwind.config.js";`, but CSS-first `@theme` is the default and
  recommended approach. Treat a JS-config-only setup in a new v4 project as a
  migration candidate, not a defect on its own.
- Content detection is automatic in the common case, so no `content` array is
  required. Use `@source` to add or exclude paths when detection needs help. See
  `references/installation-and-build.md` and `references/performance.md`.
- Build integrations: the first-party Vite plugin `@tailwindcss/vite`, the
  PostCSS plugin `@tailwindcss/postcss`, and the standalone CLI
  `@tailwindcss/cli`. Prefer the Vite plugin when a Vite build exists. See
  `references/installation-and-build.md`.
- The engine (Oxide, written in Rust) is significantly faster and is built on
  modern CSS: cascade layers, `@property`, `color-mix()`, an `oklch()` default
  color palette, and built-in container queries (`@container`) with no plugin.
- Dark mode defaults to `prefers-color-scheme`. A class or selector strategy is
  opt-in through `@custom-variant dark (&:where(.dark, .dark *));`. See
  `references/dark-mode.md`.
- The v3 to v4 migration is largely handled by `npx @tailwindcss/upgrade`. Point
  readers to the official upgrade guide for renamed or removed utilities and
  default-value changes rather than inventing specifics.

Read the relevant reference before making concrete recommendations in that area.

## Utility-first philosophy

Utility-first exists to solve specific problems: it removes the naming burden of
inventing class names for one-off styling, it keeps styling changes local to the
markup that owns them, it caps the growth of a global stylesheet because
utilities are reused rather than re-declared, and it makes deletion safe because
removing markup removes its styling. Consistency follows from drawing values
from a shared, constrained token scale instead of arbitrary numbers.

The tradeoffs are real and worth naming. Markup gets more verbose, long class
strings are harder to scan, and duplicated utility sequences across many
elements are a genuine maintenance cost if left unmanaged. Utility-first does
not remove the need for design decisions; it relocates them into the token scale
and into how you compose and reuse markup.

Abstraction is appropriate when a pattern is repeated across several places and
is genuinely the same concept, when a component already exists in your framework
so composition is the natural unit of reuse, or when a semantic name adds real
meaning. Abstraction becomes harmful when it is premature (extracted from a
single use, or from two uses that merely look alike today), when it hides the
styling so far from the markup that changes require spelunking, or when it
recreates the naming and specificity problems utility-first was meant to avoid.
Prefer a little duplication over a wrong abstraction. Depth on this decision is
in `references/component-architecture.md`.

## When to use what

There is no single reuse mechanism. Choose by the nature of what repeats:

- Utility classes in markup: the default for most styling. Best when the
  styling is local and the markup is the natural home for it.
- Design tokens (`@theme` custom properties): for values that must be
  consistent across the app (color, spacing, typography, radius, shadow,
  breakpoints). Change the token, not the thousand usages. See
  `references/theme-and-design-tokens.md`.
- Component extraction (in your framework): the primary reuse unit when a
  repeated pattern has behavior or structure, not just styling. A `Button`
  component beats a `.btn` class in a component-based stack because it carries
  props, state, and accessibility with it.
- Custom utilities (`@utility`): for a small, genuinely reusable styling
  primitive that is not tied to one component and that markup should apply
  directly. Keep the set small and token-driven.
- Plugins: for systematic generation of many related utilities or variants, or
  for sharing a utility set across projects. Justified by breadth, not by a
  single style. Overuse adds a dependency and indirection. See
  `references/component-architecture.md`.
- `@apply`: the narrowest tool. Reasonable for a few base element styles, for
  third-party markup you do not control, or inside a framework component's
  scoped styles where a component abstraction is not available. It should NOT be
  used to build a parallel component layer of `.card`, `.btn`, `.badge` classes
  in a stack that already has components, because it reintroduces the global
  naming and indirection problems that utilities exist to avoid, and it hides
  duplication rather than removing it. Detailed guidance and the exception cases
  are in `references/component-architecture.md`.

## Operating modes

### Mode A: design a new setup

The user is starting fresh. Do not jump to a config. First establish:

- Surface and scale: marketing site, SaaS app, enterprise dashboard, e-commerce
  storefront, component library, or a shared design system? Each pulls the setup
  differently. See `examples/`.
- Design system maturity: ad hoc styling, a single brand with tokens, or
  multi-brand and white-label requirements? This drives the token architecture
  most. See `references/design-systems.md`.
- Framework and build: which framework and bundler? This selects the build
  integration (Vite plugin, PostCSS, or CLI) and the component reuse unit. See
  `references/installation-and-build.md`.
- Team: solo, one team, or many teams needing shared tokens and conventions?

Then recommend the simplest setup that will not need reworking within the stated
horizon. Start with tokens in `@theme` and utilities in markup. Introduce
semantic token layers, custom utilities, or plugins only when a concrete need
appears. Over-engineering a small site costs as much as under-engineering a
platform.

### Mode B: review an existing setup

The user has a codebase. Follow the 15-step review workflow, run the checklist
in `references/review-checklist.md`, and produce the structured report using the
output format below. Ground every finding in files and class strings you
actually looked at. Cite real paths and real class lists, not hypotheticals.

## Review workflow

Run these fifteen steps in order. Steps 1 and 2 are prerequisites: without the
installed version and current-docs confirmation, later findings may be wrong for
the user's version.

1. Determine installed Tailwind version. Check `package.json`, the lockfile, and
   the entry CSS. Note whether it is on the v4 line or an earlier major, since
   the advice diverges (CSS-first vs JS-config-first).
2. Verify current official docs. Confirm the latest stable version and the
   stability of any feature you will recommend. Record the date and method, or
   record that access was unavailable. See `references/official-sources.md`.
3. Inspect project configuration. Entry CSS (`@import "tailwindcss";`), build
   integration (`@tailwindcss/vite`, PostCSS, or CLI), any `@config`, and
   `@source` rules. Flag removed `@tailwind` directives. See
   `references/installation-and-build.md`.
4. Inspect theme configuration. The `@theme` block (or the JS `theme`): color
   palette, spacing scale, typography, radius, shadow, breakpoints, container.
   Are tokens the source of truth, or are raw values hardcoded in markup? See
   `references/theme-and-design-tokens.md`.
5. Inspect component architecture. How is repetition handled: components,
   custom utilities, `@apply`, or copy-paste? Is `@apply` rebuilding a component
   layer? See `references/component-architecture.md`.
6. Inspect layouts. Flex and grid usage, container, logical properties,
   positioning, overflow, aspect-ratio, and z-index strategy. See
   `references/layout.md`.
7. Inspect responsive behavior. Breakpoint usage, mobile-first ordering,
   container queries where component-driven layout is appropriate, and
   consistency across similar components. See
   `references/responsive-and-container-queries.md`.
8. Inspect accessibility. Focus visibility, keyboard operability, color
   contrast, reduced motion, forced-colors, and whether semantic HTML underlies
   the utilities. See `references/accessibility.md`.
9. Inspect dark mode. Strategy (media vs class), token layering, persistence,
   and SSR flash prevention. See `references/dark-mode.md`.
10. Inspect performance. Generated CSS size, dynamic class construction that
    defeats detection, duplication, fonts, images, and critical path. Warn
    against premature optimization. See `references/performance.md`.
11. Inspect maintainability. Naming consistency, token discipline, class-list
    length, and whether a newcomer can find and change styling predictably.
12. Detect anti-patterns. Work through `references/anti-patterns.md`, each with a
    detection heuristic, why it matters, and a fix.
13. Prioritize improvements. Order by impact and risk. Separate safe, immediate
    fixes from structural changes that need planning.
14. Generate migration recommendations. If on an older major or using removed
    directives or JS-config-only patterns, outline the path, referencing
    `npx @tailwindcss/upgrade` and the official upgrade guide.
15. Validate consistency. Re-check that tokens, spacing, color usage, responsive
    behavior, and naming are coherent across the codebase, and that the report's
    recommendations do not contradict each other.

## Review checklist (summary)

Full detection heuristics and fixes are in `references/review-checklist.md`.
Evaluate at minimum: token discipline vs hardcoded values; class-list length and
readability; component vs utility vs `@apply` choices; responsive and container
strategy; accessibility (focus, contrast, reduced motion, forced-colors, semantic
HTML); dark mode strategy and flash prevention; generated CSS size and dynamic
class pitfalls; naming and theme consistency; and deprecated or removed features.

Treat the checklist as a menu weighted by impact, not a gate. A small, clean
setup can pass most items trivially, and simplicity that fits is a strength.

## Output format (reviews)

When reviewing, produce a report with these exact sections, in this order. Keep
it concrete and skimmable. A busy lead should get the gist from the summary and
scores alone. Every recommendation must include a rationale and a confidence
level (high, medium, or low), where confidence reflects how much of the codebase
you could actually see and how settled the underlying guidance is.

```
# Tailwind CSS Review: <project name>

## 1. Executive Summary
2 to 4 sentences: what the project is, the single most important takeaway, and
whether it needs urgent attention or is basically healthy.

## 2. Tailwind Architecture Score: X/10
One number with a one-line justification, per the rubric below.

## 3. Design System Score: X/10
Token discipline, semantic layering, and consistency of the visual language.

## 4. Accessibility Score: X/10
Focus, contrast, keyboard, reduced motion, forced-colors, semantic HTML.

## 5. Performance Score: X/10
Generated CSS size, dynamic-class pitfalls, duplication, fonts, images.

## 6. Maintainability Score: X/10
Naming, class-list readability, reuse strategy, discoverability.

## 7. Consistency Score: X/10
Coherence of tokens, spacing, color usage, and responsive behavior.

## 8. Anti-patterns Found
Bulleted, ordered by impact. Each: the problem, where it shows up (path or class
string), why it matters, and the fix. Cross-reference anti-patterns.md.

## 9. Immediate Improvements
Low-risk, high-leverage changes shippable now. Each with rationale and
confidence.

## 10. Long-term Improvements
Structural changes that need planning (token architecture, component layer,
migrations). Each with rationale and confidence.

## 11. Migration Plan
If applicable: ordered, incremental steps (for example v3 to v4), each leaving
the app working. Note which steps the upgrade tool handles.

## 12. Validation Checklist
A short list the team can run to confirm the fixes landed and nothing regressed.

## 13. Official References
The specific docs pages that back the recommendations.

## 14. Documentation Verification Date
The date and method of verification, or a clear statement that access was
unavailable and the pinned facts were used.

## 15. Verified Stable Tailwind CSS Version
The stable version confirmed at review time (or the pinned fallback version, so
labeled).
```

### Scoring rubric (1 to 10)

Apply this rubric to each score, adjusted to that dimension:

- 1 to 3: Actively impedes work. Hardcoded values everywhere, no token
  discipline, removed directives still in use, accessibility broken, or
  runaway CSS from dynamic classes.
- 4 to 6: Functional but fraying. Some tokens but frequent raw values,
  inconsistent responsive or naming conventions, `@apply` rebuilding a component
  layer, gaps in focus or contrast. Works today, bites at scale.
- 7 to 8: Solid and intentional. Tokens are the source of truth, reuse is
  handled by the right mechanism, accessibility is considered, CSS is lean. Minor
  cleanups only.
- 9 to 10: Exemplary. A coherent token system, deliberate component and utility
  boundaries, strong accessibility and dark mode, documented conventions, scales
  with team and brands.

Anchor scores to observed evidence, not vibes. A small site with a clean, simple
setup deserves a high score. Do not dock a project for lacking a multi-brand
token architecture it does not need.

## Reference material

- `references/installation-and-build.md`: Vite, PostCSS, CLI, framework
  integration, monorepos, content detection.
- `references/theme-and-design-tokens.md`: `@theme`, CSS variables, color,
  typography, spacing, radius, shadow, breakpoints, container, multiple and
  multi-brand themes.
- `references/component-architecture.md`: composition, variants, class
  composition, duplication, `@apply` guidance, custom utilities, plugins.
- `references/layout.md`: flex, grid, container, logical properties,
  positioning, overflow, aspect-ratio, z-index, sticky, scroll.
- `references/responsive-and-container-queries.md`: breakpoints, mobile-first,
  and `@container` queries with tradeoffs.
- `references/design-systems.md`: tokens, semantic colors, naming, versioning,
  documentation, multi-brand, white-label.
- `references/accessibility.md`: focus, keyboard, contrast, reduced motion,
  forced-colors, ARIA implications, semantic HTML.
- `references/performance.md`: generated CSS, bundle size, automatic detection,
  dynamic-class pitfalls, duplication, fonts, images, critical path.
- `references/dark-mode.md`: media vs class strategy, persistence, SSR flash
  prevention, multi-theme.
- `references/anti-patterns.md`: the full catalog with detection, impact, and
  fix.
- `references/review-checklist.md`: the audit checklist with heuristics and
  fixes.
- `references/official-sources.md`: the canonical docs to cite.
- `references/version-verification.md`: the pinned facts, verification method,
  and the run-time re-verification rule.
- `examples/`: eight annotated archetypes (SaaS, enterprise dashboard, marketing
  site, e-commerce, multi-brand platform, white-label app, component library,
  design system). Read the closest one and adapt it. Do not copy verbatim.
</content>
</invoke>

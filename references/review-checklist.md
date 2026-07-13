# Review Checklist

The working checklist for auditing a Tailwind CSS setup. Each item has a detection
heuristic (how to spot it quickly) and a remediation (what to recommend).
Cross-references point to `anti-patterns.md` and the topic references for depth.
Score the project against these, then write the report using the SKILL.md output
format.

Use this as a menu weighted by impact, not a gate. Not every item applies to every
project, and a small clean setup can pass most of these trivially. Attach a
rationale and a confidence level to each finding.

## 1. Version and setup
- **Detect.** Check `package.json`, the lockfile, and the entry CSS. Is it on the
  v4 line? Does the entry use `@import "tailwindcss";` or the removed `@tailwind`
  directives? Which build integration is wired?
- **Remediate.** Migrate removed directives, confirm one appropriate integration
  (Vite, PostCSS, or CLI), and verify the version against current docs. See
  `installation-and-build.md`, `version-verification.md`.

## 2. Token discipline
- **Detect.** Grep for arbitrary values (`[#`, `[rgb`, pixel spacing) in markup.
  Are colors and spacing drawn from tokens, or hardcoded?
- **Remediate.** Move recurring values into `@theme`, prefer semantic tokens, and
  reserve arbitrary values for true one-offs. See `theme-and-design-tokens.md`,
  anti-patterns (hardcoded colors, inconsistent spacing).

## 3. Semantic color layer
- **Detect.** Do components reference semantic tokens (`bg-primary`) or primitives
  and literals? Toggle a theme and look for elements that do not change.
- **Remediate.** Introduce a semantic layer where theming or dark mode exists, and
  route component colors through it. See `design-systems.md`, `dark-mode.md`.

## 4. Reuse mechanism
- **Detect.** How is repetition handled: components, tokens, custom utilities, or
  copy-paste and `@apply`? Is `@apply` rebuilding a component layer?
- **Remediate.** Match the mechanism to what repeats; replace `@apply` component
  layers with real components. See `component-architecture.md`, anti-patterns
  (excessive apply, duplicate utilities).

## 5. Class-list readability
- **Detect.** Very long class strings repeated across siblings.
- **Remediate.** Extract components or tokens rather than hiding lists behind
  `@apply`. See anti-patterns (long class lists).

## 6. Layout
- **Detect.** Flex vs grid chosen by problem shape? Spacing via `gap-*`? A named
  z-index scale or `z-[9999]` scatter? Sticky elements clipped by overflow?
- **Remediate.** Apply layout guidance and a named z-index scale. See `layout.md`,
  anti-patterns (utility misuse).

## 7. Responsive behavior
- **Detect.** Consistent mobile-first conventions? Small tokenized breakpoint set?
  Reusable components that break in narrow slots because they key off the
  viewport?
- **Remediate.** Standardize breakpoints, use container queries for
  component-internal responsiveness. See `responsive-and-container-queries.md`,
  anti-patterns (inconsistent responsive).

## 8. Accessibility
- **Detect.** Semantic elements under the utilities? Visible `focus-visible:`
  focus, no bare `outline-none`? Keyboard operability? Contrast per theme? Reduced
  motion and forced-colors handled?
- **Remediate.** Fix semantics, focus, keyboard, contrast, motion, and
  forced-colors. See `accessibility.md`, anti-patterns (accessibility violations,
  low contrast).

## 9. Dark mode
- **Detect.** Strategy appropriate (media vs class)? Driven by token swap or by
  scattered `dark:` variants? First paint flash-free? Choice persisted?
- **Remediate.** Prefer a semantic token swap, persist the choice, and prevent the
  SSR flash. See `dark-mode.md`.

## 10. Performance
- **Detect.** Any run-time string-built class names detection cannot see? Bloat
  from a large hand-written or `@apply` layer? Fonts and images handled?
- **Remediate.** Keep class names literal, move bloat into tokens and utilities,
  optimize fonts and images, and measure before optimizing. See `performance.md`.

## 11. Maintainability and naming
- **Detect.** Consistent token and component naming? Can a newcomer find and
  change styling predictably?
- **Remediate.** Adopt and document conventions, align in one pass. See
  `design-systems.md`, anti-patterns (naming inconsistencies).

## 12. Custom CSS and dead code
- **Detect.** Large custom stylesheets duplicating utilities? Custom rules or
  `@apply` classes matching nothing?
- **Remediate.** Replace redundant CSS with tokens and utilities, and delete dead
  rules. See `performance.md`, anti-patterns (excessive custom CSS, dead CSS).

## 13. Plugins and dependencies
- **Detect.** Do plugins earn their dependency (systematic breadth), or hide a few
  styles?
- **Remediate.** Remove plugins a token, component, or custom utility replaces.
  See anti-patterns (plugin abuse).

## 14. Framework neutrality
- **Detect.** Is the token and utility layer framework-neutral, or are one
  framework's assumptions baked into shared code and advice?
- **Remediate.** Keep tokens and utilities neutral, isolate framework glue at the
  edges. See anti-patterns (framework-specific assumptions).

## 15. Deprecated features and migration
- **Detect.** `@tailwind` directives, JS-config-only tokens, or utilities the
  upgrade guide lists as renamed or removed?
- **Remediate.** Migrate to `@import` and `@theme`, run `npx @tailwindcss/upgrade`,
  review the diff, and consult the upgrade guide. See `version-verification.md`.

## 16. Consistency sanity check
- **Detect.** Ask: are tokens, spacing, color usage, responsive behavior, and
  naming coherent across the codebase? Where does it most diverge?
- **Remediate.** Prioritize the inconsistency with the widest blast radius and
  sequence it in the plan. See `design-systems.md`.
</content>

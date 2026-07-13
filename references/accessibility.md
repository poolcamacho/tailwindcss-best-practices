# Accessibility

Tailwind is a styling tool, so it neither guarantees nor prevents accessibility.
What it does is make certain accessible patterns easy to apply consistently
(focus rings, reduced motion, forced-colors) and certain mistakes easy to make at
scale (removing focus outlines, low-contrast token pairs). This reference covers
the accessibility concerns that a Tailwind review should check, with the reasoning
for each. Verify specific variant names against the official docs (see
`official-sources.md`).

## Semantic HTML underneath the utilities

Utilities style elements; they do not give them meaning. A `<div>` with button
classes is still not a button: it is not focusable, not keyboard-operable, and not
announced as a button. The single highest-leverage accessibility practice with
Tailwind is to apply utilities to the correct semantic element: `<button>` for
actions, `<a href>` for navigation, real headings in order, `<label>` tied to
inputs, lists for lists, and landmarks (`<nav>`, `<main>`, `<header>`) for
structure. Styling never substitutes for semantics. When a design forces a
non-semantic element into an interactive role, the ARIA and keyboard work becomes
your responsibility, so prefer the semantic element first.

## Focus visibility

Keyboard users need to see where focus is. Two rules:

- Never remove focus indication without replacing it. A bare `outline-none` with
  no substitute is a serious barrier. If you remove the default outline, add a
  visible focus style.
- Prefer `focus-visible:` over `focus:` for focus rings, so the ring shows for
  keyboard interaction without appearing on mouse clicks, which matches user
  expectations. A token-driven ring (`focus-visible:outline-2
  focus-visible:outline-ring` or a ring utility bound to `--color-ring`) keeps it
  consistent across the app. Consider centralizing it as a custom utility (see
  `references/component-architecture.md`) so every interactive element gets the
  same treatment.

## Keyboard operability

Styling can hide interactive affordances from keyboard users. Check that
everything actionable is reachable and operable by keyboard: no click-only
handlers on non-interactive elements, a sensible focus order (which follows DOM
order, so beware of reordering content visually with grid or flex `order-*` in a
way that desyncs from tab order), and visible focus at every stop. Custom widgets
(menus, dialogs, tabs) need the appropriate roles, states, and key handling; a
utility class cannot supply those.

## Color contrast

Tailwind's palette does not enforce contrast; you do. Ensure text and interactive
elements meet contrast guidance (commonly the WCAG AA thresholds) against their
background. The token architecture is the mechanism: pair each semantic background
with a designated foreground (`bg-primary` with `text-primary-foreground`) whose
contrast you verified once, so components inherit legibility instead of each
author eyeballing it (see `references/design-systems.md`). Re-check contrast in
every theme, since a pair that passes in light mode can fail in dark mode. Do not
rely on color alone to convey meaning (for example error state); pair it with an
icon, text, or shape.

## Reduced motion

Respect the user's reduced-motion preference. Use `motion-reduce:` to remove or
tone down animation and transitions for users who request it, or `motion-safe:`
to add motion only for users who allow it:

```html
<div class="motion-safe:transition-transform motion-safe:hover:scale-105">...</div>
```

Vestibular disorders make large motion genuinely harmful for some users, so this
is a real accessibility need, not a nicety. Apply it wherever you add non-trivial
animation.

## Forced colors and high contrast

Windows High Contrast and other forced-colors modes override author colors with a
user palette. Use the `forced-colors:` variant to adjust where your design breaks
under a forced palette (for example restoring a visible border on a control that
relied on background color alone). Test in a forced-colors mode for any component
whose affordance depends on color or shadow, because those can disappear when the
system takes over colors.

## ARIA implications

Utilities can drive off ARIA state, which keeps styling and semantics in sync. For
example, style the open state of a disclosure from `aria-expanded` using an
attribute variant, rather than a separate CSS class you must keep in step with the
attribute. This is a benefit worth using: the accessible attribute becomes the
single source of truth for both assistive technology and styling. But the ARIA
attributes themselves, and the behavior behind them, are your responsibility;
Tailwind only styles their presence.

## What to check in a review

- Are utilities applied to semantic elements, or are `<div>`s standing in for
  buttons and links?
- Is focus always visible, and is `focus-visible:` used so keyboard focus shows
  without firing on mouse clicks? Is there any bare `outline-none` with no
  replacement?
- Is everything interactive keyboard-reachable and operable, with tab order
  matching visual order?
- Do semantic background and foreground token pairs meet contrast in every theme,
  and is meaning ever conveyed by color alone?
- Is `motion-reduce`/`motion-safe` applied wherever there is animation?
- Does the UI survive a forced-colors mode, with `forced-colors:` adjustments
  where needed?
- Are stateful styles driven from ARIA attributes so styling and semantics stay
  in sync?
</content>

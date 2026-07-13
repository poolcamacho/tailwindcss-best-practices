# Component Architecture

How to manage repetition in a Tailwind codebase without recreating the problems
utility-first was meant to solve. The central question is not "utilities or
components" but "which reuse mechanism fits what is repeating". This reference
gives the decision, the `@apply` guidance (including when NOT to use it), and how
custom utilities and plugins fit.

## The reuse decision

When you notice repeated styling, identify what is actually repeating before
choosing a tool:

- A repeated pattern that has structure or behavior (a button, a card, a modal):
  extract a component in your framework. The component carries markup, props,
  state, and accessibility together, which a CSS class cannot. This is the
  primary reuse unit in React, Svelte, Vue, Solid, Angular, and any
  component-based stack.
- A repeated value (a color, a spacing, a radius): that is a token, not a
  component. Fix it in `@theme`. See `references/theme-and-design-tokens.md`.
- A small, generic styling primitive with no structure, that markup should apply
  directly and that is not tied to one component (for example a visually-hidden
  helper, a specific focus-ring recipe): a custom utility via `@utility`.
- A systematic family of related utilities or variants, or a set shared across
  projects: a plugin.
- A few base element defaults, or third-party markup you cannot wrap in a
  component: a narrow, deliberate use of `@apply`.

The common mistake is reaching for a CSS abstraction (`@apply`, a `.btn` class)
when the stack already has components. In a component-based framework, a
`<Button>` is almost always the better home for a reusable button than a `.btn`
class, because it co-locates behavior and styling and is deleted cleanly.

## Composition and variants

For components with variants (sizes, tones, states), keep the styling driven by
tokens and expressed as class composition, not as a growing pile of bespoke CSS:

- Map a variant prop to a set of utility classes. A small lookup object (variant
  to class string) inside the component is readable and type-checkable, and keeps
  the variant logic in one place.
- Libraries such as `cva` (class-variance-authority) or `tailwind-variants`
  formalize this variant-to-classes mapping and add type safety. They are useful
  once a component has several axes of variation; for a two-state component they
  are overkill. Adopt them when the branching in your own lookup starts to hurt,
  not before.
- For conditionally merging classes, a small helper (`clsx`, or a `cn` wrapper
  that also runs `tailwind-merge` to resolve conflicting utilities) keeps
  composition clean. `tailwind-merge` matters when a base component accepts an
  overriding `class` prop, so a later `p-6` correctly wins over a base `p-4`
  rather than both landing in the class list.

Keep the token references semantic (`bg-primary`, `text-primary-foreground`) so
variants stay themeable. See `references/design-systems.md`.

## Avoiding duplicated utilities

Duplication across many elements is the maintenance cost people most associate
with utility-first. Address it by choosing the right unit, not by defaulting to
`@apply`:

- If the duplicated markup is a component, extract the component. The utilities
  now live in one file.
- If it is a repeated value, tokenize it.
- If it is genuinely a small shared primitive with no structure, a custom
  utility is reasonable.

Extract only when the repetition is the same concept, not merely similar-looking
today. Two blocks that share classes by coincidence will diverge, and a premature
shared abstraction is harder to unwind than the duplication was. Prefer a little
duplication over a wrong abstraction. See `references/anti-patterns.md`
(premature component abstraction, wrong abstraction).

## `@apply` guidance

`@apply` inlines existing utility styles into a CSS rule. It is the narrowest and
most frequently misused tool. Reasonable uses:

- Base styles for bare HTML elements you do not render through components (for
  example styling default `<a>` or form elements in a global stylesheet).
- Third-party or generated markup you do not control and cannot wrap in a
  component, where you must attach styles by selector.
- A small number of styles inside a framework component's own scoped style block
  when, for a specific reason, class composition in the markup is not workable.

When `@apply` should NOT be used:

- To build a parallel component layer of `.btn`, `.card`, `.badge`, `.alert`
  classes in a stack that already has components. This is the most common
  anti-pattern. It reintroduces global class names, specificity questions, and a
  layer of indirection between markup and styling, which are the exact problems
  utilities remove. It also hides duplication (the classes look DRY but the same
  concept is now split between a stylesheet and the components that use it)
  rather than eliminating it. Use a real component instead.
- As a reflex to shorten a long class list. A long class list is usually a signal
  to extract a component (which keeps utilities visible in one place) or to
  notice a missing token, not to hide the utilities behind a name.
- Across many rules such that your stylesheet grows a bespoke, un-themed layer
  that duplicates what tokens and components already express.

The test: if the thing you are about to `@apply`-name is really a component,
build the component. If it is really a token, tokenize it. `@apply` is for the
residual cases that are neither.

## Custom utilities (`@utility`)

`@utility` defines a new utility that markup applies directly. Use it for a
small, reusable styling primitive that is genuinely utility-shaped (applies to
many unrelated elements, has no structure or behavior) and that you want to drive
from tokens:

```css
@utility focus-ring {
  outline: 2px solid var(--color-ring);
  outline-offset: 2px;
}
```

Keep custom utilities few and token-driven. A large private utility library
recreates a framework you now have to maintain and document. Prefer the built-in
utilities and tokens first, and add a custom utility only when a real, repeated
primitive has no built-in expression.

## Plugins

A plugin generates utilities or variants programmatically. Justified uses:

- Emitting a systematic family of related utilities (many values from a rule) that
  would be tedious and error-prone to write by hand.
- Packaging a reusable set of utilities, variants, or component primitives to
  share across several projects or teams.
- Wrapping an official capability you actually need (for example the typography
  plugin for long-form content, or the forms plugin for consistent form-control
  base styling), where the plugin is maintained and documented.

Plugin overuse adds dependencies, indirection, and a place for styling to hide
from the markup. Before writing a plugin, ask whether tokens, a component, or a
custom utility would do. Reach for a plugin when the need is systematic breadth,
not a single style. See `references/anti-patterns.md` (plugin abuse).

## Framework notes (brief)

The reuse unit differs slightly by framework but the decision does not:

- React, Solid: components plus a `cn`/`clsx` helper and optionally `cva` or
  `tailwind-variants`.
- Svelte, Vue: components; scoped `<style>` blocks exist, so a small, contained
  `@apply` inside a component's scoped style is a defensible local choice, though
  class composition in the markup is usually clearer.
- Angular: components; prefer class binding in templates over deep component
  stylesheets.
- Astro: components for interactive or repeated UI; plain markup with utilities
  for static content.
- Server-rendered stacks (Laravel, Rails): server-side partials or view
  components are the reuse unit; the same "component over `@apply`" logic holds
  because a partial is a component.

## What to check in a review

- Is repetition handled by components, tokens, and a few custom utilities, or by
  copy-paste and a wall of `@apply` classes?
- Is `@apply` rebuilding a component layer (`.btn`, `.card`) in a
  component-based stack?
- Are variants expressed as clean class composition (optionally `cva` or
  `tailwind-variants`), or as sprawling conditional CSS?
- Do components accept an overriding `class` and merge it correctly
  (`tailwind-merge`)?
- Are custom utilities few and token-driven, or a private mini-framework?
- Are plugins earning their dependency (systematic breadth), or hiding a couple
  of styles?
</content>

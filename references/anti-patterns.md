# Anti-patterns: Detection, Impact, and Fix

Recurring problems in Tailwind codebases. Each entry states what it looks like,
how to detect it, why it matters, and how to fix it incrementally. Frame these to
the user as tendencies to correct, not failures. Most are the natural result of a
UI growing faster than its conventions. Weight findings by impact; not every item
is present or serious in every project.

## Table of contents
- [Extremely long class lists](#long-class-lists)
- [Premature component abstraction](#premature-abstraction)
- [Excessive @apply](#excessive-apply)
- [Hardcoded colors](#hardcoded-colors)
- [Inconsistent spacing](#inconsistent-spacing)
- [Duplicate utilities](#duplicate-utilities)
- [Inconsistent responsive behavior](#inconsistent-responsive)
- [Accessibility violations](#accessibility-violations)
- [Low contrast](#low-contrast)
- [Excessive custom CSS](#excessive-custom-css)
- [Design token duplication](#token-duplication)
- [Utility misuse](#utility-misuse)
- [Naming inconsistencies](#naming-inconsistencies)
- [Theme inconsistencies](#theme-inconsistencies)
- [Dead CSS](#dead-css)
- [Large utility wrappers](#large-wrappers)
- [Plugin abuse](#plugin-abuse)
- [Framework-specific assumptions](#framework-assumptions)
- [Deprecated Tailwind features](#deprecated-features)

## Long class lists
**Looks like.** A single element carrying thirty or more utilities, unreadable at
a glance and repeated across siblings.
**Detect.** Grep for very long `class` strings; eyeball components whose class
attribute dominates the markup.
**Why it matters.** Hard to scan and to change safely, and long lists repeated
across elements are duplication in disguise.
**Fix.** Ask what is repeating. If the whole element repeats with structure,
extract a component (utilities then live in one place). If a value repeats,
tokenize it. Do not merely hide the list behind `@apply`, which relocates the
problem rather than solving it. See `component-architecture.md`.

## Premature abstraction
**Looks like.** A shared component or class extracted from one use, or from two
uses that only look alike today.
**Detect.** Abstractions with a single caller, or shared components that keep
sprouting boolean flags for each new caller.
**Why it matters.** A wrong or premature abstraction couples unrelated code and is
harder to unwind than the duplication it replaced.
**Fix.** Inline it back, let callers diverge, and re-extract only the part that is
genuinely identical across three or more real uses. Prefer a little duplication
over a wrong abstraction. See `component-architecture.md`.

## Excessive apply
**Looks like.** A stylesheet full of `.btn`, `.card`, `.badge`, `.alert` classes
each built with `@apply`, in a stack that already has components.
**Detect.** Many `@apply` rules; a growing custom stylesheet that mirrors the
component inventory.
**Why it matters.** It rebuilds the global-class, specificity, and indirection
problems utilities exist to avoid, and it hides duplication instead of removing
it.
**Fix.** Replace the `@apply` classes with real components that carry markup,
behavior, and accessibility. Reserve `@apply` for base element styles and
third-party markup you cannot wrap. See `component-architecture.md`.

## Hardcoded colors
**Looks like.** `bg-[#1e3a8a]`, `text-[rgb(30,58,138)]` scattered through markup.
**Detect.** Grep for arbitrary color values (`[#`, `[rgb`, `[hsl`, `[oklch`) in
class attributes.
**Why it matters.** Invisible to the design system: not themeable, drifts from
neighbors, and a rebrand means hunting every literal.
**Fix.** Move the color into a token in `@theme`, prefer a semantic token
(`bg-primary`), and use the utility. Reserve arbitrary colors for a true one-off.
See `theme-and-design-tokens.md`.

## Inconsistent spacing
**Looks like.** `mt-[13px]` next to `mt-3` next to `mt-[0.8rem]` for the same kind
of gap.
**Detect.** Arbitrary spacing values mixed with scale values; visually uneven
rhythm.
**Why it matters.** Ad hoc pixel values are the most common source of subtle
misalignment, and they cannot be adjusted globally.
**Fix.** Draw spacing from the tokenized scale (`p-4`, `gap-6`). Reserve arbitrary
spacing for genuine exceptions, and align existing values to the nearest scale
step. See `theme-and-design-tokens.md`.

## Duplicate utilities
**Looks like.** The same utility sequence copy-pasted across many elements or
components.
**Detect.** Repeated identical class strings across files.
**Why it matters.** Every change must be made in many places, and they drift.
**Fix.** Extract the repeating unit at the right level: a component if it has
structure, a token if it is a value, a custom utility only if it is a genuine
structureless primitive. Extract same concepts, not coincidental matches. See
`component-architecture.md`.

## Inconsistent responsive
**Looks like.** One grid reflows at `md`, a sibling at `lg`, a third uses
arbitrary breakpoints; some components are desktop-first.
**Detect.** Compare breakpoint usage across similar components; look for
descending override chains.
**Why it matters.** The UI feels unaligned as the viewport changes, and behavior
is unpredictable.
**Fix.** Standardize mobile-first conventions for common patterns, use a small
tokenized breakpoint set, and prefer container queries for component-internal
responsiveness. See `responsive-and-container-queries.md`.

## Accessibility violations
**Looks like.** `<div>` acting as a button, `outline-none` with no replacement,
click-only handlers, missing labels.
**Detect.** Search for `outline-none`, interactive `<div>`/`<span>` with click
handlers, and inputs without associated labels.
**Why it matters.** Excludes keyboard and assistive-technology users; often a
legal and ethical requirement.
**Fix.** Use semantic elements, restore visible focus with `focus-visible:`, wire
keyboard operability, and label controls. See `accessibility.md`.

## Low contrast
**Looks like.** `text-gray-400` on `bg-white`, or a token pair that fails in dark
mode.
**Detect.** Check text-on-background pairs against contrast thresholds, in every
theme.
**Why it matters.** Unreadable for low-vision users and in bright environments.
**Fix.** Pair each semantic background with a verified foreground token, and
re-check contrast per theme. Do not convey meaning by color alone. See
`accessibility.md` and `design-systems.md`.

## Excessive custom CSS
**Looks like.** Large hand-written stylesheets alongside Tailwind, re-implementing
what utilities and tokens already provide.
**Detect.** A big `.css` layer with rules that duplicate utility behavior.
**Why it matters.** This is where stylesheet bloat and dead CSS actually come from
(utilities are self-pruning; bespoke CSS is not), and it splits styling across two
systems.
**Fix.** Move recurring values into tokens and recurring patterns into components
or custom utilities, and delete the redundant CSS. Keep custom CSS for what
utilities genuinely cannot express. See `performance.md`.

## Token duplication
**Looks like.** The same color or scale defined in both `@theme` and a JS
`tailwind.config.js`, or the same brand value repeated in several places.
**Detect.** Compare `@theme` with any `@config` file; grep for repeated literal
values that should be one token.
**Why it matters.** Two sources of truth drift, so a change in one place silently
disagrees with the other.
**Fix.** Pick one home (prefer `@theme` on the v4 line), define each token once,
and reference it everywhere. See `theme-and-design-tokens.md`.

## Utility misuse
**Looks like.** `z-[9999]` escalations, `!important` overrides fighting
specificity, `w-[100%]` where `w-full` exists, or absolute positioning used for
structural layout.
**Detect.** Grep for `z-[`, `!` importance markers, and arbitrary values that have
a built-in equivalent.
**Why it matters.** Signals a misunderstanding of the system, produces fragile
stacking and specificity, and bypasses the token scale.
**Fix.** Use the built-in utility and a named z-index scale, resolve conflicts by
composition (`tailwind-merge`) rather than `!important`, and use flow layout for
structure. See `layout.md` and `component-architecture.md`.

## Naming inconsistencies
**Looks like.** `--color-brandPrimary` next to `--color-brand-primary`; components
named `card.svelte` and `UserCard.tsx` in the same tree.
**Detect.** Scan token names and component filenames for mixed casing and
separators.
**Why it matters.** Small friction on every use, and it signals the absence of a
convention, inviting more drift.
**Fix.** Pick and document naming conventions for tokens and components, and align
in one pass. See `design-systems.md`.

## Theme inconsistencies
**Looks like.** Some components read semantic tokens, others reference primitives
directly or hardcode values, so a theme swap only partly works.
**Detect.** Toggle a theme and look for elements that do not change; grep for
primitive color utilities in component markup.
**Why it matters.** Theming and dark mode become unreliable, with half-themed
components.
**Fix.** Route all component colors through the semantic layer, and reserve
primitives for defining semantics. See `design-systems.md` and `dark-mode.md`.

## Dead CSS
**Looks like.** Custom rules whose selectors match nothing, and `@apply` classes
no markup uses anymore.
**Detect.** Search for class names defined in CSS but absent from markup; utilities
themselves are self-pruning so focus on hand-written rules.
**Why it matters.** Misleads readers, inflates the stylesheet, and hides what is
live.
**Fix.** Confirm no references, then delete (version control remembers). See
`performance.md`.

## Large wrappers
**Looks like.** A single "kitchen-sink" wrapper component that centralizes dozens
of unrelated utility bundles behind props, or one custom utility that does far too
much.
**Detect.** A component or utility with many unrelated responsibilities and a wide
prop surface used everywhere.
**Why it matters.** Becomes a change-amplifier and a coupling point, like a god
utility in code.
**Fix.** Split by responsibility into focused components or utilities, and let
callers compose them. See `component-architecture.md`.

## Plugin abuse
**Looks like.** Several plugins added to emit a couple of styles each, or a
homegrown plugin doing what a token or component would.
**Detect.** Review the plugin list against what each actually provides.
**Why it matters.** Adds dependencies and indirection, and hides styling from the
markup for little gain.
**Fix.** Remove plugins whose job a token, component, or custom utility does
better, and keep plugins for systematic breadth (for example the official
typography or forms plugins where genuinely needed). See
`component-architecture.md`.

## Framework assumptions
**Looks like.** Guidance or code that assumes one framework's conventions (a
React-only `className` helper baked into shared docs, or Next-specific setup
presented as universal), or shared UI that will not port.
**Detect.** Framework-specific APIs in code or advice meant to be shared.
**Why it matters.** Tailwind itself is framework-agnostic; baking in one
framework's assumptions limits reuse and misleads teams on other stacks.
**Fix.** Keep the token and utility layer framework-neutral, and isolate
framework-specific glue (class-merging helpers, image components) at the edges.
See `installation-and-build.md` and `component-architecture.md`.

## Deprecated features
**Looks like.** `@tailwind base;`/`components;`/`utilities;` directives, a
JS-config-only setup presented as current, or utilities renamed or removed in the
v4 line.
**Detect.** Grep for the `@tailwind` directives; check whether tokens live only in
`tailwind.config.js`; watch for class names the upgrade guide lists as changed.
**Why it matters.** These are removed or superseded on the v4 line, so the setup
is running on a compatibility path or is subtly wrong.
**Fix.** Replace the directives with `@import "tailwindcss";`, move tokens to
`@theme`, and run `npx @tailwindcss/upgrade` for class renames, reviewing the
diff. Consult the official upgrade guide for the authoritative list. See
`version-verification.md` and `installation-and-build.md`.
</content>

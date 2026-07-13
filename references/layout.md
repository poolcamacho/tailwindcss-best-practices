# Layout

Layout is where Tailwind's utility model pays off most, because layout decisions
are inherently local and change often. This reference covers the layout
primitives, when each applies, and a few strategy decisions (logical properties,
z-index) that keep a growing UI coherent. Confirm any specific utility name
against the official docs (see `official-sources.md`).

## Flexbox vs grid

Both are first-class. Choose by the shape of the problem, not habit:

- Flexbox (`flex`, `items-*`, `justify-*`, `gap-*`): one-dimensional layout, or
  content-driven sizing where items should distribute along a single axis. Good
  for toolbars, button rows, navbars, and stacking with `flex-col`. It excels
  when the number of items is dynamic and you want them to flow.
- Grid (`grid`, `grid-cols-*`, `grid-rows-*`, `gap-*`): two-dimensional layout,
  or when you want explicit track control independent of content. Good for page
  scaffolds, card galleries, and form layouts where columns must align across
  rows. `grid-cols-[...]` and `minmax()` express complex tracks that flexbox
  cannot.

A common healthy pattern is grid for the page skeleton and flex for the contents
of each region. Prefer `gap-*` over margins for spacing between siblings, because
gap does not leak spacing to the container edges and avoids margin-collapsing
surprises.

## Container and centering

Use a max-width plus horizontal auto-margins (or the container utilities) to
constrain content width and center it. Keep the max-width tokenized
(`--container-*`) so content measure is consistent across pages. Avoid centering
by hand with ad hoc margins repeated per page; make it a layout component.

## Logical properties

Prefer logical utilities (for example `ps-*`/`pe-*` for padding-inline-start and
-end, `ms-*`/`me-*`, and the inline/block spacing utilities) over physical
left/right ones when the UI may ever be right-to-left. Logical properties flip
automatically with text direction, so a single set of classes works for LTR and
RTL. For a product that will never be RTL, physical utilities are fine; adopting
logical ones is cheap insurance if internationalization is plausible, and the
migration later is a mechanical find-and-replace.

## Positioning

Use `relative`/`absolute`/`fixed`/`sticky` deliberately. A few guidelines:

- Establish a positioning context (`relative` on the parent) before placing an
  `absolute` child, so the child anchors where you intend.
- `sticky top-0` is the idiomatic sticky header or sidebar; it needs a scroll
  container and a defined offset. Verify the ancestor chain does not clip it with
  `overflow: hidden`, a frequent cause of "sticky not sticking".
- Prefer flow layout (flex or grid) over absolute positioning for structural
  layout. Reserve absolute positioning for overlays, badges, and decorative
  elements that must escape flow.

## Overflow and scroll

- Set `overflow-*` intentionally on scroll containers, and remember that an
  `overflow` value other than `visible` establishes a new scroll context that can
  break ancestor `sticky` behavior and clip focus rings.
- For horizontal scrollers, pair `overflow-x-auto` with a nowrap flex row. Add
  scroll-snap utilities for carousels where snapping improves usability.
- Keep an eye on nested scroll containers; more than one vertical scroll region on
  a page is usually a layout smell.

## Aspect ratio

Use `aspect-*` (for example `aspect-video`, `aspect-square`, or an arbitrary
ratio) to reserve space for media before it loads. This prevents layout shift
(a Core Web Vitals concern; see `references/performance.md`) and keeps
thumbnails and embeds consistent without manual padding hacks.

## Z-index strategy

Ad hoc z-index values (`z-50` here, `z-[9999]` there) are a recurring source of
stacking bugs. Adopt a small, named scale as tokens and use those consistently,
for example a handful of layers: base content, sticky chrome, dropdowns,
overlays and modals, and toasts. Naming the layers (through tokens or a
documented convention) means a new overlay slots into the right layer instead of
escalating into a z-index arms race. Also remember that z-index only applies
within a stacking context; creating a stacking context (via transform, opacity,
filter, or an explicit `isolate`) can trap a child's z-index, so understand the
context before raising a number. See `references/anti-patterns.md` (utility
misuse).

## Structural layout as components

Page scaffolds (app shell, sidebar plus content, centered auth card) repeat and
have structure, so they are components, not copy-pasted utility walls. Extract a
layout component once the same scaffold appears in more than one route. This keeps
the structural utilities in one place and lets pages focus on content. See
`references/component-architecture.md`.

## What to check in a review

- Is flex vs grid chosen by problem shape, or is everything forced into one?
- Is spacing between siblings done with `gap-*` rather than repeated margins?
- Are logical properties used where RTL is or may become a requirement?
- Is there a coherent, named z-index scale, or a scatter of magic numbers and
  `z-[9999]`?
- Do sticky elements actually work, or are they clipped by an `overflow`
  ancestor?
- Is `aspect-*` used to reserve media space and avoid layout shift?
- Are repeated page scaffolds extracted into layout components?
</content>

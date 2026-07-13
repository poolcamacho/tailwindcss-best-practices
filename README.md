# Tailwind CSS Best Practices Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Install with skills](https://img.shields.io/badge/install-npx%20skills%20add-black)](https://skills.sh)
[![Built for Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-6f42c1)](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
[![GitHub stars](https://img.shields.io/github/stars/poolcamacho/tailwindcss-best-practices?style=social)](https://github.com/poolcamacho/tailwindcss-best-practices/stargazers)

A reusable [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
that turns Claude into a Principal frontend architect for Tailwind CSS. It helps
design a new Tailwind setup, review an existing one, detect anti-patterns, and
produce a concrete, tradeoff-aware improvement and migration plan, all grounded in
the current CSS-first (v4 line) architecture.

It is deliberately not a beginner tutorial and not a restatement of the docs. It
is opinionated where Tailwind's mechanics demand it (tokens as the source of
truth, the removed `@tailwind` directives, when `@apply` is the wrong tool) and
non-dogmatic everywhere else. Every recommendation comes with why it exists, when
to apply it, when not to, and the alternatives.

## What it does

- Design from scratch. Recommends the simplest setup that fits the product, team,
  and design-system maturity, from a single-brand site to a multi-brand or
  white-label platform, and explains when to graduate from one pattern to the
  next.
- Review an existing setup. Runs a 15-step audit and emits a structured report:
  executive summary; Tailwind architecture, design-system, accessibility,
  performance, maintainability, and consistency scores (1 to 10); anti-patterns
  found; immediate and long-term improvements; a migration plan; a validation
  checklist; official references; and the documentation verification date and
  verified stable version. Every recommendation carries a rationale and a
  confidence level.
- Detect anti-patterns. Long class lists, premature abstraction, excessive
  `@apply`, hardcoded colors, inconsistent spacing, duplicate utilities,
  inconsistent responsive behavior, accessibility violations, low contrast,
  excessive custom CSS, design token duplication, utility misuse, naming and theme
  inconsistencies, dead CSS, large wrappers, plugin abuse, framework assumptions,
  and deprecated features, each with a detection heuristic and a fix.
- Explain tradeoffs. Utilities vs CSS variables vs component extraction vs custom
  utilities vs plugins vs `@apply`; viewport breakpoints vs container queries;
  media vs class dark mode; single-brand vs multi-brand vs white-label token
  architecture.

## When it triggers

Starting a new Tailwind project, asking how to structure a theme, design tokens,
colors, spacing, or breakpoints, requesting a review or audit of an existing
Tailwind setup, feeling that styling is messy with long class lists, duplicated
utilities, or hardcoded colors, asking when to use `@apply`, component extraction,
custom utilities, or plugins, or asking about dark mode, container queries,
responsive design, accessibility, CSS bundle size, or migrating from Tailwind v3
to v4. It triggers even when the word "Tailwind" is not used, as long as the
styling context is clearly Tailwind.

## Contents

```
tailwindcss-best-practices/
├── SKILL.md                              # entry point: role, modes, 15-step workflow, output format
├── README.md                             # this file
├── LICENSE                               # MIT
├── references/
│   ├── installation-and-build.md         # Vite, PostCSS, CLI, framework, monorepo, content detection
│   ├── theme-and-design-tokens.md        # @theme, CSS variables, color, spacing, typography, themes
│   ├── component-architecture.md         # composition, variants, @apply guidance, custom utilities, plugins
│   ├── layout.md                         # flex, grid, container, logical props, positioning, z-index
│   ├── responsive-and-container-queries.md
│   ├── design-systems.md                 # tokens, semantic colors, naming, versioning, multi-brand, white-label
│   ├── accessibility.md                  # focus, keyboard, contrast, reduced motion, forced-colors, semantics
│   ├── performance.md                    # generated CSS, dynamic-class pitfalls, fonts, images, critical path
│   ├── dark-mode.md                      # media vs class, persistence, SSR flash prevention, multi-theme
│   ├── anti-patterns.md                  # the full catalog with detection, impact, and fix
│   ├── review-checklist.md               # the audit checklist with heuristics and fixes
│   ├── official-sources.md               # canonical docs to cite
│   └── version-verification.md           # pinned facts, method, and the run-time re-verification rule
└── examples/
    ├── saas.md                           # annotated setups, one per archetype
    ├── enterprise-dashboard.md
    ├── marketing-website.md
    ├── e-commerce.md
    ├── multi-brand-platform.md
    ├── white-label-application.md
    ├── component-library.md
    └── design-system.md
```

Claude loads `SKILL.md` when the skill triggers, then pulls in the specific
reference or example it needs, so the deep material stays out of context until it
is relevant.

## Design principles

1. Fit over dogma. No single setup is presented as universally correct.
   Recommendations are calibrated to product, team, and design-system maturity.
2. Explain the why. Every recommendation states its rationale, when it applies,
   when the opposite is correct, and the tradeoffs.
3. Current and verifiable. The skill instructs Claude to confirm the latest stable
   version and feature stability against the official docs at run time, records the
   verification date, and falls back honestly when docs are unavailable.
4. Framework-agnostic. Guidance applies to SvelteKit, React, Next.js, Vue, Nuxt,
   Astro, SolidStart, Angular, Laravel, and Rails, with framework-specific notes
   kept brief and clearly marked.
5. Evidence-based reviews. Findings cite real paths and class strings, are ordered
   by impact, and scores are anchored to a rubric, not vibes.

## Conventions targeted

The current CSS-first Tailwind (v4 line): `@import "tailwindcss";`, design tokens
in `@theme` exposed as CSS custom properties, automatic content detection with
`@source`, the first-party Vite and PostCSS integrations and the standalone CLI,
built-in container queries, and dark mode via `prefers-color-scheme` or a class
strategy. Removed and deprecated patterns (the `@tailwind` directives, the
JS-config-first workflow as default) are flagged rather than recommended.

## Official documentation

- Docs: https://tailwindcss.com/docs
- Blog: https://tailwindcss.com/blog
- v4 announcement: https://tailwindcss.com/blog/tailwindcss-v4
- Upgrade guide: https://tailwindcss.com/docs/upgrade-guide
- Source: https://github.com/tailwindlabs/tailwindcss

## Installation

Install with the [skills](https://skills.sh) CLI, which works across Claude Code
and other agents:

```bash
npx skills add poolcamacho/tailwindcss-best-practices
```

The command clones this repo, detects the skill from `SKILL.md`, and lets you
choose which agents to install it into.

You can also install it manually by copying the `tailwindcss-best-practices`
folder into your agent's skills directory (for Claude Code, `.claude/skills/`).

## Usage

Once installed, ask naturally, for example "review my Tailwind setup", "how should
I structure my design tokens?", "when should I use @apply?", or "design a
multi-brand theming architecture for my app". The agent will consult this skill
and respond as an architect, using the report format for reviews.

## License

Released under the [MIT License](LICENSE). Free to use, adapt, and redistribute
with attribution.
</content>

---
name: impeccable
description: "Frontend design skill that makes AI output distinctive, not generic. Use when: (1) building web UI/components/pages, (2) user asks to audit/critique/polish design, (3) any frontend design work requiring high quality. Commands: /audit, /critique, /normalize, /polish, /distill, /clarify, /optimize, /harden, /animate, /colorize, /bolder, /quieter, /delight, /extract, /adapt, /onboard, /typeset, /arrange, /overdrive, /teach-impeccable."
homepage: https://impeccable.style
license: Apache 2.0
metadata:
  openclaw:
    emoji: "🎨"
---

# Impeccable - Distinctive Frontend Design

Create distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics. 基于 [pbakaus/impeccable](https://github.com/pbakaus/impeccable) 项目，适配 OpenClaw 平台。

## Context Gathering (REQUIRED)

Design skills produce generic output without project context. Before any design work:

1. **Check current instructions**: If loaded instructions already contain **Design Context**, proceed.
2. **Check .impeccable.md**: Read `.impeccable.md` from project root if it exists.
3. **Run /teach-impeccable**: If no context found, run this command to gather design context first.

**Required context**:
- Target audience
- Use cases
- Brand personality/tone

## Commands

| Command | Purpose |
|---------|---------|
| `/teach-impeccable` | One-time setup: gather design context, save to `.impeccable.md` |
| `/audit [target]` | Technical quality checks (a11y, performance, responsive) |
| `/critique [target]` | UX design review: hierarchy, clarity, emotional resonance |
| `/normalize [target]` | Align with design system standards |
| `/polish [target]` | Final pass before shipping |
| `/distill [target]` | Strip to essence, remove complexity |
| `/clarify [target]` | Improve unclear UX copy |
| `/optimize [target]` | Performance improvements |
| `/harden [target]` | Error handling, i18n, edge cases |
| `/animate [target]` | Add purposeful motion |
| `/colorize [target]` | Introduce strategic color |
| `/bolder [target]` | Amplify boring designs |
| `/quieter [target]` | Tone down overly bold designs |
| `/delight [target]` | Add moments of joy |
| `/extract [target]` | Pull into reusable components |
| `/adapt [target]` | Adapt for different devices |
| `/onboard [target]` | Design onboarding flows |
| `/typeset [target]` | Fix font choices, hierarchy, sizing |
| `/arrange [target]` | Fix layout, spacing, visual rhythm |
| `/overdrive [target]` | Add technically extraordinary effects |

**Command combinations**: `/audit /normalize /polish blog`

## Design Direction

Commit to a BOLD aesthetic direction:
- **Purpose**: What problem does this solve? Who uses it?
- **Tone**: Brutally minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, etc.
- **Differentiation**: What makes this UNFORGETTABLE?

## Anti-Patterns (NEVER DO)

### Typography
- ❌ Inter, Roboto, Arial, Open Sans, system defaults
- ❌ Monospace as lazy shorthand for "technical"
- ❌ Large icons with rounded corners above headings

### Color
- ❌ Gray text on colored backgrounds (use tinted shade instead)
- ❌ Pure black (#000) or pure white (#fff)
- ❌ AI color palette: cyan-on-dark, purple gradients, neon accents
- ❌ Gradient text for "impact"

### Layout
- ❌ Wrap everything in cards
- ❌ Nest cards inside cards
- ❌ Identical card grids repeated endlessly
- ❌ Hero metric layout (big number + small label + gradient)
- ❌ Center everything

### Motion
- ❌ Bounce/elastic easing (feels dated)
- ❌ Animate layout properties (use transform/opacity only)

### Visual
- ❌ Glassmorphism everywhere
- ❌ Rounded elements with thick colored border on one side
- ❌ Sparklines as decoration
- ❌ Generic drop shadows

## Reference Guides

Consult these for deep expertise:

- [typography.md](reference/typography.md) — Type systems, font pairing, modular scales
- [color-and-contrast.md](reference/color-and-contrast.md) — OKLCH, tinted neutrals, dark mode
- [spatial-design.md](reference/spatial-design.md) — Spacing systems, grids, hierarchy
- [motion-design.md](reference/motion-design.md) — Easing curves, staggering, reduced motion
- [interaction-design.md](reference/interaction-design.md) — Forms, focus states, loading patterns
- [responsive-design.md](reference/responsive-design.md) — Mobile-first, container queries
- [ux-writing.md](reference/ux-writing.md) — Button labels, error messages, empty states

## The AI Slop Test

If you showed this interface and said "AI made this," would they believe you immediately? If yes, that's the problem. A distinctive interface should make someone ask "how was this made?" not "which AI made this?"
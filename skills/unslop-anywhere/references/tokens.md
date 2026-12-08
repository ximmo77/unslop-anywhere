# Tokens

Starting values shared by every medium. When the work already has a good system, keep its values and fix only how they are used. The neutral ramps and type families are adapted from the tokens in the original unslop.

## Spacing scale

Screens, in px: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128

Print, in pt: 4, 8, 12, 16, 24, 32, 48

- Inside a control or a table cell: 4 to 12
- Between related items, like list rows: 2 to 8
- Between groups: 12 to 24
- Between sections: 32 to 64 on screens, 16 to 24pt on paper

## Neutral ramps

Pick the tint from the world in the direction. Graphite for anything technical or used for hours, warm for paper, food, craft and people, ink for night, water and sky. Keep saturation very low, so no surface reads as a color.

### Light

| Role | Graphite | Warm | Ink |
| --- | --- | --- | --- |
| Page | #fafafa | #f7f4ee | #f5f7fa |
| Card | #ffffff | #fdfbf7 | #ffffff |
| Raised, like an input or code block | #f4f4f5 | #efe9df | #eceff4 |
| Hairline | primary text at 8% | primary text at 8% | primary text at 8% |
| Primary text | #171717 | #1f1b16 | #111827 |
| Secondary text | #525252 | #5e554a | #4b5565 |
| Muted text | #737373 | #7b7266 | #6b7487 |

### Dark

| Role | Graphite | Warm | Ink |
| --- | --- | --- | --- |
| Deepest, like a sidebar | #0f0f10 | #12110f | #07080d |
| Page | #141415 | #161513 | #0b0d14 |
| Card | #19191b | #1c1a18 | #11141c |
| Raised | #232325 | #262421 | #1a1e28 |
| Hairline | primary text at 8% | primary text at 8% | primary text at 8% |
| Primary text | #ededed | #efe9de | #eef0f5 |
| Secondary text | #a1a1a6 | #aaa398 | #a3a9b8 |
| Muted text | #85858b | #8a847a | #7a8296 |

Muted text is for meta and captions and stays near 4.5:1 on its surface.

Semantic colors: positive #16a34a on light and #4cc38a on dark, negative #dc2626 on light and #e5484d on dark.

## Accent

- Keep a real brand color as the accent.
- Without one, take it from the world: amber, coral or ember for warm worlds, cobalt, teal or sky blue for cool ones, moss or sage for natural ones. Avoid the purple-to-blue family unless the brand is purple.
- Text on or in the accent reaches 4.5:1. The accent covers a few percent of a view.

## Type families

All free. Pick by the character in the direction, and use system fonts when the output cannot embed fonts.

| Character | Text and interface | Optional partner |
| --- | --- | --- |
| Precise, technical, calm | Geist, Inter, IBM Plex Sans | Geist Mono, IBM Plex Mono, JetBrains Mono |
| Warm, friendly, human | Instrument Sans, DM Sans, Figtree | Instrument Serif or Newsreader for large titles |
| Editorial, literary | Source Serif, Newsreader for long text | Inter or Instrument Sans for labels |
| Playful, bold | Space Grotesk, Bricolage Grotesque | a mono for small labels |

System stacks when nothing can be loaded: `"Segoe UI", system-ui, sans-serif` with `Consolas, monospace` on Windows, `-apple-system, system-ui, sans-serif` with `ui-monospace, Menlo, monospace` on Apple platforms.

## Type scale

| Use | Screen | Print | Slides |
| --- | --- | --- | --- |
| Meta, captions, table text | 12 to 13px | 8.5 to 9pt | 14pt |
| Body | 14 to 16px | 10 to 11pt | 20 to 24pt |
| Section heading | 18 to 20px | 12 to 13pt | 28pt |
| Page or slide title | 28 to 36px | 18 to 22pt | 32 to 44pt |
| Hero headline | 56 to 72px | not used | 54 to 72pt |

Weights 400 and 500, 600 at most. Line height 1.4 to 1.5 for body, 1.1 to 1.25 for titles. Letter spacing 0 under 16px, display text from 40px may go to -0.02em.

## Radius

| Element | Radius |
| --- | --- |
| Inline code, tag, keycap | 4 |
| Input, button, row | 8 to 10 |
| Card, code block, callout | 8 to 16 |
| Panel or window | 14 to 20 |

Nested radius: inner equals outer minus the padding between them, never below 4.

## Depth

- Light: `0 1px 2px rgba(0,0,0,0.05)` for small things, `0 8px 24px rgba(0,0,0,0.06)` for floating ones. In print, none.
- Dark: surface steps and hairlines instead of shadows.

## Motion

One curve, `cubic-bezier(0.22, 1, 0.36, 1)`. Hover and press 120 to 180ms, menus 160 to 220ms, entrances 300 to 500ms, stagger 40 to 60ms for at most six items.

---

Part of unslop-anywhere, adapted from unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0. Keep this credit in copies and adaptations.

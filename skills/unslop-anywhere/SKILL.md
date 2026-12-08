---
name: unslop-anywhere
description: Removes the machine-made look from anything an agent produces, not only UI. Audits for the usual tells, sets a direction from the purpose and the reader, then fixes structure, words, spacing, type, color, visuals and motion for the medium at hand. Use when the user asks to unslop, de-AI, polish or clean up output so it stops reading or looking generated, for web and app UI, documents, PDFs, reports, handouts, slides, charts, emails, READMEs, commit messages, chat answers, diagrams and images. Also use while making any artifact people will read, so it comes out right the first time. Adapted from unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
license: CC-BY-4.0
metadata:
  based-on: https://github.com/heydamir/unslop
  original-author: Damir Sokolovsky (@heydamir)
---

# Unslop anywhere

This skill is an adaptation of [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), who started the Unslopping series on X. The original fixes AI-looking interfaces. This version carries the same method to every kind of output. Both are licensed under CC BY 4.0, so keep this credit in any copy or adaptation. What changed is listed in [CREDITS.md](../../CREDITS.md).

Slop is output where nobody made a decision. It spreads emphasis everywhere, glow on every surface, bold in every sentence, an emoji on every bullet, "crucial" in every paragraph, so nothing stands out. And it fits any product and any reader, because it was written for none.

Craft makes the decisions. The frame stays quiet, one or two places carry the weight, and a small detail shows that this thing was made for this purpose. Unslopping keeps what the work says and changes how it says it.

## What good looks like

- **The point comes first.** The reader sees the answer, the action or the result before any context.
- **Quiet frame.** Headings, borders, labels and navigation use neutral tones, normal weights and plain words. They organize, they do not compete.
- **One bright place.** Each screen, page, slide or answer has one or two moments that carry the color, the detail and the reader's attention, like the key number, the command to run, the diagram that explains the mechanism or the decision to make.
- **Specific, not generic.** Every sentence and every visual could only belong here. Swap in another product or topic and it would stop fitting.
- **True material.** Numbers, quotes, sources, screenshots and data are real or clearly marked as examples. Nothing is invented to fill space.

## Two modes

- **Fix mode.** Someone hands you an existing screen, document, deck or text. Audit first, propose a direction, and wait for an answer before large changes.
- **Make mode.** You are producing the thing right now, like a report, a PDF or a README. Apply the direction and passes as you write and check against the signs before you hand it over. No separate audit or wait is needed.

## Run it

1. **Name the medium.** Most work mixes several, like a PDF with charts and code. Read the reference for each one before you start.

   | Medium | Reference |
   | --- | --- |
   | Any text: answers, emails, reports, docs, captions | [references/writing.md](references/writing.md) |
   | Documents, PDFs, handouts, anything printed | [references/documents.md](references/documents.md) |
   | Slides and decks | [references/slides.md](references/slides.md) |
   | Charts, tables of figures, dashboards | [references/charts.md](references/charts.md) |
   | Web and app interfaces | [references/ui.md](references/ui.md) |
   | Code comments, commits, pull requests, READMEs, CLI output | [references/code.md](references/code.md) |

   Shared values like spacing, neutral ramps and type sizes are in [references/tokens.md](references/tokens.md).

2. **Look at it as the reader will.** Render a screen, a PDF page or a slide to an image and look at it. Read text at the reader's pace, on the reader's device. Judge what people see, not only the source.
3. **Audit.** Go through [references/signs.md](references/signs.md) and the signs in the medium's reference. Write one line per sign, with where it lives.
4. **Decide how much to change.**
   - **Heavy slop**, signs in most groups. Run every pass.
   - **Light slop**, mostly crafted with a few signs. Fix only what the audit found, keep the existing voice, palette, type and layout, and put bigger ideas in the report as suggestions.
   - **No slop.** Say so and suggest at most three small refinements with exact values. Change nothing unless the user agrees.
5. **Set the direction.** Write the five lines below. In fix mode, show the audit and the direction and stop until the user answers, unless they already said to just do it.
6. **Fix in passes, in order.** Finish one pass across the whole piece before the next. Skip passes that do not apply, since prose has no color and a PDF has no motion.
7. **Check.** Run the checklist at the end, render again and compare with the audit. Anything still on the list gets fixed. Render at most three times per run.
8. **Report** the direction, a line or two per pass about what changed, and any claim you removed or need confirmed.

## Direction

Five short lines, taken from the work itself, never from a trend.

- **Purpose.** What this has to get done, in one plain sentence.
- **Reader.** Who reads or uses it, what they already know, and where, like a phone, a printout, a terminal or a projector.
- **Character.** Two or three concrete words, like `calm, exact, a little warm` or `direct, practical, patient`. Clean, modern, sleek, minimal, premium, professional, engaging and comprehensive are not allowed, because they describe every template.
- **Moment.** The one or two places that carry the weight, chosen from the content. Write what they are.
- **Signature.** One small detail only this piece would have, used consistently. A "done when" line under every step of a setup guide, a status dot in a monitoring tool, the source under every figure in a report. One detail, not five.

If there is a real brand, like a logo, a color, a typeface or an established voice, keep it and build around it. Hue-to-hue gradients, sparkles and glow do not count as brand unless the user says so.

## 1. Structure

- Lead with what the reader needs first: the answer, the action, the result. Context and reasoning follow.
- Order by the reader's task, not by the order in which the work was done.
- Headings only when the reader will scan, usually three or more sections. A short answer has none.
- Lists for parallel items and steps, prose for reasoning. No list of full paragraphs, no list with one item, no nesting deeper than two levels.
- Numbered steps are one bounded action each, with a check that tells the reader the step worked.
- Remove the announcement at the start and the recap at the end. Remove sections that exist only because templates have them, like Overview, Key takeaways and Conclusion on a short piece.
- Length follows content. A piece is done when the reader has what they need.

## 2. Words

- Specific nouns, verbs and numbers instead of adjectives and adverbs. `Cuts build time from 9 to 4 minutes`, not `dramatically improves performance`.
- No hype, filler or stacked hedges. The lists are in [references/writing.md](references/writing.md).
- No exclamation marks, and no emoji as decoration or bullets.
- One name per thing. If it is a server in the first paragraph, it is not a node, a host and an instance later.
- Short strings, like headings, labels, buttons and captions, end without a period. Paragraphs keep their periods.
- Sentence case for headings and labels.
- Claims that cannot be checked, like `trusted by thousands` or `10x faster`, stay only if the user confirms them, quiet and specific. Otherwise they go. List them in the report.
- Never invent data, quotes, sources, names or features. Example data looks plausible and is marked as an example where it could be mistaken for real.

## 3. Spacing and rhythm

- On screens everything sits on a 4px grid. On paper use multiples of 4pt or a baseline grid.
- Same thing, same size. Rows share one height, cards share one padding, list items share one gap.
- Space shows grouping. Space inside a group is smaller than space between groups.
- Things line up on a few edges. Numbers align right in one column.
- In text, rhythm means short paragraphs of varied length, no walls of text and no paragraph that is a single bolded line for drama.

## 4. Type

- One family for text and interface, plus at most one partner, a mono for code and figures or a display face for large titles. Keep a family that is part of a real brand.
- A few sizes from a scale. Weights 400 and 500, 600 at most for rare emphasis. Hierarchy comes from size and color, not from heavy weight.
- No uppercase labels with wide tracking. No italic for emphasis. No negative tracking on small text.
- Bold marks at most one phrase in a paragraph, the one a skimming reader must not miss. Never whole sentences, never every list lead.
- Numbers use one format, tabular figures and the reader's locale, like `1.234,5` in German and `1,234.5` in English.

## 5. Color

- One neutral ramp, faintly tinted toward the world of the piece, for backgrounds, surfaces, borders and text. Three text roles: primary, secondary, muted.
- One accent, used rarely, for the primary action, the selection or the one figure that matters.
- Semantic colors only carry meaning, like green for a good change and red for an error, toned to sit inside the palette.
- No hue-to-hue gradients, gradient text, colored glows, colored shadows, color blobs or neon borders. Borders are hairlines at 6 to 10% of the text color.
- Anything that may be printed still works in grayscale. Do not let color be the only carrier of meaning.

## 6. Visuals

- Every image, icon and diagram shows something true about the subject. Decorative filler goes: glossy blobs, orbs, robots, glowing brains, circuit lines, handshakes, lightbulbs, rockets.
- Diagrams show the real mechanism with real names, like the actual hosts, addresses and arrows of a network, not generic boxes labeled `Service A`.
- Icons come from one line set at one size and one stroke, in the color of their text role. Emoji used as icons become line icons or nothing.
- No text, fake buttons or fake logos baked into images. Real text stays real text.
- One visual where it helps beats one visual per section.

## 7. Motion

Only for screens. Remove looping pulses, shimmer, breathing glows, parallax, bouncy springs, `transition-all` and hover scaling on cards. Keep motion that explains something: a quick color change on hover, a small press, a menu that fades in, a number that tweens. Animate color, opacity and transform only. Details are in [references/ui.md](references/ui.md).

## Do not

- Do not change what the work says: facts, meaning, scope, the order of sections and the product's name stay, unless the user asks.
- Do not invent features, claims, data, sources or quotes.
- Do not replace removed decoration with new decoration, or swap one trend for another, like glass, grain, neon or bento grids.
- Do not flatten a real voice into the same neutral tone for everything. Remove the tells, keep the person.
- Do not give everything the same look. The direction decides.

## Checklist

- [ ] The direction is written and every pass follows it
- [ ] The first line, screen, page or slide says what to do or what is true
- [ ] No announcement at the start, no recap or pleasantry at the end
- [ ] No hype words, filler phrases, stacked hedges or exclamation marks
- [ ] No emoji used as decoration, bullets or icons
- [ ] One name per thing, one number format, the reader's locale
- [ ] Bold, color and the accent each mark one or two things, not everything
- [ ] Spacing on the scale, equal things equal, groups visibly grouped
- [ ] One type family plus at most one partner, weights 400 to 600, sentence case, no tracked uppercase labels
- [ ] No hue gradients, gradient text, glows, colored shadows or blobs
- [ ] Every visual shows something true, no filler, no text baked into images
- [ ] Every claim is real and checkable, or marked as an example, or removed
- [ ] Rendered output checked as the reader sees it, every page or screen
- [ ] Template check: if you swapped the subject for another one, would this still fit? If yes, push the direction harder in the words, the moment and the signature

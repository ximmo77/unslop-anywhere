# Web and app interfaces

For dashboards, apps, landing pages and any screen built in HTML, CSS, React, Tailwind or similar. This is a condensed form of the interface passes in the original [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky. For the full UI method, with visual references, live-site snapshots, story videos and the right-to-left and CJK rules, use the original skill.

## Look first

Find the files that render the screen. Run it or open it and take a screenshot, so you judge what people see. With only a screenshot, rebuild the screen as one static HTML file and treat it as the original.

## Spacing

- 4px grid for margins, paddings, gaps and fixed heights. 2px nudges only inside small controls.
- Equal things equal: one row height and gap per list, one padding per card row.
- Padding by density: compact panels and sidebars about 16, cards 20 to 24, page edges 24 to 32.
- Navigation rows 32 to 36 tall with 2 to 4 between them. A section label sits about 24 below the previous group and 8 above its own items.
- Replace one-off values like `mt-[13px]` with steps from the scale.

## Color

- One neutral ramp for surfaces, borders and text. In apps the surfaces stay close to grey, because people look at them for hours. Landing pages may tint further toward the world.
- Three text roles. One accent, used rarely, with 4.5:1 contrast for text on it or in it.
- On dark themes, depth from surface steps and hairlines. On light themes, small soft neutral shadows.
- A gradient only as a small tone shift inside one neutral.

## Icons

- One line icon set, the project's own or lucide, at 16 or 18px with a 1.5 stroke, in the text role color.
- A fixed icon box width and an 8 or 10 gap to the label, so labels align.

## Copy

- Headlines say what the product does for whom, with facts already on the page.
- No greeting headlines like `Welcome back, Sam! 👋`. Use the page or period name.
- Short labels, `Search` and not `Search anything...`.

## Type

- One interface family plus at most one partner. A default nobody chose may be swapped for one that fits the character.
- Weights 400 and 500, 600 at most. Sentence case. Tabular figures.

## Layout

- Keep the sections and their order.
- Apps keep app proportions: a sidebar of 240 to 280, fluid content capped around 1440 to 1600. Never squeeze an app into a narrow centered column.
- Landing heroes: a full-width scene with text on its calm area and the product view rising from the bottom, or an asymmetric split with the visual at least half the width. Avoid everything stacked and centered.
- One primary action and at most one secondary. Quiet navigation: logo, links, one button, log in as a text link.
- The first screen fills the viewport without a dead empty band.

## Details

- Nested radius: inner equals outer minus the padding, never below 4. Controls 8 to 10, cards 12 to 16, panels 14 to 20. Not everything is a pill.
- Counts and meta as quiet text, shortcuts as keycaps.
- Active state as a surface step with a hairline. A visible focus ring.
- Charts follow [charts.md](charts.md).

## Visuals

- Show the product: a preview built in code with plausible data, carrying one moment like a rendered object or a rich chart.
- Generated images mainly for landing heroes, empty states and onboarding. Ask before any paid generation.

## Motion

- Remove looping pulses, pings, shimmer, breathing glows, parallax, floating elements, `transition-all`, bouncy springs and hover scaling on cards.
- Keep explaining motion: a 120 to 180ms color change on hover, a 0.97 to 0.98 press, a menu that fades and rises a few pixels, a number that tweens.
- Animate color, background, border, opacity and transform only. One easing curve, like `cubic-bezier(0.22, 1, 0.36, 1)`. At most one short entrance on load.

## UI signs to add to the audit

- Purple-to-blue gradients on the active nav item, buttons or cards
- Glowing pills for counts, plans and shortcuts
- `PRO`, `New ✨` and `Beta 🚀` badges
- A pill badge above the hero headline, like `✨ Introducing X 2.0`
- Three or more buttons in the hero, or avatar rows and stars under them
- Feature cards each with an emoji, a bold title and a vague line
- A logo as a gradient tile with a sparkle, or a glossy orb

---

Part of unslop-anywhere, adapted from unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0. Keep this credit in copies and adaptations.

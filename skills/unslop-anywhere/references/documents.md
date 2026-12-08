# Documents and print

For documents, PDFs, reports, handouts, guides, worksheets and anything that may be printed. Read [writing.md](writing.md) as well.

## First page

- The title says what this is, in plain words. A subtitle says for whom or for what setup.
- Right under it, the one thing the reader must do or know first.
- No cover page with a stock image for a document under ten pages. No table of contents under five pages.
- An overview helps when the reader will work through it over time, like a row of steps with their durations.

## Page

- A4 or Letter as the reader uses. Margins 16 to 25mm.
- Line length 60 to 80 characters for running text. Wide pages get two columns or a narrower text block, not 140-character lines.
- Body 10 to 11pt for print, line height 1.4 to 1.5. Captions and table text 8.5 to 9pt, never below 8pt.
- Headings by size and spacing. 600 at most, never 700 to 900.
- Page numbers in the footer for anything longer than two pages. No `Confidential` or watermark unless it is real.

## Tables

- Hairlines between rows, no full grid, no zebra stripes in several colors.
- Header in the secondary text color at normal or 600 weight.
- Text aligns left, numbers align right in tabular figures, units in the header.
- One table per idea. If a table needs a legend to be understood, it needs a simpler design.

## Code and commands

- Monospace, on a neutral surface with a hairline, at 8.5 to 9pt.
- Exactly what the reader types, with placeholders marked, like `<WAN-IP>`.
- A code block never splits across pages. Keep it with the sentence that introduces it.
- Long lines wrap with the language's own continuation, like a backtick in PowerShell or a backslash in a shell, instead of wrapping mid-argument.

## Procedures

- Numbered steps grouped into phases of at most five, each phase with a time estimate.
- Checkboxes the reader can tick on paper.
- A `Done when` line at the end of each phase that says what the reader should see.
- A short table of what can go wrong, with cause and fix, at the end, not scattered through the steps.

## Callouts

- At most one per page, in one style: a neutral surface, a hairline and a thin accent edge.
- Only for the thing the reader would otherwise get wrong.

## Page breaks

- No heading alone at the bottom of a page. No code block or table split across pages.
- Keeping blocks together can leave pages half empty. Look at every rendered page and move breaks until each page is reasonably full.
- In HTML to PDF: `@page` for size and margins, `print-color-adjust: exact` so surfaces print, `break-inside: avoid` on blocks, `break-before: page` only where a new part really starts.

## Color in print

- Works in grayscale. The accent still reads as darker than the body text.
- Surfaces light enough to print without heavy toner, like 3 to 6% of the text color.

## Check before handing over

- Render every page to an image and look at it.
- Every page has content where it should, no empty or almost empty pages.
- Every value the reader must type is correct and consistent with the rest of the document.

---

Part of unslop-anywhere, adapted from unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0. Keep this credit in copies and adaptations.

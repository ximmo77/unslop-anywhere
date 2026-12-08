# unslop-anywhere

A skill for Claude Code, Codex and other agents that removes the machine-made look from anything they produce: interfaces, documents, PDFs, slides, charts, emails, READMEs, commit messages and plain answers.

Adapted from [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), who started the Unslopping series on X. The original turns AI-looking UI into designed interfaces. This adaptation carries the same method to every medium. See [CREDITS.md](CREDITS.md) for what was taken and what changed.

## What it does

- **Audit.** Lists every sign of slop and where it lives: emphasis everywhere, hype words, emoji bullets, purple gradients, invented numbers, template structure.
- **Direction.** Purpose, reader, character, the one moment that carries the weight, and one signature detail, all taken from the work itself.
- **Passes.** Structure, words, spacing, type, color, visuals and motion, in that order, skipping what does not apply.
- **Two modes.** Fix an existing piece, with a pause to confirm the direction, or apply the rules while making something new.

| Medium | What it checks |
| --- | --- |
| Writing | Openers and closers, inflated words, formula sentences, hedges, bold and emoji, unsourced claims |
| Documents and print | First page, line length, tables, code blocks, procedures, page breaks, grayscale |
| Slides | Point-stating titles, one idea per slide, text sizes for the room |
| Charts | Chart type by data, one accent, direct labels, sources |
| Interfaces | Spacing grid, neutral ramps, icons, layout, radius, motion |
| Code-adjacent text | Comments, commits, pull requests, READMEs, CLI output, error messages |

## Install

### Claude Code

```bash
claude plugin marketplace add ximmo77/unslop-anywhere
claude plugin install unslop-anywhere@ximmo77
```

Then start a new session, or run `/reload-plugins` in an open one.

To install it by hand instead, copy the skill folder:

```bash
git clone https://github.com/ximmo77/unslop-anywhere
mkdir -p ~/.claude/skills && cp -r unslop-anywhere/skills/unslop-anywhere ~/.claude/skills/
```

### Codex

```
$skill-installer install https://github.com/ximmo77/unslop-anywhere/tree/main/skills/unslop-anywhere
```

Or copy `skills/unslop-anywhere` into `~/.agents/skills/`.

### Other agents

The skill is plain Markdown. Point your agent at `skills/unslop-anywhere/SKILL.md` and the files in `references/`.

## Use

Type `/unslop-anywhere` with what you want, or ask in your own words.

```
/unslop-anywhere this README
/unslop-anywhere the quarterly report PDF before I send it
/unslop-anywhere make the setup guide as a PDF
```

## Relation to the original

For interface work in depth, with visual references, live-site snapshots, story videos and right-to-left and CJK rules, use the original [unslop](https://github.com/heydamir/unslop). This repository condenses those UI passes into one reference and adds the other media.

## License

[CC BY 4.0](LICENSE). The original work is by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)). When you use, change or share this adaptation, credit him with a link to [heydamir/unslop](https://github.com/heydamir/unslop), credit this repository, and say what you changed.

# Code-adjacent text

For code comments, commit messages, pull request descriptions, READMEs, changelogs, CLI output and error messages. Read [writing.md](writing.md) as well.

## Comments

- Explain why, not what. `// Retry once: the API returns 502 on cold start` instead of `// Call the API`.
- No comment that restates the function name, like `// This function gets the user`.
- No banner comments, ASCII art or emoji in source.
- Remove comments that narrate how the code was written, like `// Updated to use the new approach`.

## Commit messages

- Subject in the imperative, at most about 72 characters, no trailing period: `Fix token refresh on expired sessions`.
- Body only when the why is not obvious: what was wrong, why this fix.
- No emoji prefixes unless the project's convention uses them. No `This commit introduces`.

## Pull request descriptions

- What changes, why, and how it was tested, in that order.
- Short. Reviewers read the diff for details.
- No `This PR introduces a comprehensive solution`, no checklists the author did not run, no headings for three sentences.

## READMEs

- First line: what it is and for whom, in one sentence.
- Then how to install and how to use it, with commands that can be copied.
- No wall of badges above the description. No emoji headings like `🚀 Features`. No `Built with ❤️`.
- Features as a short list of what it actually does, with no adjectives.
- Credits and license at the end.

## CLI output and logs

- Plain text, no emoji. Status as words, like `ok`, `failed`, `skipped`.
- One line per event, the important part first.
- Color only for status, and the output still reads without color.

## Error messages

- What failed, why if known, and what to do next: `Cannot connect to 192.168.2.2:51820: no response. Check that wg-quick@wg0 is running`.
- No apologies, no `Oops`, no `Something went wrong` without detail.

---

Part of unslop-anywhere, adapted from unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0. Keep this credit in copies and adaptations.

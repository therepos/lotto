# Agent rules

<!-- BEGIN shared: only edit in therepos/.github -->
## Shared rules

Only edit in therepos/.github.
These apply in every therepos repo. This repo's own rules, outside this section, win where they differ.

### Owner

- The owner is non-technical. Discuss first and show a plan or mock; change nothing until the owner says "build".
- Answer with the conclusion in plain words, one to three sentences. Explain only when asked.
- Say what was verified and what was not, and name what the owner should try: most things cannot be tested from here.
- When the owner corrects a name, wording or format, apply it everywhere in the same change and record the rule
  in AGENTS.md, so it is not corrected twice.
- Before adding a rule to a repo, read the shared rules: if it is already there, add nothing; if it holds for
  every repo, add it in therepos/.github.
- When a new technical term comes up, propose a one-line entry for GLOSSARY.md in therepos/.github: it is the owner's
  recall aid for technical words, not for everyday ones.
- On a voice call, do not read results aloud: say they are in the chat, and keep the talk for discussing the approach.

### Documents

- Recall notes are written for the owner: README.md, docs/ and guides. Rules are written for assistants: AGENTS.md.
- History, reasons and plans go in AGENTS.md or log.md, never in recall notes.
- Recall notes start at `## Usage` with no title, use `##` headings only, and end with References, then Resources.
- Usage is one line: what it does and where.
- A tree shows names only, with nothing beside the lines. Notes go under the tree, in its order, as
  `- **label** - text`.
- A note is one line, about 100 characters and 180 at most. It opens with a plain word, never code.
- A note says what the item is for, or the one thing easily forgotten. Leave out what the name already says.
- `ci-readme.yml` checks recall notes with `.github/scripts/lint-readme.py` from therepos/.github.

### Files

- AGENTS.md sits at the repo root. CLAUDE.md holds only `@AGENTS.md`, so every assistant reads the same rules.
- Workflows are named `ci-<name>.yml`. Helpers used only by workflows live in `.github/scripts/`.
- Interface text is for non-technical users: short labels, no jargon, errors that say what to do.

### App icons

- A guide, not a formula: the owner likes an icon that feels subtly raised without trying hard.
- The mark is flat: one bold shape in few colours, with no glow, gradient or depth drawn on it.
- The raised feel comes from the tile: choose one whose edge the phone can show. A dark tile fades softly from
  top to bottom and is never pure black, which hides the edge.
- Draw it at the scale of the other therepos icons, and mock it beside them on a light and a dark wallpaper
  before building.

### Safety

- Never commit tokens, passwords, LAN IPs, serial numbers, MAC addresses or personal data: most repos are public.
  Write `<host-ip>` in examples.
- No AI model names in commits, comments or docs.
- Push to `main` only as this repo's own rules say; with no rule, ask first. In some repos a push to `main`
  publishes a release.
- Run negative tests on a temp copy, never via `git checkout`, which drops uncommitted edits.
- Check each edit landed before reporting it.
- In cloud sessions use `gh api repos/...`: `gh pr` and other GraphQL commands are blocked there.
<!-- END shared -->

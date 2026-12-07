## Project

Rust workspace (engine, graphics, game, runner) for an open-world RPG on a custom headless engine.

## Current phase

Phase 00: `docs/phases/00-workspace-determinism.md`. Read before planning, picking up a ticket, or judging whether work is in scope. Changes outside its Boundaries need a human.

Vision: `docs/VISION.md`. Read only when drafting or revising a phase.

## Testing

Rules that must hold for every input get a property test.

## Sprites (pixelgen)

Sprites and palettes are [pixelgen](https://github.com/albizures/pixelgen) format 1 files. The pixelgen Project root is `assets/`, with `pixelgen.profile` there (both arrive in phase 02).

- `pixelgen` must be on PATH. If it isn't, install it from a pixelgen checkout: `pnpm install && pnpm build && pnpm add -g link:.` (Node 24+).
- Sprite pixels change only through `pixelgen` commands (`set`, `fill`, `replace`, `move`, `new`, `resize`); edit header lines, palettes and the profile as text.
- Run `pixelgen --help` for the commands.

## Agent skills

### Issue tracker

Issues live in GitHub Issues on `albizures/manyland` (`gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), applied as GitHub labels. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Project

Rust workspace for an open-world RPG on a custom headless engine. Each phase ships a small phase game on the way (`GLOSSARY.md`).

## Current phase

Phase 01: `docs/phases/01-live-play-escape.md`. Roadmap and the phase game checklist: `docs/phases/README.md`.

## Layout

Crates and their dependency rules: ADR-0002. Phase 01 moves to this layout; until it lands, `crates/game` (Square) is the only game.

- `crates/engine`, `crates/graphics`: shared libraries.
- `games/<name>/`: one crate per phase game, with its goldens in `golden/` (`win-*`, `lose-*` replays, each with `.dump` and `.text`) and its `PLAYING.md`. Rules live in `docs/games/<name>.md`.
- `crates/runner`: the terminal host library, one binary per game in `src/bin/<name>.rs`, the list of games, and the golden test.

## Commands

- `cargo test`: every check, including clippy and the determinism bans. `BLESS=1 cargo test` rewrites golden outputs; read the `.text` diff before keeping it.
- `cargo run --release --bin <game>`: play a game in the terminal (needs 80x24).
- `scripts/package <game>`: build `dist/<game>-<commit>.tar.gz` for publishing. Publishing is the user's act.

Vision: `docs/VISION.md`. Read only when drafting or revising a phase.

## Testing

Rules that must hold for every input get a property test.

## Sprites (pixelgen)

Sprites and palettes are [pixelgen-rs](https://github.com/albizures/pixelgen-rs) format 1 files (pixelgen 0.2.0 or later). The pixelgen Project root is `assets/`, with `pixelgen.profile` there (both arrive in phase 02).

- `pixelgen` must be on PATH. If it isn't, install it from the latest release: `gh release download -R albizures/pixelgen-rs -p install.sh -O - | sh`.
- Sprite pixels change only through `pixelgen` commands (`set`, `fill`, `replace`, `move`, `new`, `resize`); edit header lines, palettes and the profile as text.
- Run `pixelgen --help` for the commands.

## Agent skills

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

# Phase 01: Live play & Escape

## Goal

Escape, a terminal game, is published and fit to hand to someone else. It plays live at 60 Hz in an 80x24 terminal, drawn by the text renderer, and every attempt can be reproduced from its replay.

Context: the first phase game. It turns the headless engine into something a person can play, and gives agents eyes (golden text frames) before pixels arrive in 02.

## Game

- **Name and pitch**: Escape. Climb 8 floors, reaching each floor's stairs before your torch burns out, past monsters whose every move you can predict.
- **Tests**: Can generated levels be proven winnable and tuned to a steady difficulty curve, and is turn-based danger that you can fully predict fun to play?
- **Rules**: [`docs/games/escape.md`](../games/escape.md). Win by clearing floor 8; lose by losing all 3 lives. A practised player's winning attempt takes at most 15 minutes. The numbers there are starting points, settled by the tuning step below.
- **Not in this game**: items, oil, a seed screen, high scores, "retry this seed".

## Exit criteria

- [ ] Layout: games in `games/*`; `game` and `Square` deleted; `runner` is the terminal host library with one binary per game; the dependency test and determinism bans find games by path; ADR-0002 matches.
- [ ] Engine: `Run<G>` steps and records its replay, and `run` loops over it; the input rule (ordered events, `clear`) is in `engine` with a property test; replays start with `game <name>`, checked against `Game::NAME` (ADR-0005).
- [ ] Text: `print` is a draw command; `graphics`' text renderer gives the 60x20 grid and golden text, using `Game::TEXT_SPRITES` (ADR-0006).
- [ ] Terminal host: steady 60 Hz, catch-up of at most 5 ticks; key map and build line outside the game area; `--seed`, `--record`, `--replay`; Esc and Ctrl+C quit; a crash restores the terminal and saves the replay to the temp folder.
- [ ] Goldens: one `runner` test runs every game's `.dump` and `.text` goldens, and `BLESS=1` rewrites them; a check fails if a game lacks a `win-*` or a `lose-*` replay, or is missing from `runner`'s list.
- [ ] Escape plays as `docs/games/escape.md` says (floors, monsters, torch, lives and rewind, every screen). One golden walks title, floor card, a lost life, pause, give up and play again.
- [ ] Escape's property tests: the solver wins every generated floor within its limit, and its moves replayed through the rules also win; floor making is deterministic per seed; the rewind point can be won; a floor made under any step budget equals one made in a single go.
- [ ] Making floors and the rewind search run under step budgets inside `update` (ADR-0001).
- [ ] `scripts/package escape` refuses uncommitted changes or failing checks, runs the wasm check for `engine`, `graphics` and every game, and builds the musl archive with `PLAYING.md`.
- [ ] Tuned: the user says the difficulty feels right; final numbers recorded below.
- [ ] Escape meets the phase game checklist (`docs/phases/README.md`).
- [ ] The ADRs hold for the code as built (update them if building taught something).

**Tuning** comes after Escape plays end to end and before packaging. Every tuning number sits in one place in the crate. The user plays release builds, an agent adjusts the numbers and records them here, and it closes when the user says the difficulty feels right, against "a practised player wins about 1 attempt in 4". No tuning tool beyond what the build needs (for example, an ignored test printing the test player's win rates).

## Non-goals

- Pixels, palettes, sprite files and `assets/`.
- Any web build: only the wasm compile check.
- A native window, hot reload, sound, saves.
- macOS and Windows builds; CI.
- A shared screen or menu helper; where per-game assets live.
- The RPG's own crate.
- Escape features beyond its rules.

## Boundaries

- `crates/**`, `games/**`, `scripts/`
- workspace `Cargo.toml` and `Cargo.lock`, `rust-toolchain.toml` (musl and wasm targets), `clippy.toml`, `.cargo/mutants.toml` (it names `game`), `.gitignore` (`dist/`)
- `docs/adr/`, `docs/games/escape.md`, `docs/phases/01-live-play-escape.md`
- `GLOSSARY.md`, `AGENTS.md`

`assets/` stays untouched. Publishing to GitHub Releases is the user's act.

## Open questions

- The flags by which a game's binary prints the command dump and golden text for a replay.
- The step budget size, and Escape's first Rust timings in debug and release (goldens run in debug under `cargo test`).
- The solver's search limit and the test player's tries per floor.
- Tuning numbers: bands, slip rate, lives, spare turns, and whether rewind goes to exactly the last winnable moment or a few turns earlier.
- What the host does in a terminal smaller than 80x24.

## Outcome

Filled in at close.

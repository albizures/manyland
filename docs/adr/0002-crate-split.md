# 0002. Engine, graphics and runner, plus one crate per game; rasterization lives in graphics

Status: accepted (amended 2026-12-15 from the phase games planning: one crate per game under `games/` replaces `game`; `runner` becomes the terminal host library with one binary per game; pixels go to a web page, not a native window)

## Context

The engine must run headless, and output must be verifiable by tests and agents without a window. We want several renderers (text for tests, agents and terminal players; pixels for people). Every phase ships its own phase game, and each must keep building on its own until it is retired, so games need their own crates and their own executables.

Cargo can't give one package's binary different dependencies from its library. A game's executable therefore can't live in the game's crate without making that crate depend on terminal code; the small per-game executables live in `runner` instead.

## Decision

- `crates/engine` (library): headless core. Tick, input, seeded RNG, the steppable run (ADR-0005), and a PICO-8-style draw API that **records** draw commands into a frame description. It draws no pixels. The `Game` trait carries each game's name and text sprite table as plain data.
- `crates/graphics` (library): renderers, each turning a frame description into output: the text renderer (ADR-0006) from phase 01, pixels from phase 02. All rasterization lives here. It does no terminal or window input and output.
- `games/<name>` (library, one per phase game): the game, with its golden replays in `games/<name>/golden/`. Package and executable are both named after the game. Being under `games/` is what makes a crate a game: checks find games by path, never by a hand-written list.
- `crates/runner` (library and binaries): `src/lib.rs` is the terminal host (loop, pacing, `crossterm`, key map, flags, crash saving, build line). `src/bin/<game>.rs` hands one game to that host in a few lines. `runner` keeps the single list of games and the one golden test that runs every game's goldens.
- From phase 02, pixels go to a web page through a web host, not to a native window. Phase 02 decides where that host lives and where each game's assets live; until then, content lives in `assets/` at the repo root (ADR-0004).
- There is no `game` crate. The RPG gets its own crate when it starts, after phase 06.

Dependency rule: each crate may depend directly only on the workspace crates listed here.

| crate      | may depend on                       |
| ---------- | ----------------------------------- |
| `engine`   | (no workspace crates)               |
| `graphics` | `engine`                            |
| `games/*`  | `engine`                            |
| `runner`   | `engine`, `graphics`, every game    |

Every dependency kind counts: normal, build and dev. Workspace members are `crates/*` and `games/*`; a member elsewhere fails the check in `crates/runner/tests/dependency_rules.rs`. A new crate under `crates/` must be added to this table and to that check, or `cargo test` fails. A game missing from `runner`'s list of games also fails.

`engine`, `graphics` and every game must compile for `wasm32-unknown-unknown`, checked before packaging, so the web host can reuse them. Blocking, clocks, file paths and terminal types stay in hosts.

## Consequences

- Draw commands carry ids, so the text renderer can map them to characters.
- Three verification layers, cheapest first: game state, the command dump, golden text frames.
- Tests that need golden text frames live in `runner`, the only crate that sees both games and `graphics`.
- Adding a game: create `games/<name>/`, add `runner/src/bin/<name>.rs`, its dependency line and its entry in the list of games. Retiring one deletes the same three things; the checks catch anything left half-removed.
- Shared host logic that isn't terminal-specific stays in `runner` until a second host (phase 02) shows what is really shared.

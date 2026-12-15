# Vision

Read when drafting or revising a phase. Day-to-day work follows the current phase file, not this page.

## Pitch

An open-world RPG with the look and RPG feel of a Gen-3 handheld game: top-down tile overworld, towns and routes, turn-based play. The world is procedurally generated, finite but not fixed in size. All content (names, maps, art) is original.

## Engine principles

- **Headless first.** The engine runs without a window; every renderer is optional.
- **Deterministic.** Same seed + same inputs → same frames (ADR-0001).
- **Text assets.** Sprites, maps, sfx and data are plain text an agent can read, write and diff (ADR-0004).
- **Simple API.** A small PICO-8-style draw API (`spr`, `map`, `print`, …) that records draw commands.
- **Swappable renderers.** `graphics` turns draw commands into output: text that tests, agents and terminal players read (ADR-0006), or pixels on a web page (ADR-0002).
- **Adjusted limits.** Fixed constants keep the box small and well defined (ADR-0003).

## Phase games

Every phase from 01 ships a phase game: small, finished, and fit to hand to someone else. Each fits its phase's new capability and tries out something the RPG might need, so the RPG's risks meet players early. Features may move between phases to make that work, but games don't dictate the phase order. A shipped game keeps building and passing its replays until it is deliberately retired. The roadmap (`docs/phases/README.md`) holds each phase's candidate game and the checklist every game meets.

## Future pillars

Unordered; not yet phases. Each becomes a phase only after game-loop discovery (phase 06) shapes it. Some get an early try in a phase game (battles in phase 02's) before then.

- Creatures as data: species, moves, types, stats
- Turn-based battles
- Party, items, inventory
- Audio, with a text sfx/music format
- A scripting layer, if data-driven events stop being enough

## Explicit unknowns

- **Game loop**: what the player does minute to minute and why they keep going. Phase 06 answers it, after the phase games, with saves (seed + generation parameters + diff) and a mash-up game, ending in the game-loop ADR.
- **World size range**: how small and how large a generated world may be.

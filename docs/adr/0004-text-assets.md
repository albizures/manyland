# 0004. Text assets, no carts

Status: accepted (amended 2026-12-07 with the pixelgen format 1 bullets, from the pixelgen v1 spec)

## Context

PICO-8 keeps code and assets in one text cart. Carts cap size and force one shared sprite sheet and one map, which an open-world RPG outgrows. What we want to keep is that assets are text: readable, writable and diffable by agents.

## Decision

- No cart format. Content is a directory (`assets/`) of plain text files.
- Sprites, tiles, maps/prefabs, palettes, sfx and game data are text.
- Sprites and palettes use pixelgen format 1. `assets/` is a pixelgen Project, with its `pixelgen.profile` at `assets/`.
- Tiles, maps and the other formats still get their own syntax in the phase that introduces each.
- Loaders report errors as `file:line[:col]` with stable codes.
- The phase 02 loader vendors pixelgen's `spec/format/1/` at a recorded pixelgen commit and must pass its load and flatten cases.

## Consequences

- Assets are reviewed and diffed like code.
- Each format needs a loader and error messages good enough for an agent to fix its own mistakes.

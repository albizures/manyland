# 0003. Hard engine limits

Status: accepted (amended 2026-12-07 with the pixelgen palette mapping and the tile-size Profile Check, from the pixelgen v1 spec)

## Context

Like PICO-8, a small fixed box makes the engine simpler and gives agents clear constraints. PICO-8's own limits (128×128, one sprite sheet, token caps) are too tight for this game, so the limits are adjusted.

## Decision

- Resolution: 240×160.
- Tiles: native 16×16 (no 8×8 metatiles). Asset files enforce it as a pixelgen Profile Check scoped by Tag (`check size 16x16 tag tile`); the constant stays.
- Color: multiple palettes of 15 colors plus transparent, in pixelgen format; the packer maps `.` to slot 0 and color *k* to slot *k+1*. Each asset declares which palette it uses (its `palette` line). The 16-slot palette constant is unchanged: 15 colors plus transparent still fill 16 slots.
- Tick: fixed 60 Hz.

These are constants. Changing one requires a new ADR.

## Consequences

- A screen shows 15×10 tiles.
- Asset formats, the draw API and renderers can assume these values.

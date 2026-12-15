# 0006. The text renderer draws a 60x20 grid

Status: accepted (2026-12-15, from the phase games planning)

## Context

The text renderer is how agents and tests see a frame, and in phase 01 it is also what people play in a terminal. A prototype compared looks; the user chose the picture-like one, and found text on a coloured rectangle unreadable. Golden text frames of every game depend on this grid, so changing it later means re-blessing them all.

## Decision

- **Grid.** 60x20 cells, each covering 4x8 pixels of the 240x160 screen (ADR-0003), so a 16x16 tile is 4x2 characters. It fits an 80x24 terminal, leaving 4 rows for the host. People and tests get the same grid. Each cell holds a character, a colour and a background.
- **Positions.** A pixel position rounds down to its cell; a size rounds up, so a 1-pixel line still shows. Cells off the screen are cut.
- **`print`** is a draw command: text, x, y and colour. One printable ASCII character per cell, a fixed 4x8 pixels each. Text is cut at the screen edge and never wraps. It changes the character and keeps the background.
- **Sprites.** Each game supplies a text sprite table (`Game::TEXT_SPRITES`): every sprite id gets a name, 4x2 ASCII characters and a colour. A sprite replaces all 8 characters, spaces included, and keeps the background. An id missing from the table shows as `????`. Phase 02 revisits the table when sprite files arrive.
- **Colours.** Until phase 02 chooses palettes, the engine's 16 colours are the terminal's 16, in ANSI order, so the player's theme decides the shades. `rectfill` is solid colour in a terminal and `:` in plain text; colour 0 is blank in both.
- **Two rules for games.** Colour is never the only difference between two things. Text always sits on colour 0: coloured rectangles are for borders and bars, and a panel is a coloured rectangle with a colour 0 one inside.
- **Golden text frames** are characters only, inside a `+--+` and `|` border; a colour-only change doesn't show, and the command dump catches it. Consecutive ticks with the same text merge into one entry headed by its range (`ticks 135-154`).

## Consequences

- `graphics` returns the grid and the golden text; `runner` draws the grid with `crossterm`. `graphics` has no terminal dependency.
- A golden text frame entry is about 1.4 KB, so golden replays stay short.

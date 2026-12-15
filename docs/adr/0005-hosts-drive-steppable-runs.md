# 0005. Hosts drive steppable runs

Status: accepted (2026-12-15, from the phase games planning)

## Context

Phase 00's engine runs a whole replay in one call. A person playing live needs the engine stepped one tick at a time, by a program that owns the things ADR-0001 keeps out of `engine` and games: a clock, keys, files and quitting. Phase 01 has a terminal host; phase 02 adds a web host. Both must turn keys into the same button states, or one replay would play differently on each.

## Decision

- **Steppable run.** `engine` has a `Run<G>`: start it with a seed, step it with a `ButtonState` to get that tick's frame description, and read the replay so far. It records each input before the game updates, so the tick that panics is in the replay. `run` is a short loop over `Run<G>`.
- **The host owns the rest.** Loop, pacing, clock, keys, files, the launch seed and quitting all live in the host. `engine` and games never wait, and a game can't exit the program.
- **Pacing.** Ticks run at a steady 60 Hz (ADR-0003), even when no key is pressed. After a stall the host catches up by at most 5 ticks and drops the rest.
- **Keys to button states.** One rule for every host, in `engine` beside `ButtonState`, pure and covered by a property test. Hosts feed in button down and button up events, which wait in order. Each tick applies them until one would change a button already changed on that tick; that one and the rest wait for the next tick, so short taps always register. A `clear` operation releases every button and drops waiting events, for lost focus.
- **Terminal keys.** A terminal reports no key release, so the terminal host sends down and up together for each press, and a key repeat counts as a new press. It keeps at most 2 presses waiting and drops extras. Arrows or WASD are the D-pad, Z or Space is A, X is B, Enter is Start, Backspace is Select. Esc and Ctrl+C quit; they are not buttons.
- **Seeds.** The host picks a random launch seed; `--seed <n>` overrides it. A game draws each attempt's seed from the engine's RNG, so a restart needs no signal to the host.
- **Replays.** One replay covers launch to quit. Its required first line names the game (`game escape`), checked against `Game::NAME`; the wrong game is a `file:line` error. The build version is not part of the format: the host writes it as a `#` comment when saving, and a replay from an older build may play out differently, with no error. Recording is always on in memory, saved on quit with `--record <file>`, and on a crash: the host restores the terminal, saves to the system's temp folder and prints the path.
- **Build line.** The host, not the game, shows the game's name and commit and the key map, outside the game's screen, so commits don't change golden dumps.

## Consequences

- Replays stay small (about 4 KB for an Escape win, 200 KB for an hour of steady play), since idle ticks cost nothing. A replay per attempt is possible later without a format change.
- In a terminal, holding a direction keeps walking at the system's repeat speed; on a host with real key release, a hold is one press.
- A game that needs a fixed amount of real time (a card shown for 1 s) counts ticks.

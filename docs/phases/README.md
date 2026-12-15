# Phases

The roadmap, one phase at a time. `AGENTS.md` points at the current phase; work from that file, not from this list.

Every phase from 01 ships a phase game: it fits the phase's new capability and tests something the RPG might need. The candidate below is one line; the real choice is made at the phase's kickoff.

| #  | Phase | Candidate game | Status |
|----|-------|----------------|--------|
| 00 | [Workspace & determinism](00-workspace-determinism.md): four crates, seeded headless run, replay, golden command dump | none | done |
| 01 | [Live play & Escape](01-live-play-escape.md): steppable runs, terminal host, text renderer, `games/` layout, Escape published as a Linux archive | Escape: climb 8 floors past predictable monsters before the torch burns out. Tests: provably winnable levels, predictable danger | planned |
| 02 | Pixels on the web: palette and sprite formats with `file:line` errors, pixel renderer, web host, single-file HTML packaging, golden replays against the wasm build | Creature duel: a turn-based battle between two creatures. Tests: battles | planned |
| 03 | Hand-made world: tile and map formats, chunks, camera, collision, movement | Key hunt: explore a place several screens wide, find the keys, get out. Tests: exploring | planned |
| 04 | Generated world: one small region with its towns and routes, its tiles, a few prefabs, a text dump | Expedition: reach a goal across the region before supplies run out. Tests: is a generated world fun? | planned |
| 05 | NPCs, dialogue and triggers as data | Deliveries: carry things between people in one town, learning who wants what by talking. Tests: towns and quests | planned |
| 06 | Game-loop discovery: saves, a mash-up, then the game-loop ADR; phases 07+ are written after it | Mash-up (required): a small slice of the RPG with a generated region, one town and battles. Tests: do the parts work together? | planned |

Not planned in any phase: a native window and hot reload (until slow reloading hurts). Sound waits until after the game-loop ADR. Phase 06's kickoff decides how a run that starts from a save stays reproducible.

## Phase file template

`NN-<slug>.md`, soft cap ~80 lines (split the phase if it runs longer):

- **Goal**: what is true when the phase ends; optional one-line Context on why now.
- **Game**: the phase game, written at the kickoff:
  - **Name and pitch**: one or two lines.
  - **Tests**: the question about the RPG that this game answers.
  - **Rules**: the rules, or a link to them (`docs/games/<name>.md`); win, lose, and the playtime cap. If the rules need play to settle, link the ticket that settles them.
  - **Not in this game**: tempting mechanics ruled out.
- **Exit criteria**: a checkable list, including "the phase game meets the checklist".
- **Non-goals**: tempting work that belongs to later phases.
- **Boundaries**: paths the phase may change. Changes outside them need a human.
- **Open questions**: decided during the phase; record each answer in place or in an ADR.
- **Outcome**: filled in at close: what was decided, what moved to later phases, and **What the game taught** (5 lines at most: the answer to the Tests question, what worked and what didn't, what the RPG should take or avoid). Phase 06 reads these. They are findings, not constraints.

A phase's full file is written at the gate before it, using what earlier phases taught. Planned phases stay one line here until then.

## Kickoff

Writing a phase file includes the kickoff: confirm the roadmap's candidate game or replace it, and write the Game section. The kickoff fixes the rules: a new mechanic after it needs the user's OK, or moves to a later phase. A practised player's winning attempt takes at most about 15 minutes. There is no budget for building time.

## Phase game checklist

A finished phase game:

1. has a title screen, can be won and lost, and can be restarted without relaunching;
2. has golden replays for a winning attempt (`win-*.replay`) and for a loss followed by a restart (`lose-*.replay`), passing in `cargo test`;
3. is packaged and published as in [Handing over](#handing-over);
4. has a short how-to-play note: `games/<name>/PLAYING.md` in 01, on the page from 02;
5. has been played start to finish by the user, on the exact published files.

Games name buttons, never keys; the host shows the key map. An end screen ignores input briefly, so a held key can't skip it. Playing with someone else is encouraged and their comments recorded, but it is not required.

## Handing over

- **Phase 01** (Escape): one static x86-64 Linux build (musl) in a `.tar.gz` with `PLAYING.md` (keys, minimum terminal size, how to send back a replay), on GitHub Releases in `albizures/manyland`. Built by `scripts/package <game>`, which refuses uncommitted changes or failing checks.
- **From phase 02**: one self-contained HTML file per game, at a permanent address `/<game>/` on that repo's GitHub Pages site. It works in a current desktop browser with a keyboard, and can also be emailed and opened from disk. A kickoff may still ask for a native build.
- No macOS or Windows native builds. Games are public but not advertised.
- An agent prepares the files. The user plays the exact files (Escape: the unpacked archive in their usual terminal and GNOME Terminal; web games: Chromium and Firefox on Linux; others untested, and the page says so), then publishes them or explicitly tells an agent to. A push to `main` never publishes.
- A published copy stays as it was until deliberately replaced, and only to fix something a player would notice. Retiring a game removes its source, not its published copy.
- No CI: the checks run locally. Reconsider if a second person starts building, or native macOS or Windows builds are added.

## Keeping a shipped game working

A shipped game keeps building and passing its golden replays, with no new features expected, until it is retired.

- A check fails if any game under `games/` lacks a `win-*` or a `lose-*` replay. When one is blessed, the user reads its golden text frames to confirm it really ends in a win or a loss.
- If an engine change alters only the output (a renamed draw command) and the text frames still show the same game, re-blessing is allowed: the commit says why, and the user reviews the text frame diff.
- If the game's behaviour changes (a replay no longer wins, or no longer loses), it is fixed back, or retired if fixing costs more than it's worth. It is never left broken, and its replays are never skipped.
- Retiring: see ADR-0002. The phase file that shipped the game records the date and reason.

## Tickets

Work inside a phase lives in tickets titled `Phase NN: <summary>`.

## Closing a phase

1. When every exit criterion holds, the agent opens a ticket `Phase NN: close phase` for the human, listing evidence per criterion and a draft Outcome, including What the game taught.
2. The human reviews, fills the phase file's Outcome, marks it `done` here, writes the next phase file (with its kickoff), and moves the `AGENTS.md` pointer.
3. Anything later phases must respect goes into an ADR, not into a closed phase's Outcome.

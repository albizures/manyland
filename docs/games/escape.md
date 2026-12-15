# Escape

The phase game of phase 01 (`docs/phases/01-live-play-escape.md`): a turn-based terminal game. Climb 8 floors, reaching each floor's stairs before your torch burns out, past monsters whose every move you can predict.

The rules are settled. The numbers marked "to tune" are starting points, set by play during phase 01 and recorded in the phase file.

## Words

- **Turn**: one player action. A **tick** is only the engine's 60 Hz step; most ticks in Escape change nothing.
- **Attempt** (`GLOSSARY.md`): in Escape, from floor 1 to a win or the loss of every life. Player-facing text says "play again".
- **Life**: an attempt has 3. Being caught or running out of torch costs one.
- **Rewind**: what losing a life does: the floor goes back to the last moment it could still be won.
- **Rewind point**: that moment.

## A turn

- One press of a direction is one step; A waits. Walking into a wall spends no turn. Holding a direction means nothing in the rules: the host turns keys into presses (ADR-0005).
- The player steps first. Reaching the stairs clears the floor at once, even on the torch's last turn. Then the monsters step, in a fixed order.
- Sharing a tile with a monster, whoever stepped, is being caught.
- Monsters never share a tile and never stand on the stairs. Steps are up, down, left and right only.

## Monsters

Three kinds, with no randomness in how they move.

- **Guard**: paces a straight line, turns round when blocked, ignores the player.
- **Hound**: one step straight towards the player every turn, along the longer axis first, then the other. Walls stop it; it never goes round them.
- **Ogre**: takes the shortest way to the player, but steps only every second turn. Whether it rests this turn is visible, by its shape and not only its colour.

## Torch

The timer. Each floor starts with a new one, worth the fewest turns that floor needs plus some spare. At zero it goes out, which costs a life. There is no oil or other item, and the whole floor is always visible.

## Floors

8 floors of 15x9 tiles, leaving the bottom tile row of the screen for status. They get harder through more monsters, less spare torch and a falling win band (below).

| Floor | Monsters | Spare turns (to tune) | Test player win band, % (to tune) |
|---|---|---|---|
| 1 | 2 guards | 14 | 90-100 |
| 2 | hound | 12 | 80-100 |
| 3 | guard, hound | 11 | 75-95 |
| 4 | ogre, guard | 10 | 70-90 |
| 5 | hound, ogre | 9 | 65-85 |
| 6 | guard, hound, ogre | 8 | 60-80 |
| 7 | 2 hounds, ogre | 7 | 55-75 |
| 8 | guard, 2 hounds, ogre | 6 | 50-70 |

## Making a floor

The attempt's seed decides each floor's walls, start, stairs and monsters. A candidate floor is thrown away and made again when any check fails:

1. **Solver**: it searches every choice of moves, within a search limit, and must find a win. Its fewest turns set the torch.
2. **Not a straight walk** (from floor 2): walking one shortest path while ignoring the monsters must not win.
3. **Test player**: it tries the floor several times, and its win rate must fall in the floor's band. It plays like a careful but imperfect person: it looks 3 turns ahead, heads for the stairs, avoids repeating itself, adds a little noise, and makes a random move on 6% of turns (to tune). Its randomness comes from the floor's seed and uses whole numbers only.

Making a floor and finding the rewind point take longer than one tick, so they run under step budgets inside `update` (ADR-0001). Floor N+1 is made while floor N is played.

## Lives and rewind

- An attempt has 3 lives (to tune).
- After each turn, the game checks whether the floor can still be won. The last state proven winnable is the rewind point, torch included.
- Losing a life rewinds to it. Whether it goes exactly there or a few turns earlier is to tune. The player learns where they went wrong without being shown the solution.
- Losing the last life ends the attempt. Clearing floor 8 wins it. A new attempt starts on floor 1 with a new seed, drawn from the engine's RNG.

Target: a practised player wins about 1 attempt in 4, and a winning attempt takes well under 15 minutes (about 170 steps).

## Screens

Every screen names buttons, never keys ("A: wait"); the host shows the key map. Text always sits on colour 0 (ADR-0006).

- **Title**: the name; the goal in one line, "Reach the stairs on all 8 floors before your torch burns out"; the three monsters, one line each; "Start: play". Only Start begins. Floor 1 is made behind it.
- **Floor card**: "Floor N" and the monsters on it. It stays up for at least 1 s and until the floor is ready, then play starts on A or Start.
- **Status row** (the bottom tile row, 2 text rows of 60 columns): `Floor 3/8   Torch 12   Lives 2   Turn 47`. A low torch also turns red, never as the only sign.
- **Losing a life**: play freezes on the losing moment with the cause visible, once the rewind point is known. The banner reads "Caught! 2 lives left" or "Torch out! 2 lives left", then "A: rewind 4 turns". On A the board jumps straight to the rewind point, with no animation. It shows how many turns were lost, never which move was the mistake.
- **Win**: "You escaped!", total turns and lives left. **Lose**: "Out of lives", floor reached and total turns. Both offer "Start: play again", straight to floor 1 without the title. Input is ignored for their first 30 ticks, so a held key can't skip them.
- **Pause**: Start during play opens it: "Start: resume", "Select: give up". Giving up goes to the lose screen. Esc quits at once; the host handles it.

## Not in this game

Items, oil, a seed screen or a seed on any screen, "retry this seed", high scores, saving between sessions. The replay, saved with `--record` or on a crash, is how an attempt is reproduced or reported.

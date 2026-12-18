# Arcade Lab — Game Collection Roadmap

Arcade Lab is growing into a mobile-first, same-device party and mini-game collection inspired by the simplicity of *2 Player Games: The Challenge*. Every title should feel like a finished, independently playable game — not a placeholder or rushed prototype.

## Collection principles

- **Same-device first:** prioritize local 2-player, split-screen, shared-screen or turn-based play.
- **Solo where it fits:** keep great single-player arcade games as part of the wider shelf.
- **Mobile-first controls:** large touch targets, intuitive tap/drag/hold/swipe, portrait layouts where appropriate.
- **Complete game loops:** clear instructions, start/restart, pause where suitable, scoring, win/loss/draw states, rematch and responsive feedback.
- **Quality over release count:** build and test one game at a time on desktop and mobile before marking it ready.
- **No unnecessary accounts or paid services:** static browser games, local-only settings/best scores unless a future feature genuinely needs more.

## Existing games

| Game | Status | Players |
|---|---|---:|
| Air Hockey | Existing playable release; revisit for shared collection polish | 1–2 |
| Neon Snake | Existing playable release | 1 |
| Brick Breaker | Existing playable release | 1 |
| Space Invaders | Existing playable release | 1 |
| Connect Four | Existing playable release; AI and UX upgrades in progress | 1–2 |\n| Sudoku | Added; browser QA pending | 1 |\n| Sliding Puzzle | Added; browser QA pending | 1 |

## Recent additions\n\n- **Sudoku** — 9×9 number-placement puzzle with Easy, Medium and Hard modes, pencil notes, hints, mistake limit, timer and mobile number pad.\n\n## Recent additions\n\n- **Sliding Puzzle** — 3×3, 4×4 and 5×5 number puzzle with solvable random walks, move counter, timer, best moves, undo, hint and touch/keyboard controls.\n\n## Planned collection

### 1. Quick Duel — short, competitive rounds
- Ping Pong
- Penalty Shootout
- Sumo
- Reflex Race
- Target Practice
- Hungry Hippos
- Oops
- Throw (timing-based target challenge)

### 2. Sports & Physics — skill, aim and momentum
- Pool / Mini Billiards
- Mini Golf
- Golf (side-view precision)
- Cup Pong
- Sling Puck
- Spinner War
- Crash It
- Racing Cars
- Slot Cars
- Wheelie
- Ball Run
- Stampede
- Road Dodge

### 3. Board & Brain — turn-based strategy and puzzles
- Tic Tac Toe
- Ultimate Tic Tac Toe
- Chess
- Reversi
- 5 in a Row (Gomoku)
- Barrier
- Guess the Animal / Guess the Person
- Find Match
- Matching Numbers
- Shut the Box
- Yazy Classic
- Snakes and Ladders
- Triple
- Nuts and Bolts

### 4. Arcade & Creative — fast reactions and playful chaos
- 2-player Snakes / Lightcycle
- Fruit Merge
- Brainrot Stack / Animal Stack
- Maze Paint
- Sword Duels

## Suggested build order

1. **Ping Pong** — establishes the shared-screen two-player control pattern.
2. **Tic Tac Toe** — quick, polished turn-based title and a foundation for board-game UX.
3. **Penalty Shootout** — asymmetric shooter/goalkeeper controls and short rounds.
4. **Sumo** — simple controls with satisfying physics and ring-out rules.
5. **Reflex Race** — fast rounds, clear feedback and easy rematches.
6. **Sling Puck** — tactile drag-and-release physics.
7. **Pool** — deeper physics and turn-taking; build after the simpler physics titles.
8. Continue through the remaining groups, adjusting order based on quality, technical dependencies and player feedback.

## Release checklist

A game is only marked **Ready to Play** when:
- Core rules and win/loss/draw conditions work reliably.
- Desktop and mobile controls both work; touch targets are comfortably sized.
- Pause/restart/rematch and turn handling behave correctly.
- No stuck states, impossible moves, accidental double inputs or broken navigation.
- Layout fits small screens and respects safe areas.
- Instructions explain the controls and objective.
- Tested in a real browser; untested behavior is clearly labelled rather than claimed as verified.

## Important scope note

This roadmap is the collection target, not a claim that every title is already built. Some concepts overlap and can be refined into distinct games; each will get its own mechanics, visual identity and QA before release.

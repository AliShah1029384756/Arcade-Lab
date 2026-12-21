# Arcade Lab — Game Collection Roadmap

Arcade Lab is a mobile-first, same-device party and mini-game collection inspired by the simplicity of *2 Player Games: The Challenge*. Every title should feel like a finished, independently playable game — not a placeholder or rushed prototype.

## Collection principles

- **Same-device first:** prioritize local 2-player, shared-screen or turn-based play.
- **Solo where it fits:** keep great single-player arcade games as part of the wider shelf.
- **Mobile-first controls:** large touch targets and intuitive tap/drag/hold/swipe.
- **Complete game loops:** clear instructions, start/restart, pause where suitable, scoring, win/loss states and rematch.
- **Quality over release count:** test each game on desktop and mobile before marking it ready.
- **No unnecessary accounts or paid services:** static browser games with local-only settings and best scores.

## Current collection

| Game | Status | Players |
|---|---|---:|
| Air Hockey | Existing playable release | 1–2 |
| Neon Snake | Existing playable release | 1 |
| Brick Breaker | Existing playable release | 1 |
| Space Invaders | Existing playable release | 1 |
| Connect Four | Existing playable release; AI/UX upgrades added | 1–2 |
| Ping Pong | Added; browser QA pending | 1–2 |
| Tic Tac Toe | Added; browser QA pending | 1–2 |
| Penalty Shootout | Added; browser QA pending | 1–2 |
| 2048 | Added; browser QA pending | 1 |
| Word Quest | Added; browser QA pending | 1 |
| Minesweeper | Added; browser QA pending | 1 |
| Memory Match | Added; browser QA pending | 1 |
| Sky Hopper | Added; browser QA pending | 1 |
| Sudoku | Added; browser QA pending | 1 |
| Sliding Puzzle | Added; browser QA pending | 1 |
| Sumo Showdown | Added; browser QA pending | 1–2 |
| Sling Puck | Added; browser QA pending | 1–2 |
| Pixel Jumper | Added; browser QA pending | 1 |
| Neon Maze | Added; browser QA pending | 1 |
| Traffic Racer | Added; browser QA pending | 1 |
| Rapid Roll | Added; browser QA pending | 1 |
| Car Parking Challenge | Added; browser QA pending | 1 |
| Neon Rail Rush | Added; browser QA pending | 1 |
| Fruit Frenzy | Added; browser QA pending | 1 |

## Planned collection

### 0. Endless & Nokia-inspired Classics
- Traffic Racer ✓ — endless highway driving, traffic dodging, overtakes and nitro.
- Rapid Roll ✓ — Nokia-inspired endless rolling survival across a procedurally generated broken track.
- Bounce Quest ✓ — three-stage bouncing-ball platform adventure with collectibles and hazards.
- Space Impact ✓ — side-scrolling space shooter with escalating waves, heavy enemies and energy pickups.
- Pixel Jumper ✓ — endless vertical platform climbing with auto-bounce, moving platforms and gems.
- Neon Maze ✓ — five timed labyrinths with collectible orbs and locked exits.
- Bounce-style Adventure — bouncing-ball platform adventure.
- Space Impact-style Shooter — mobile-friendly space combat and enemy waves.
- Pixel Jumper ✓
- Neon Maze ✓
- Snake Evolution — expanded survival/progression variant of the classic.
- Car Parking ✓ — five precision parking courses with steering, reverse and obstacle avoidance.
- Neon Rail Rush ✓ — three-lane endless runner with trains, jump/slide obstacles, coins and rising speed.
- Bike Racing — traffic and stunt-focused riding.
- Pinball — score-chasing physics arcade.


### 1. Quick Duel
- Ping Pong ✓
- Tic Tac Toe ✓
- Penalty Shootout ✓
- Sumo ✓
- Reflex Race
- Target Practice
- Hungry Hippos
- Oops
- Throw (timing-based target challenge)

### 2. Sports & Physics
- Sling Puck ✓
- Pool / Mini Billiards
- Mini Golf
- Golf (side-view precision)
- Cup Pong
- Spinner War
- Crash It
- Racing Cars
- Slot Cars
- Wheelie
- Ball Run
- Stampede
- Road Dodge

### 3. Board & Brain
- Connect Four ✓
- 2048 ✓
- Word Quest ✓
- Minesweeper ✓
- Memory Match ✓
- Sudoku ✓
- Sliding Puzzle ✓
- Ultimate Tic Tac Toe
- Chess
- Reversi
- 5 in a Row (Gomoku)
- Barrier
- Guess the Animal / Guess the Person
- Shut the Box
- Yazy Classic
- Snakes and Ladders
- Nuts and Bolts

### 4. Arcade & Creative
- Neon Snake ✓
- Brick Breaker ✓
- Space Invaders ✓
- Sky Hopper ✓
- 2-player Snakes / Lightcycle
- Fruit Merge
- Brainrot Stack / Animal Stack
- Maze Paint
- Sword Duels

## Suggested build order

1. **Ping Pong** — shared-screen two-player controls. ✓
2. **Tic Tac Toe** — quick turn-based title. ✓
3. **Penalty Shootout** — asymmetric shooter/goalkeeper controls. ✓
4. **Sumo Showdown** — charge-and-release physics ring-out duel. ✓
5. **Reflex Race** — next Quick Duel title.
6. **Sling Puck** — tactile drag-and-release physics. ✓
7. **Pool** — deeper physics and turn-taking (next).
8. Expand into Endless & Nokia-inspired Classics, beginning with Traffic Racer and Rapid Roll; then continue the original sports, duel and strategy sequence, including Pool.

## Release checklist

A game is **Ready to Play** only when:
- Core rules and win/loss/draw conditions work reliably.
- Desktop and mobile controls both work with comfortable touch targets.
- Pause/restart/rematch and turn handling behave correctly.
- No stuck states, impossible moves or accidental double inputs.
- Layout fits small screens and respects safe areas.
- Instructions explain the controls and objective.
- It has been tested in a real browser; untested behavior is clearly labelled.

## Scope note

This roadmap is the collection target, not a claim that every title is already built. Similar concepts should be kept distinct only when their mechanics offer a genuinely different experience.

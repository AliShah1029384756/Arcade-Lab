# Arcade Lab — Game Collection Roadmap

**Last reconciled:** 24 December 2026  
**Live collection:** [Play Arcade Lab](https://alishah1029384756.github.io/Arcade-Lab/)  
**Repository:** [GitHub](https://github.com/AliShah1029384756/Arcade-Lab)

Arcade Lab is a free, mobile-first browser game collection. Each title should feel like a complete, independently playable experience rather than a placeholder or rushed prototype.

## Collection principles

- **Same-device first:** prioritize local two-player, shared-screen or turn-based play where the concept supports it.
- **Solo games belong:** include strong single-player arcade, puzzle and skill experiences.
- **Mobile-first controls:** use comfortable touch targets and intuitive tap, drag, hold or swipe interactions.
- **Complete game loops:** provide clear instructions, start/restart, pause where suitable, scoring and clear win/loss states.
- **Quality over quantity:** preserve stable games; make improvements when there is a clear user benefit.
- **Free and lightweight:** avoid unnecessary accounts, paid services or backend dependencies.

## Current implemented collection — 28 games

All 28 titles below have a game folder, a dedicated README and an individual source-audit record. The user has personally checked the games and confirms they run. This is a basic collection-level playability confirmation; it is not a formal per-game certification of every edge case, browser, device, accessibility path or performance condition.

| # | Game | Category | Players / mode |
|---:|---|---|---|
| 1 | Air Hockey | Sports | Solo vs CPU or local 2-player |
| 2 | Neon Snake | Arcade | Solo |
| 3 | Brick Breaker | Arcade | Solo |
| 4 | Space Invaders | Arcade | Solo |
| 5 | Connect Four | Think & Strategy | CPU or local 2-player |
| 6 | Ping Pong | Sports | Solo vs CPU or local 2-player |
| 7 | Tic Tac Toe | Think & Strategy | CPU or local 2-player |
| 8 | Penalty Shootout | Sports | CPU or local 2-player |
| 9 | 2048 | Think & Strategy | Solo |
| 10 | Word Quest | Think & Strategy | Solo |
| 11 | Minesweeper | Think & Strategy | Solo |
| 12 | Memory Match | Think & Strategy | Solo |
| 13 | Sky Hopper | Arcade | Solo |
| 14 | Sudoku | Think & Strategy | Solo |
| 15 | Sliding Puzzle | Think & Strategy | Solo |
| 16 | Sumo Showdown | Sports | CPU or local 2-player |
| 17 | Reflex Race | Sports | CPU or local 2-player |
| 18 | Sling Puck | Sports | CPU or local 2-player |
| 19 | Traffic Racer | Arcade | Solo |
| 20 | Bounce Quest | Arcade | Solo |
| 21 | Space Impact | Arcade | Solo |
| 22 | Pixel Jumper | Arcade | Solo |
| 23 | Neon Maze | Think & Strategy | Solo |
| 24 | Rapid Roll | Arcade | Solo |
| 25 | Car Parking Challenge | Arcade | Solo |
| 26 | Neon Rail Rush | Arcade | Solo |
| 27 | Bubble Blast | Think & Strategy | Solo |
| 28 | Fruit Frenzy | Arcade | Solo |

### Category totals

| Category | Count |
|---|---:|
| Arcade | 12 |
| Think & Strategy | 10 |
| Sports | 6 |
| **Total** | **28** |

## Future ideas — not part of the current 28-game count

These are concepts only. They must not be described as implemented, playable or scheduled until development actually begins.

### Arcade and endless

- Snake Evolution — a genuinely expanded survival/progression variant.
- Bike Racing — traffic and stunt-focused riding.
- Pinball — score-chasing physics arcade.
- Fruit Merge.
- Maze Paint.
- Brainrot / Animal Stack.

### Quick duels and party games

- Target Practice.
- Hungry Hippos-inspired original physics game.
- Timing-based throw challenge.
- Oops / surprise-reaction mini-game.
- 2-player Snakes / Lightcycle.

### Sports and physics

- Mini Golf.
- Side-view Golf.
- Cup Pong.
- Spinner War.
- Crash It.
- Slot Cars.
- Wheelie.
- Ball Run.
- Stampede.
- Road Dodge.

### Board and brain

- Ultimate Tic Tac Toe.
- Reversi.
- Five in a Row (Gomoku).
- Barrier.
- Guess the Animal / Guess the Person.
- Shut the Box.
- Yazy Classic.
- Snakes and Ladders.
- Nuts and Bolts.

Pool / Mini Billiards and Chess are not committed projects; evaluate them only if they offer a worthwhile experience and fit the collection direction.

## Development and release workflow

For each genuinely new game or substantial upgrade:

1. Define the objective, rules, scoring and win/loss conditions.
2. Confirm the intended player mode and control scheme.
3. Build a complete standalone experience that fits the Arcade Lab identity.
4. Verify restart, pause, rematch, timers and state transitions where applicable.
5. Check small-screen layout and touch interaction.
6. Review keyboard access, focus, readable status and reduced-motion behavior where relevant.
7. Check performance and browser-console errors.
8. Add a source-accurate game README, attribution and central project audit.
9. Record what was actually tested; do not mark untested behavior as passed.
10. Publish only after the change is reviewed.

## Ready-to-play criteria

A game may be labelled **Ready to Play** after evidence supports all relevant checks:

- Core rules and win/loss/draw conditions behave correctly.
- Intended desktop and mobile controls work with comfortable touch targets.
- Pause, restart, rematch and turn handling behave correctly where applicable.
- No reproducible stuck states, impossible moves or accidental repeated inputs remain.
- Layout fits supported small screens and respects safe areas.
- Instructions explain the objective and controls.
- Real-browser checks have been performed and their environment/results recorded.

The user's collection-level confirmation that games run is valuable evidence of basic playability, but does not replace this detailed release evidence.

## Documentation and QA

- [28-game QA Master Register](https://github.com/AliShah1029384756/portfolio/blob/main/docs/ARCADE_LAB_QA_MASTER_REGISTER.md)
- [Parent platform source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab.md)

The register links all 28 game READMEs and individual source audits, and preserves source-level observations without presenting potential issues as confirmed live bugs.

## Scope and maintenance rules

- Keep the current 28-game inventory separate from future ideas.
- Update the count and category totals whenever a game is added, removed or reclassified.
- Do not duplicate completed titles in the future backlog.
- Preserve existing working games; avoid redesigns or mechanics changes without a clear reason.
- Keep Bubble Blast's upstream MIT attribution and license notice intact.
- Record evidence and known limitations honestly.

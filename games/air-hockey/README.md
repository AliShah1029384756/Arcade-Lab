# Air Hockey — Arcade Lab Game 01

**Category:** Sports / tabletop arcade  
**Players:** One versus CPU, or two players on one device  
**Win condition:** First to five goals  
**Runtime:** Standalone HTML, embedded CSS, vanilla JavaScript and Canvas 2D  
**Status:** Core match implementation present; browser/device gameplay QA pending.

## Gameplay
- Play against a basic CPU opponent or switch to local two-player mode.
- Drag the lower paddle to strike the puck in one-player mode.
- In local mode, each player controls the paddle on their half of the table.
- Score by sending the puck through the opponent's goal opening.
- Puck rebounds from side walls and non-goal end-wall sections.
- First player to five goals wins.
- Match includes score display, serve, pause, restart, sound toggle and collision/goal effects.

## Controls
- **One player:** drag lower paddle; keyboard WASD or arrow keys.
- **Two players:** Player 1 uses WASD; Player 2 uses IJKL.
- **Pause:** Space or Pause button.
- **Touch:** drag on the appropriate half of the table in local mode.

## Technical
- One self-contained index.html; no external game engine or framework.
- Canvas 2D rendering with responsive resize and device-pixel-ratio scaling.
- JavaScript animation loop, puck velocity/damping, paddle collision and CPU target logic.
- Pointer Events, keyboard input, Web Audio synthesized tones and Canvas particle effects.
- No backend, account, database, score persistence or external API.

## QA status
The source includes responsive layout and core input/game-state handling. Manual checks are still required for CPU difficulty, five-goal match flow, touch/multi-pointer behavior, keyboard mappings, collision edge cases, resize during play, accessibility and desktop/mobile browsers.

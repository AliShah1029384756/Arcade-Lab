# Sumo Showdown — Arcade Lab

A compact sumo-ring physics duel. Build movement momentum, charge a shove and push the opponent beyond the dohyo boundary.

## Play

[Play Sumo Showdown on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/sumo/)

## Match rules and modes

- **Vs CPU:** Player 1 faces a computer-controlled opponent.
- **2 Players:** two players share one device.
- Matches are best of three rounds; the first player to win two rounds takes the match.
- A round is won by forcing the opponent beyond the ring boundary with sufficient outward speed.
- Each round begins with a short countdown.

## Controls

- **Player 1 keyboard:** W/A/S/D to move; hold **F** to charge a shove.
- **Player 2 keyboard:** Arrow keys to move; hold **L** to charge a shove.
- On-screen directional pads and SHOVE buttons are provided for touch devices.
- **Pause / Resume:** use the pause control; **Escape** also toggles pause while a match is active.
- Use **Restart** to begin a new match.
- Toggle sound from the sound control.

## Implementation

- Standalone HTML page with embedded CSS and vanilla JavaScript.
- Canvas 2D rendering of the circular dohyo, players, charge indicators and particles.
- Frame-based movement, velocity damping, player collision response and ring-boundary checks.
- CPU opponent uses distance-based steering and a proximity/charge heuristic.
- Keyboard state is tracked with keydown/keyup; on-screen controls use Pointer Events.
- `requestAnimationFrame` loop with capped frame delta.
- Web Audio API synthesized sound effects.
- Active matches pause when the document becomes hidden.

## Data and privacy

No account, backend, network API or persistent match storage was identified in the inspected source. Scores and match state are held in memory.

## Verification status

This README is based on static inspection of `index.html`; no browser, automated, mobile-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-sumo.md).

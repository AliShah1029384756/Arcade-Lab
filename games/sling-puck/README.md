# Sling Puck — Arcade Lab

A fast elastic-launch puck game for local two-player matches or solo play against a CPU opponent.

## Play

[Play Sling Puck on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/sling-puck/)

## Game rules and modes

- **2 Players:** Player 1 controls the cyan pucks on the lower half; Player 2 controls orange pucks on the upper half.
- **Vs CPU:** the player controls cyan while the CPU launches orange pucks automatically.
- Each side starts with five pucks.
- Pull a puck away from its resting position and release to launch it through the open centre gate.
- The first side to move all five of its pucks onto the opponent's half wins.

## Controls

- **Mouse:** click and drag a puck backwards, then release to launch.
- **Touch:** press and drag a puck backwards, then lift your finger to launch.
- Pull distance determines launch power, up to the game's maximum sling distance.
- Use **Start Game**, **Pause / Resume**, **Reset Match** and **Sound** controls as needed.
- The game includes separate local two-player and CPU modes.

## Implementation

- Standalone HTML page with embedded CSS and vanilla JavaScript.
- Canvas 2D board, cached background/puck sprites, elastic sling visualization and puck physics.
- Pointer-independent mouse and touch event handling, including touch cancellation.
- Velocity-based puck movement, friction, wall and centre-gate boundary handling, and pairwise puck collision response.
- CPU selects an available puck and launches it toward a randomized target near the centre gate.
- `requestAnimationFrame` loop with capped frame delta.
- ResizeObserver-based canvas sizing, device-pixel-ratio cap and orientation-change resize handling.
- Synthesized collision and launch sounds via Web Audio API.

## Data and privacy

No account, server API or persistent score storage was identified in the inspected page. Match state and scores remain in memory.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-sling-puck.md).

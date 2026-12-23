# Neon Snake — Arcade Lab

**Genre:** Single-player grid-based classic arcade.  
**Objective:** Collect glowing food, grow the snake and avoid walls and your own tail.  
**Controls:** Arrow keys/WASD, mobile swipe or on-screen directional pad. Space/Escape or Pause button pauses; Restart starts a new run.

## Features
24×24 grid, three difficulty settings (Easy/Normal/Hard), score and level progression, increasing speed, local best score, particle pickup effect and optional sound.

## Implementation
Standalone HTML/CSS/vanilla JavaScript, Canvas 2D, requestAnimationFrame with accumulated fixed-step movement, Pointer Events and Web Audio. Best score uses localStorage key `arcadeLab.neonSnake.best`. No backend, account or external game engine.

## QA status
Gameplay rules are implemented in source, but actual mobile/desktop, swipe cancellation, late-level speed, accessibility and reduced-motion checks remain pending. See the central [source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-neon-snake.md).

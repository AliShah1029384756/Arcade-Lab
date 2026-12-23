# Space Invaders — Arcade Lab

**Genre:** Single-player fixed-screen arcade shooter.  
**Objective:** Clear alien waves, avoid enemy fire and protect the ship.  
**Controls:** Left/Right arrows or A/D to move; Space to fire; P/Escape to pause. On mobile, drag across the playfield or use the left/right/fire buttons.

## Features
Progressive alien formations and firing, three starting lives (up to five), destructible shields, local best score, pause/restart, sound and seven collectible power-ups: extra life, double ship, rapid fire, shield, spread shots, freeze and bomb.

## Implementation
Standalone HTML/CSS/vanilla JavaScript, Canvas 2D (logical 480×640), requestAnimationFrame, ResizeObserver and Pointer Events. Web Audio tones, Canvas particles/screen shake and localStorage key `arcade-space-best`. No backend, account or external game engine.

## QA status
Mobile and desktop controls, later-wave difficulty, collisions, power-up stacking, accessibility and performance require actual browser/device testing. See the central [source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-space-invaders.md).

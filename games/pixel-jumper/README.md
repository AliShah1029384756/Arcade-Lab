# Pixel Jumper — Arcade Lab

Climb an endless vertical platform course, bounce automatically on landing, collect gems and chase a personal height record.

## Play

[Play Pixel Jumper on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/pixel-jumper/)

## Gameplay and rules

The player moves horizontally with acceleration, friction and capped horizontal speed. Landing on a platform while descending triggers an automatic bounce; spring platforms provide a stronger bounce, while moving platforms oscillate horizontally. The player can use a second mid-air jump once before landing resets the jump count. Horizontal movement wraps across the left and right screen edges. The camera follows the player upward once the player reaches the upper portion of the viewport; platforms and gems shift with the camera while new platforms are generated above. Gems increase the gem counter. Falling below the visible playfield ends the run. Height is derived from the highest camera displacement; the best height is saved locally.

## Controls

Keyboard: Left/Right arrows or A/D steer; Space or Up Arrow triggers the extra mid-air jump; P or Escape pauses/resumes. Touch: hold LEFT or RIGHT to steer and tap DOUBLE JUMP for the second jump. Pause, Sound and Restart buttons are available. Pointer capture is used for held direction controls and released on pointerup, pointercancel or lostpointercapture.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D; requestAnimationFrame with capped frame delta; procedural platform/gem generation; moving/spring platform physics; camera scrolling; Pointer Events and pointer capture; keyboard state; localStorage best height; Web Audio API; visibilitychange auto-pause; responsive canvas presentation.

## Data and privacy

Single-player endless platform game. Best height is stored locally under arcadeLab.pixelJumper.best. No backend, account or network API identified.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-pixel-jumper.md) for source observations and pending QA.

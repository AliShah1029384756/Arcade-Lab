# Space Impact — Arcade Lab

Pilot a starfighter through enemy waves, hold fire to shoot, dodge incoming projectiles and collect energy drops to restore shields.

## Play

[Play Space Impact on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/space-impact/)

## Gameplay and rules

The player ship moves within a bounded 560×620 playfield. Enemies spawn at the right edge and move left with vertical oscillation. Standard enemies have one hit point; heavy enemies have three and award more points. Enemies periodically fire aimed projectiles toward the player's current vertical position. Hold fire to emit player shots at a fixed cooldown. Destroying enemies awards score; some defeated enemies drop cyan energy pickups that restore one shield (up to five) and award bonus points. Player damage removes one shield and grants a short invulnerability window. Wave number increases every 450 score points and raises enemy speed/spawn pressure. The run ends when shields reach zero. Best score is stored locally.

## Controls

Keyboard: Arrow keys or WASD to move; hold Space to fire; P or Escape pauses/resumes. Touch: use the on-screen four-way D-pad and hold FIRE, or drag the ship directly within the playfield. Pause, Restart and Sound On/Off buttons are available. Pointer capture is used for held D-pad/fire controls and for ship dragging; pointerup, pointercancel and lostpointercapture release drag/held state. The canvas and touch controls have accessible labels.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D; requestAnimationFrame with capped frame delta; entity arrays for player bullets, enemies, enemy shots, pickups and particles; circle-distance collision; score-based wave/spawn scaling; Pointer Events and pointer capture; keyboard state; localStorage best score; Web Audio API; visibilitychange auto-pause; responsive layout and on-screen D-pad/fire controls.

## Data and privacy

Single-player shooter. Best score stored locally under arcadeLab.spaceImpact.best. No backend, account or network API identified.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-space-impact.md) for source observations and pending QA.

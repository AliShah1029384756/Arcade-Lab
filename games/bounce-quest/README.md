# Bounce Quest — Arcade Lab

Roll and bounce through three platform levels, collect every star, avoid spikes and reach the exit portal.

## Play

[Play Bounce Quest on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/bounce-quest/)

## Gameplay

The player accelerates horizontally with friction, jumps while grounded, falls under gravity, lands on platforms, collects stars and must collect all stars before the portal activates. Spikes or falling below the playfield trigger a respawn with temporary invulnerability. Clearing the first two levels advances to the next; completing all three records the fastest elapsed time.

## Controls

Keyboard: A/D or Left/Right to move; Space, W or Up to jump. Touch: hold LEFT/RIGHT and tap JUMP. Pause/resume, restart and sound controls are provided.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D; requestAnimationFrame with capped delta; Pointer Events and pointer capture; keyboard state; Web Audio; localStorage best completion time; visibilitychange auto-pause.

## Data and privacy

Three-level single-player platform game. Best completion time is persisted locally. No backend or account system was identified.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-bounce-quest.md) for observations and pending QA.

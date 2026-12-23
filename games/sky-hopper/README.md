# Sky Hopper — Arcade Lab

A one-touch flight challenge: flap to stay airborne, pass through pipe gaps, avoid collisions and build a personal-best score.

## Play

[Play Sky Hopper on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/sky-hopper/)

## Gameplay and rules

The player bird remains horizontally fixed while obstacle pipes scroll from right to left. Gravity continuously accelerates downward velocity; each flap sets a strong upward velocity. Passing fully beyond a pipe awards one point. Scroll speed increases with score up to a cap, while the gap narrows in score-based steps to a minimum. Collision with the top boundary, ground or either pipe ends the run. Medal thresholds are Bronze at 10, Silver at 20 and Gold at 30. The best score is updated during the run and stored locally.

## Controls

Mobile: tap the playfield to flap. Desktop: Space, Up Arrow, W or click/tap the playfield. Escape pauses/resumes. Start Flight, Pause, Restart and Sound On/Off controls are provided. The canvas has an accessible label describing the tap/Space interaction.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D; requestAnimationFrame with capped frame delta; circle-versus-rectangle collision checks; procedural pipe spacing/placement; particle effects; Pointer Events; keyboard events; localStorage; Web Audio API; devicePixelRatio-aware canvas resize (capped at 2); visibilitychange auto-pause; responsive CSS and reduced-motion media query.

## Data and privacy

Single-player endless score challenge. Best score stored locally under arcadeLab.skyHopper.best. No backend, account or external game API identified.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-sky-hopper.md) for source observations and pending QA.

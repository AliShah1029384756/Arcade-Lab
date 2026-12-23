# Neon Maze — Arcade Lab

Navigate five generated neon mazes, collect every energy orb, unlock each exit and complete the full run as quickly as possible.

## Play

[Play Neon Maze on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/neon-maze/)

## Gameplay and rules

Each level creates a 13×13 maze using randomized depth-first carving. A breadth-first traversal from the start identifies a farthest reachable cell for the exit. Each maze contains 5 + level-index energy orbs, all of which must be collected before the exit can be used. Each level has its own countdown (85, 80, 75, 70 and 65 seconds). Completing levels 1–4 loads the next maze; completing the fifth ends the run. Best completion time is measured across the full five-maze run and stored locally. The maze is regenerated for each new run.

## Controls

Keyboard: Arrow keys or WASD move one cell at a time; Escape or P pauses/resumes. Touch: use the on-screen directional pad; each pointer press triggers one movement step. Buttons provide start/next/resume, pause, sound and restart.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D; randomized DFS maze carving; BFS distance traversal for exit placement; requestAnimationFrame with capped delta; keyboard events; pointerdown directional-pad controls; localStorage best completion time; Web Audio API; visibilitychange auto-pause.

## Data and privacy

Single-player timed maze game. Best total completion time is stored locally under arcadeLab.neonMaze.best. No backend, account or network API identified.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-neon-maze.md) for source observations and pending QA.

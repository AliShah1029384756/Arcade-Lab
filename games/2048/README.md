# 2048 — Arcade Lab

Swipe or use arrow/WASD keys to merge equal tiles, increase the score and reach 2048. Includes one-step undo and a locally stored best score.

## Play

[Play 2048 on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/2048/)

## Gameplay

The game is a 4×4 grid with random 2/4 tile spawning, merge-once-per-move line compression, score gain, 2048 milestone with continue option, no-moves game-over state, undo snapshot and sound toggle.

## Controls

Keyboard: Arrow keys or W/A/S/D. Touch: swipe in one of four directions on the board. Controls: New Game, Undo and Sound. The board uses pointer capture for swipe input.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; DOM grid rendering; localStorage best score; Web Audio oscillator tones; Pointer Events swipe detection.

## Data and privacy

A 4×4 numeric puzzle with in-memory board/score and local best-score persistence. No server API or account system was identified.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-2048.md) for observations and pending QA.

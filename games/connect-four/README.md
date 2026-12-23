# Connect Four — Arcade Lab

A standalone, browser-based Connect Four game for local two-player matches or solo play against the computer.

## Play

[Play Connect Four on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/connect-four/)

## Game modes

- **2 Players:** take turns on the same device.
- **Vs Computer:** play as Player 1 against the CPU.
- **CPU difficulty:** Easy, Smart and Expert.
- **Objective:** connect four discs horizontally, vertically or diagonally before the opponent.

## Controls

- Tap or click a board cell or the arrow above a column to drop a disc.
- On desktop, press **1–7** to select a column.
- Use **New Game** to reset the board.
- Use **Undo Move** to take back the most recent move (in CPU mode, the paired human/CPU turn is undone).
- Toggle sound from the game controls.

## Implementation

- Self-contained HTML, CSS and vanilla JavaScript.
- Seven-column, six-row grid with gravity-based disc placement.
- Win detection checks horizontal, vertical and both diagonal directions.
- CPU uses immediate win/block checks and depth-limited minimax with alpha-beta pruning for Smart/Expert play; Easy selects an available column randomly.
- Move history supports undo.
- Accessible button-based board cells and column controls with labels and visible keyboard focus.
- Shared Arcade Lab theme stylesheet and favicon.

## Data and privacy

The inspected game contains no account system, server API or persistent score storage. Match state and undo history exist in page memory and reset with a new game or page reload.

## Verification status

This README describes features confirmed by static inspection of `index.html`. No browser, automated, mobile-device, performance or accessibility test is claimed by the accompanying source audit.

See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-connect-four.md) for implementation notes and QA priorities.

# Tic Tac Toe — Arcade Lab

A responsive three-in-a-row game with local two-player play and three CPU difficulty levels.

## Play

[Play Tic Tac Toe on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/tic-tac-toe/)

## Game modes

- **2 Players — Local:** pass the device between X and O.
- **1 Player — Vs CPU:** play as X against the computer as O.
- **CPU difficulty:** Easy, Smart and Expert.
- **Objective:** complete a horizontal, vertical or diagonal line of three marks. If all nine cells fill without a line, the round is a draw.

## Controls

- Tap or click an empty square to place a mark.
- On desktop, press **1–9** to select the corresponding cell (left-to-right, top-to-bottom).
- Press **Escape** to start a new round.
- Use **New Round**, **Reset Score** and **Sound** controls as needed.

## Implementation

- Self-contained HTML, CSS and vanilla JavaScript.
- Nine button-based board cells with accessible row/column labels and live status announcements.
- Eight winning-line combinations checked after each move.
- Easy CPU uses random legal moves; Smart prioritizes immediate wins/blocks, center and corners; Expert uses recursive minimax.
- Match scoreboard tracks X wins, O wins and draws for the current page session.
- Responsive CSS layout, touch-friendly controls, focus-visible states and reduced-motion styling.
- Synthesized sound through the Web Audio API.

## Data and privacy

No backend, account, external API or persistent score storage was identified in the inspected source. Board state and scoreboard are in memory and reset on page reload.

## Verification status

This documentation is based on static inspection of `index.html`. No live browser, automated, mobile-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-tic-tac-toe.md).

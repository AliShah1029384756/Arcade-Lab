# Minesweeper — Arcade Lab

Clear a minefield by revealing safe tiles and marking suspected mines, using number clues to reason about neighboring hazards.

## Play

[Play Minesweeper on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/minesweeper/)

## Gameplay and rules

Three difficulty settings are implemented: Easy 9×9 with 10 mines, Medium 12×12 with 22 mines, and Hard 16×16 with 40 mines. The first revealed tile is guaranteed safe, and the initial mine placement also excludes that tile's immediate neighbors. Revealed numbers show adjacent mine counts. Empty cells recursively expand to connected safe neighbors. Flag mode marks/unmarks suspected mines; flags are capped at the total mine count and the remaining-mine counter updates. Revealing a mine ends the run; revealing every safe tile wins. The elapsed-time counter starts on the first reveal and stops on win/loss.

## Controls

Tap/click a cell to reveal it while Reveal mode is active. Switch to Flag mode before tapping a suspected mine; right-click/context menu also toggles a flag. Difficulty buttons start a new board. Face, New Game and Play Again reset the current difficulty. View Board dismisses the result overlay.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; DOM-generated button grid with CSS Grid; Set collections for mines/revealed/flags; iterative stack-based flood fill; Math.random mine placement; setInterval elapsed timer; native button click and contextmenu events; responsive CSS and shared Arcade Lab theme stylesheet.

## Data and privacy

Single-player logic puzzle. No localStorage persistence, account, backend, network API or remote leaderboard identified. Board and timer state exist only in memory for the current run.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-minesweeper.md) for source observations and pending QA.

# Sudoku — Arcade Lab

Solve a generated 9×9 Sudoku by filling every row, column and 3×3 box without repeating numbers. Three difficulty levels add pencil notes, hints, mistakes and a timer.

## Play

[Play Sudoku on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/sudoku/)

## Gameplay and rules

The game generates a valid completed 9×9 solution by shuffling row bands, rows within bands, column stacks, columns within stacks and digits. It then removes clues while retaining a unique solution. Easy removes 34 cells, Medium 45 and Hard 52. Select an editable cell and enter a digit 1–9. In Notes mode, digits toggle as pencil candidates. Erase clears an editable cell. A hint reveals the solution digit in a selected or first available empty cell; three hints are available. Entering a digit that differs from the generated solution increments the mistake count; the game ends at three mistakes. Filling every cell to match the generated solution wins. Timer starts when Start Puzzle is pressed, pauses with the pause overlay and stops on win/loss. New game or difficulty change generates a fresh puzzle.

## Controls

Tap/click a cell, then tap a number on the on-screen 1–9 pad. Keyboard: 1–9 enters digits, Backspace/Delete erases, N toggles Notes and Escape pauses/resumes. Use Easy, Medium or Hard, New, Notes, Erase, Hint and Pause controls. Cells are native buttons with row/column/value aria-labels; the board has role=grid and an accessible label. Visible focus styling is provided.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; DOM-created native button grid; CSS Grid; randomized valid Sudoku solution construction; recursive backtracking solution counter with a two-solution cutoff to preserve uniqueness; candidate calculation; pencil-note Sets; setInterval timer; visibilitychange auto-pause; responsive CSS and reduced-motion media query; ARIA grid/cell labels and focus-visible styling.

## Data and privacy

Single-player puzzle. Timer, board, mistakes, hints and notes are held in memory for the current game. No localStorage, backend, account or external API identified.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-sudoku.md) for source observations and pending QA.

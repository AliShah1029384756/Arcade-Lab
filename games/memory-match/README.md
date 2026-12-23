# Memory Match — Arcade Lab

Flip cards to find matching pairs, track your moves and time, and choose from three difficulty levels.

## Play

[Play Memory Match on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/memory-match/)

## Gameplay and rules

Easy uses 8 pairs (16 cards), Medium 10 pairs (20 cards) and Hard 12 pairs (24 cards). The deck is shuffled from a symbol set and rendered as a four-column grid. The first selected card remains revealed; a second selection increments the move count. Matching pairs remain face up and become disabled. Non-matching cards stay visible briefly (850 ms) before turning face down. The timer begins on the first card flip and stops when every pair is found. A completion dialog reports pairs, moves and elapsed seconds. Changing difficulty or choosing New Game rebuilds the deck and resets the timer and counters.

## Controls

Tap/click any face-down card to reveal it. Select a second card to test a match. Use Easy, Medium or Hard to change pair count; New Game or Play Again resets the current difficulty. Sound On/Off toggles synthesized tones. Cards are native buttons with changing aria-labels; the status line uses aria-live.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; DOM-created native button cards; CSS Grid and 3D CSS transforms; Fisher–Yates-style in-place shuffle; setInterval elapsed timer; setTimeout mismatch delay; Web Audio API; responsive CSS; aria-live status and aria-pressed sound state.

## Data and privacy

Single-player memory puzzle. No localStorage, backend, account or network API identified. Deck, moves and timer exist only in memory for the current game.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-memory-match.md) for source observations and pending QA.

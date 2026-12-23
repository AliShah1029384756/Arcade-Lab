# Reflex Race — Arcade Lab

Race to tap when the signal turns green, avoid false starts and beat the CPU or a second player in a first-to-three match.

## Play

[Play Reflex Race on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/reflex-race/)

## Gameplay and rules

Choose 2 Players or VS CPU. Each round begins with a randomized wait of approximately 1.7–4.3 seconds. Tapping before the green signal is a false start and awards a point to the opponent. Once green appears, the first valid tap wins the round. In CPU mode, the simulated opponent responds after a randomized 210–600 ms delay. The first player to three points wins the match. Local two-player mode records each player's reaction times and displays average reaction time; CPU mode labels the opponent as CPU. Timers are cleared when a round resolves, a new match starts or the page becomes hidden.

## Controls

Touch/pointer: tap the corresponding player's lane when it turns green. Local keyboard: A or Space for Player 1; L for Player 2. Choose 2 Players or VS CPU before starting. Start Match and New Match reset scores; Sound toggles synthesized effects. When the page is hidden during waiting or signal phases, the round is cancelled and the player is prompted to start again.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; native buttons and Pointer Events; keyboard events; performance.now() high-resolution reaction timing; randomized setTimeout round/CPU timers; Web Audio API; responsive two-lane layout; aria-live status; visibilitychange timer cleanup.

## Data and privacy

Local versus or CPU reaction game. Scores and reaction-time samples exist in memory for the current match only. No localStorage, backend, account or network API identified.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-reflex-race.md) for source observations and pending QA.

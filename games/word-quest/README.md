# Word Quest — Arcade Lab

Guess a hidden five-letter word in six attempts. Colour feedback shows correct-position, misplaced and absent letters, with daily and practice modes plus shareable results.

## Play

[Play Word Quest on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/word-quest/)

## Gameplay and rules

Each puzzle has six rows of five letters. Submit a five-letter guess that exists in the built-in VALID word set. Exact-position letters become green/correct; letters present elsewhere in the answer become yellow/present, accounting for repeated letters by consuming matched answer positions; remaining letters are absent. The on-screen keyboard updates its letter colours using the strongest known state. Guessing the answer wins; using all six guesses loses and reveals the answer. Daily mode selects a word by UTC-like epoch-day index (Math.floor(Date.now()/86400000) modulo the fixed WORDS array); practice mode selects a random word from that array. A streak increments on a win and resets on a loss. Share Result creates a coloured-square summary and uses Web Share where available, otherwise clipboard copy.

## Controls

Use the on-screen QWERTY keyboard or a physical keyboard. Letters enter the current row; Enter submits; Backspace removes the last letter. New Practice starts a random practice round. Share Result opens the native share sheet or copies a result summary. The message area uses aria-live; the board has role=grid and an accessible label; keyboard keys are native buttons.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; fixed six-by-five DOM grid; built-in answer and accepted-word sets; duplicate-aware Wordle-style feedback algorithm; dynamically generated native QWERTY buttons; global keyboard handling; localStorage streak; Date.now() day-index daily selection; Web Share API with Clipboard API fallback; aria-live status; responsive CSS.

## Data and privacy

Streak stored locally under arcadeLab.wordquest.streak. The current board and result are in memory only. Daily word selection is deterministic from the current epoch day and bundled word list; no server/account or network API identified. Sharing sends/copies the result text and current page URL only when the user activates Share Result.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-word-quest.md) for source observations and pending QA.

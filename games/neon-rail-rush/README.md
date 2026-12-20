# Neon Rail Rush — Game 026

A rebuilt, touch-first three-lane endless runner for Arcade Lab (build 2.0.0). The game uses standalone HTML, CSS, Canvas and JavaScript and is hosted on GitHub Pages.

## Core gameplay

- Three lanes with responsive lane switching.
- Trains require a lane change; barriers require a jump; overhead signs require a slide.
- Double jump is supported.
- Coin lines, magnet pickups and shield pickups.
- Speed gradually increases during a run.
- Personal best is saved locally. The previous build's personal-best value is migrated when the new build first loads.
- Start, pause, resume, restart and run-summary screens.

## Mobile controls

- Swipe left/right to switch lanes.
- Swipe up to jump; a second tap can double-jump.
- Swipe down to slide.
- Large on-screen touch buttons are available for every action.
- The playfield uses the available screen space and adapts to portrait and landscape layouts.
- HUD values use fixed-width numeric presentation and do not alter the game area's layout as distance grows.

## Desktop controls

- Arrow keys or WASD to move, jump and slide.
- Escape pauses the run.
- Fullscreen is supported where the browser allows it.

## Audio, haptics and local data

Sound and vibration can be toggled. Personal best and preferences are stored in browser localStorage on the current device. No account, paid API, backend or external game service is required.

## Rebuild notes

Build 2.0.0 replaces the previous crowded page layout and the older layered HUD/control arrangement with a compact mobile-first game screen. Legacy modes, cheat console, local leaderboard and career dashboard were intentionally left out of this core rebuild so the main game can be stabilized before optional systems are reconsidered.

## QA status

The source has been syntax-checked and duplicate HTML IDs were checked. Real-device gameplay, touch feel, collision fairness, landscape behavior, frame rate, sound, vibration and GitHub Pages deployment still require manual verification.
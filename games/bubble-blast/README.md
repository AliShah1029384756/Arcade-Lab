# Bubble Blast — Arcade Lab

Aim and fire coloured bubbles, match groups of three or more, drop unsupported clusters and clear the board while managing limited special powers.

## Play

[Play Bubble Blast on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/bubble-blast/)

## Gameplay and rules

- Aim a bubble projectile into the staggered hex-style board.
- Match at least three connected bubbles of the same colour to remove the group.
- Bubbles no longer connected to the top row fall away and award additional points.
- The next projectile colour is selected from colours currently present on the board.
- New rows are added after a level-dependent number of shots. Reach the danger line and the run ends.
- Score thresholds advance levels; clearing the board awards a bonus and creates a new board.
- Three special powers are available: Bomb (nearby area clear), Rainbow (colour-matching helper) and Lightning (row clear). Charges are limited and can be replenished as levels advance.
- The current and next bubbles can be swapped.

## Controls

- **Touch:** drag to aim and release to fire; tap the next-bubble area to swap.
- **Mouse:** move to aim and click to fire.
- **Keyboard:** Left/Right or A/D adjusts aim; Space/Enter fires or starts; X swaps.
- Use the on-screen power buttons, pause/resume/quit, mute and share controls.

## Implementation

Standalone HTML/CSS/vanilla JavaScript with Canvas 2D, a staggered-grid board model, graph traversal for colour groups, top-connected component detection, requestAnimationFrame rendering, Pointer Events, keyboard input, Web Audio sound effects and clipboard-based score sharing.

## Data, privacy and attribution

The best score is stored locally in browser localStorage under `bubble_shooter_best_v1`. No server API, account or online leaderboard was identified. The page credits the adapted original game concept/code from [mashukui/web-games](https://github.com/mashukui/web-games) under the MIT License. Preserve the included attribution and license notice; the underlying game should not be presented as wholly original work.

## Verification status

This README reflects static source inspection; no browser, automated, physical-device, performance or accessibility testing is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-bubble-blast.md) for detailed mechanics, provenance, risks and QA priorities.

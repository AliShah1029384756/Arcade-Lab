# Penalty Shootout — Arcade Lab

A browser-based penalty shootout game featuring solo play against a CPU goalkeeper/opponent and same-device two-player matches.

## Play

[Play Penalty Shootout on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/penalty-shootout/)

## Match rules and modes

- **1 Player — Vs CPU:** take penalties and move the goalkeeper to defend CPU shots.
- **2 Players — Local:** take turns shooting and defending on the same device.
- A regulation shootout begins with five kicks per side.
- If the score remains tied after regulation, the game proceeds to sudden death.
- A shot is a goal when it reaches the goal area and is not within the keeper's save range; otherwise it is saved or wide.
- The match ends when the remaining kicks make the outcome mathematically decisive, or when a sudden-death lead is established.

## Controls

- Tap or drag inside the pitch to aim at a target in the goal.
- Hold **SHOOT** to charge power, then release; a quick button click also takes a shot.
- When defending against the CPU, drag the goalkeeper left or right.
- Keyboard: **A / Left Arrow** moves the keeper left; **D / Right Arrow** moves it right; **Space** charges/releases a shot.
- Use **New Match** to reset the score and kick sequence.
- Toggle sound from the sound control.

## Implementation

- Standalone HTML page with embedded CSS and vanilla JavaScript.
- Canvas 2D pitch, goal, goalkeeper, ball animation and particle effects.
- Pointer Events with pointer capture for pitch aiming and keeper movement.
- Animation driven by `requestAnimationFrame`, with a capped frame delta.
- CPU shot targeting and keeper response; local mode alternates shooting and defending roles.
- Shot-power charging, score/kick indicators, regulation and sudden-death flow.
- Synthesized effects through Web Audio API.

## Data and privacy

No account, server API or persistent score storage was identified in the inspected page. Match state and score remain in page memory.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-penalty-shootout.md) for observations and pending QA.

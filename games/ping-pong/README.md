# Ping Pong — Arcade Lab

A neon-styled table-tennis arcade game with solo CPU play and same-device two-player mode.

## Play

[Play Ping Pong on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/ping-pong/)

## Game modes and rules

- **1 Player:** control the lower paddle and play against the CPU.
- **2 Players:** share the screen; each player controls their own half.
- **First to five:** the first player to reach five points wins the match.
- Paddle position influences the outgoing ball angle; rally speed increases after paddle hits.

## Controls

- **Touch / pointer:** drag on your half of the table to move your paddle.
- **Keyboard:** Player 1 uses **A/D**; Player 2 uses **Left/Right arrows**. In CPU mode, the arrow keys also control the lower paddle.
- **Pause / Resume:** use the pause control or resume action.
- **Restart:** start a fresh match.
- **Sound:** toggle synthesized game sounds.

## Implementation

- Self-contained HTML, CSS and vanilla JavaScript.
- Canvas 2D rendering with a responsive logical playfield and device-pixel-ratio scaling.
- `requestAnimationFrame` game loop with a capped frame delta.
- Pointer Events and pointer capture for drag controls.
- CPU paddle tracking, paddle collision response, wall bounces, scoring, particle effects and synthesized audio through Web Audio API.
- ResizeObserver-based canvas resizing, with a window-resize fallback.
- Active play pauses when the document becomes hidden.

## Data and privacy

No account, backend, network API or persistent score store was identified in the inspected page. Match scores and game state are held in memory.

## Verification status

Features above are confirmed by static inspection of `index.html`. Real browser gameplay, multi-touch behavior, physical-device compatibility, performance and accessibility remain unverified; see the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-ping-pong.md).

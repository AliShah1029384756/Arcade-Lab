# Brick Breaker — Arcade Lab

**Genre:** Single-player classic paddle-and-ball arcade.  
**Objective:** Keep the ball in play and clear each brick formation.  
**Controls:** Drag/tap the playfield or use Left/Right arrows and A/D; Space launches a stuck ball or pauses.  
**Features:** Three lives, progressive levels, multi-hit bricks, local best score, wider-paddle/multi-ball/slow-motion power-ups, sound toggle and visibility pause.

## Implementation
Standalone HTML with embedded CSS and vanilla JavaScript; Canvas 2D rendering; requestAnimationFrame loop; pointer and keyboard input; Web Audio tones; localStorage key `arcade-brick-best`. No backend, account, external game engine or remote API.

## QA status
Source includes desktop and narrow-screen canvas layouts. Actual browser, mobile, collision, power-up timer, pause/continue and accessibility tests remain pending. See the central [source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-brick-breaker.md).

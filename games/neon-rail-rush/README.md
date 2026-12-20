# Neon Rail Rush — Game 026

A standalone, mobile-first endless runner for Arcade Lab (build 1.6.2). The game is built with HTML, CSS, Canvas and JavaScript and is hosted on GitHub Pages.

## Game modes

| Mode | Rules | Ranking |
|---|---|---|
| Classic | Endless balanced run with gradually increasing speed | Ranked |
| Time Attack | Survive for 60 seconds and maximize distance | Separate ranked record |
| Survival | Faster pace and tighter obstacle spacing | Separate ranked record |
| Zen Run | Relaxed pace; obstacles do not end the run | Unranked |

Each ranked mode keeps its own best distance and local top-run list. Zen and cheat-enabled runs are excluded from ranked records.

## Controls

- **Touch:** swipe left/right to change lanes, swipe up to jump, swipe down to slide.
- **On-screen controls:** LEFT, JUMP, SLIDE, RIGHT.
- **Keyboard:** Arrow keys or WASD; Space jumps; Escape pauses.
- **Double jump:** tap jump again while airborne.
- **Pause:** use the pause control or switch away from the page.

## Game systems

- Three-lane procedural track and obstacle waves.
- Trains, jump barriers, slide signs, coins, magnet and shield pickups.
- Obstacle approach warnings, starting collision grace and shield protection.
- Combo scoring, a daily 35-coin challenge that carries progress across runs, achievements, unlockable runner palettes and a personal-best run summary.
- Four distinct visual environments: Neon City skyline, Sunset Line sun disc, Cyber Tunnel archways and Aurora Express glow effects.
- Animated aurora ribbons, trackside light pulses, high-speed streaks, runner lean/limb motion, pulsing Magnet/Shield fields and refreshed arena vignette.
- Animated runner arm/leg movement, brighter train lighting and responsive button feedback.
- Daily 35-coin challenge now grants a one-time +50 bonus coins reward per calendar day, with an on-screen completion state.
- In-run coin milestones (10 and 25 coins) add achievement goals.
- Sound and vibration preferences.
- Local career statistics, per-mode personal bests and local leaderboards; cheat/Zen runs do not inflate progression currency, daily rewards or career distance/coin totals.
- Fullscreen support and responsive portrait/landscape layouts, with a stable mobile HUD that cannot expand or shift when distance digits grow.
- Optional cheat console; cheat runs are unranked.

## Local data and privacy

Progress and preferences are stored in browser localStorage. They are specific to the current browser/device and are not synchronized between devices. Clearing browser site data resets local progress. The game does not require an account, server, paid API or online backend.

## Project constraints

- Static HTML/CSS/Canvas/JavaScript.
- GitHub Pages hosting.
- No paid services, external game APIs or backend dependency.
- Designed for touch-first mobile play while retaining desktop keyboard controls.

## Quality status

The source is syntax-checked after code changes. A source-level review covers obstacle pacing, mode-specific scoring, local-data recovery and responsive controls. Real-device playtesting (Android touch input, sustained frame rate, collision feel, audio and vibration) must still be completed before describing the game as fully QA-approved.

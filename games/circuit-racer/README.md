# Circuit Racer — Arcade Lab

A standalone top-down circuit-racing game prototype. It is intentionally distinct from **Traffic Racer** (three-lane endless highway driving) and **Car Parking Challenge** (precision parking).

## Current build: Phase 4 — game modes

- Modern top-down circuit visual with asphalt, kerbs, grass and a start/finish marking.
- Custom Canvas-rendered player sports car and four coloured AI rivals.
- AI rivals follow the oval circuit at different pace settings.
- AI rivals start staggered behind the player on the starting grid.
- Three selectable modes: Quick Race, Time Trial and Endless Drive.
- Quick Race: three laps against four AI rivals.
- Time Trial: three solo laps focused on personal-best lap times.
- Endless Drive: a 120-second solo session with unlimited laps.
- Four sequential checkpoint sectors and lap validation.
- Live lap counter and race-position indicator.
- AI proximity collisions push the player car, reduce speed and create sparks.
- Rechargeable nitro boost with an on-screen energy meter and exhaust flame.
- Drift mode with stronger steering response, tyre smoke and fading skid marks.
- Nitro and drift work with both keyboard and dedicated mobile hold controls.
- Sequential checkpoint state starts with the start/finish sector registered, allowing a valid first lap.
- Quick Race AI lap limit now uses the configured race lap count (fixes an undefined constant in the AI update loop).
- Endless Drive keeps its remaining-time status visible during play.
- Best lap saved locally using LocalStorage.
- Acceleration, braking, reverse, speed-sensitive steering and passive drag.
- Off-road slowdown and automatic recovery.
- Camera follows the player car.
- Mobile pointer/touch controls and WASD / arrow-key controls.
- Pause, resume, restart and sound toggle.
- Automatically pauses and clears held controls when the browser tab/app becomes hidden.
- Responsive Canvas sizing and device-pixel-ratio cap.

## Controls

- W / Up: accelerate
- S / Down: brake / reverse
- A / Left: steer left
- D / Right: steer right
- Space / Escape: pause or resume
- Shift: drift
- X: nitro boost
- Mobile: hold steering, drive, drift and nitro controls

## Technical

- Single-file HTML/CSS/JavaScript Canvas build for easy GitHub Pages hosting.
- No backend, account, paid API, game engine or third-party runtime dependency.
- Local best-lap storage; no online leaderboard or account sync.

## Next phases

1. Mode QA: verify mode switching, lap completion, the 120-second timer and personal-best storage.
2. Content: additional tracks, difficulty settings and Championship mode.
3. Final browser/device QA and integration into the Arcade Lab game shelf.

## QA status

The JavaScript source passes a syntax compilation check after the Phase 4 changes. This is source-level validation only: actual lap completion, mode switching, AI collisions, the Endless timer, nitro/drift feel, touch controls, responsive layout, browser storage and live GitHub Pages behaviour still require hands-on browser/device gameplay testing. Treat this as a development build, not a finished release.

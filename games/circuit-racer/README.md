# Circuit Racer — Arcade Lab

A standalone top-down circuit-racing game prototype. It is intentionally distinct from **Traffic Racer** (three-lane endless highway driving) and **Car Parking Challenge** (precision parking).

## Current build: Phase 3 — driving polish

- Modern top-down circuit visual with asphalt, kerbs, grass and a start/finish marking.
- Custom Canvas-rendered player sports car and four coloured AI rivals.
- AI rivals follow the oval circuit at different pace settings.
- Three-lap race flow with a visual 3-2-1 countdown.
- Four sequential checkpoint sectors and lap validation.
- Live lap counter and race-position indicator.
- AI proximity collisions push the player car, reduce speed and create sparks.
- Rechargeable nitro boost with an on-screen energy meter and exhaust flame.
- Drift mode with stronger steering response, tyre smoke and fading skid marks.
- Nitro and drift work with both keyboard and dedicated mobile hold controls.
- Sequential checkpoint state starts with the start/finish sector registered, allowing a valid first lap.
- Best lap saved locally using LocalStorage.
- Acceleration, braking, reverse, speed-sensitive steering and passive drag.
- Off-road slowdown and automatic recovery.
- Camera follows the player car.
- Mobile pointer/touch controls and WASD / arrow-key controls.
- Pause, resume, restart and sound toggle.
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

1. Driving QA: tune nitro recharge, drift grip, collision feel, lap validation and mobile ergonomics.
2. Modes/content: Quick Race refinements, Time Trial, Endless Drive, Championship and additional tracks.
3. Final browser/device QA and integration into the Arcade Lab game shelf.

## QA status

The JavaScript source passes a syntax compilation check after the Phase 3 changes. This is source-level validation only: actual lap completion, AI collisions, nitro/drift feel, touch controls, responsive layout, browser storage and live GitHub Pages behaviour still require hands-on browser/device gameplay testing. Treat this as a development build, not a finished release.

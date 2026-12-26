# Circuit Racer — Arcade Lab

A standalone top-down circuit-racing game prototype. It is intentionally distinct from **Traffic Racer** (three-lane endless highway driving) and **Car Parking Challenge** (precision parking).

## Current build: Phase 2 — race system

- Modern top-down circuit visual with asphalt, kerbs, grass and a start/finish marking.
- Custom Canvas-rendered player sports car and four coloured AI rivals.
- AI rivals advance around the oval circuit at different pace settings.
- Three-lap race flow with a visual 3-2-1 countdown.
- Four sequential checkpoint sectors and lap validation.
- Live lap counter and race-position indicator.
- Opponent proximity affects player speed.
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
- Mobile: hold the four on-screen driving controls

## Technical

- Single-file HTML/CSS/JavaScript Canvas build for easy GitHub Pages hosting.
- No backend, account, paid API, game engine or third-party runtime dependency.
- Local best-lap storage; no online leaderboard or account sync.

## Next phases

1. Driving polish: nitro, drift, improved collision response, sound and visual effects.
2. Modes/content: Quick Race refinements, Time Trial, Endless Drive, Championship and additional tracks.
3. QA and integration into the Arcade Lab game shelf.

## QA status

The JavaScript source passes a syntax compilation check. Race progression, AI balance, touch controls, responsive layout, browser storage and live GitHub Pages behaviour still require hands-on browser/device gameplay testing. Treat this as a development build, not a finished release.

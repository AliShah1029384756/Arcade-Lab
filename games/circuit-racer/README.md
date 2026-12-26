# Circuit Racer — Arcade Lab

A standalone top-down circuit-racing project. This is intentionally distinct from **Traffic Racer** (three-lane endless highway driving) and **Car Parking Challenge** (precision parking).

## Current build: Phase 1 foundation

- Modern top-down circuit visual with asphalt, kerbs, grass and a start/finish marking.
- Player sports car with custom Canvas rendering.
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

- Single-file HTML/CSS/JavaScript Canvas prototype for easy GitHub Pages hosting.
- No backend, account, paid API, game engine or third-party runtime dependency.
- Local best-lap storage key reserved for upcoming lap timing implementation.

## Roadmap

1. Foundation: track, player car, camera, driving physics and controls.
2. Race system: AI rivals, checkpoints, lap validation, countdown and positions.
3. Driving polish: nitro, drift, collisions, sound and visual effects.
4. Modes/content: Quick Race, Time Trial, Endless Drive, Championship and additional tracks.
5. QA and integration into the Arcade Lab game shelf.

## QA status

Source implementation committed. Syntax and live-device/browser gameplay testing are still required; this phase should be treated as a playable prototype, not a finished release.

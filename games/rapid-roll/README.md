# Rapid Roll

**Category:** Endless & Nokia-inspired Classics  
**Players:** 1  
**Format:** Standalone, mobile-first browser game  
**Runtime:** HTML, CSS, Canvas 2D, JavaScript, Web Audio API  
**Progress:** Implemented; real-device gameplay QA still required.

## Game concept

Rapid Roll is an original Nokia-era-inspired endless survival game. The player steers a glowing ball along a continuously moving track. The track is built from short platform rows with gaps, hazards and collectible sparks. The run gets faster as distance increases.

This is a distinct endless-survival game, not a reskin of Pixel Jumper, Sky Hopper, Traffic Racer or Space Impact.

## Core loop

1. Start a run from the ready screen.
2. Steer left and right to keep the ball on solid track.
3. Avoid broken sections and red hazards.
4. Collect green sparks for a run collection count.
5. Survive as the track scrolls faster.
6. A collision ends the run; distance and best distance are shown.
7. Restart immediately and try to beat the local best.

## Controls

- **Desktop:** Left / Right arrows or A / D.
- **Mobile:** Hold the large LEFT / RIGHT touch controls.
- **Pointer:** Drag horizontally across the playfield.
- **Pause:** Pause button, P or Escape.
- **Restart:** Restart button.

## Features

- Procedurally assembled track rows with one or two gaps.
- Increasing speed and hazard frequency as distance grows.
- Collectible spark diamonds and pickup feedback.
- Spike and bumper hazards.
- Distance, spark count and personal-best HUD.
- Local best score stored on the current device.
- Pause, resume, restart and game-over flow.
- Canvas scaling, pointer controls and safe-area-aware responsive layout.
- Lightweight synthesized sound feedback after user interaction.
- Visibility-change auto-pause to avoid background play.

## Files

- `index.html` — complete independent game; no framework or external runtime dependency.

## QA checklist

- [ ] Test on a narrow Android phone in portrait.
- [ ] Verify left/right holds release correctly after pointer cancellation.
- [ ] Verify drag steering does not scroll the page.
- [ ] Confirm track gaps and hazards are fair and visible.
- [ ] Confirm distance, sparks and best score update correctly.
- [ ] Confirm pause/resume does not create duplicate animation loops.
- [ ] Confirm restart resets every run variable.
- [ ] Confirm Web Audio feedback works after the first user gesture.
- [ ] Test desktop keyboard and browser visibility auto-pause.

The game is marked as implemented, not fully browser-QA-approved, until the checklist is tested on real devices.

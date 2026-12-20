# Neon Rail Rush — QA checklist

## Source checks

- [x] Build 2.0.0 replaces the previous page structure with a touch-first game layout.
- [x] JavaScript parses without syntax errors.
- [x] No duplicate HTML IDs.
- [x] Fixed HUD cards do not expand with distance values.
- [x] Canvas resizes to the game stage without changing the logical game coordinate system.
- [x] Three lanes use consistent lane indices for movement, drawing and collision.
- [x] Single-obstacle spawn waves preserve alternate lanes.
- [x] Train, barrier and sign have distinct collision rules.
- [x] Jump, double jump and slide actions are supported.
- [x] Magnet attracts nearby coins and shield blocks one obstacle hit.
- [x] Pause, resume, restart and game-over flow are present.
- [x] Previous build's personal-best value is migrated into the new save key.
- [x] Sound and vibration settings persist locally.
- [x] Portrait and short-landscape layouts have dedicated responsive rules.

## Manual device checks — pending

- [ ] Android Chrome: start, pause, resume and restart.
- [ ] Android Chrome: swipe in all four directions.
- [ ] Android Chrome: use all four on-screen controls with one thumb.
- [ ] Android Chrome: jump and double-jump over barriers.
- [ ] Android Chrome: slide under signs.
- [ ] Android Chrome: change lanes to avoid trains.
- [ ] Android Chrome: collect coins and test magnet and shield pickups.
- [ ] Android Chrome: verify distance can grow without any layout movement.
- [ ] Android Chrome: verify portrait and landscape layouts.
- [ ] Android Chrome: test sustained play for frame drops or overheating.
- [ ] Desktop browser: test keyboard, Escape pause and fullscreen.
- [ ] Verify personal best and sound/vibration settings after reload.
- [ ] Verify GitHub Pages serves build 2.0.0.

## Release gate

Do not mark the rebuild fully QA-approved until manual checks have been completed on an Android phone and a desktop browser.
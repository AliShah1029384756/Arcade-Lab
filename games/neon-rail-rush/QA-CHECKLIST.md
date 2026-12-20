# Neon Rail Rush — QA checklist

This checklist distinguishes source-level checks from real-device checks. Do not mark the game fully tested until the manual device checks have actually been performed.

## Source / implementation checks

- [x] JavaScript parses without syntax errors after build 1.6.2 updates.
- [x] No duplicate HTML IDs or unresolved JavaScript DOM ID references in the source.
- [x] Animated aurora, speed streaks, arena vignette, runner lean/limb motion and distinct environment landmarks are integrated.
- [x] Active Magnet and Shield states render distinct pulsing player-field effects.
- [x] Daily 35-coin challenge grants a one-time +50 bonus coins reward and persists completion by date.
- [x] 10-coin and 25-coin run milestones award achievements.

- [x] JavaScript parses without syntax errors after the latest source updates.
- [x] Three-lane obstacle waves keep at least two lanes open for each single-obstacle wave.
- [x] Repeated obstacle lanes are avoided where possible.
- [x] Survival pacing has a minimum spawn interval to preserve reaction time.
- [x] Obstacle warning appears earlier in the approach.
- [x] Time Attack ends with a mode-specific completion message.
- [x] Best distance and local leaderboard are separated by game mode.
- [x] Zen and cheat-enabled runs are unranked.
- [x] Sound, vibration, environment, runner and mode preferences persist locally.
- [x] Stored arrays and mode-record data receive basic validation before use.
- [x] Daily coin challenge progress is saved when coins are collected, not on every animation frame.
- [x] Cheat / Zen runs do not add new unlock currency or achievements.
- [x] Each ranked mode retains its own top five local scores.
- [x] Career statistics and mission HUD writes are kept out of unnecessary per-frame updates.
- [x] Active power-up duration is visible in the HUD.
- [x] Run summary calls out a new personal best when a ranked record is beaten.
- [x] Career statistics are sanitized before display.
- [x] Cheat/Zen runs are excluded from career distance and coin totals as well as ranked records and progression currency.
- [x] Daily 35-coin challenge grants its 50-coin bonus once per local calendar day.
- [x] Portrait layout uses a three-column utility control grid; short landscape uses six columns.
- [x] Mobile distance HUD uses a fixed six-track grid (3 + 2 cards) so growing distance values do not reflow the score row.
- [x] Distance DOM text updates only when the displayed whole-metre value changes.
- [x] Mobile touch controls retain larger tap targets and fit narrow screens without button text overflow.

## Manual browser / device checks — pending

- [ ] Android Chrome: start, pause, resume and restart.
- [ ] Android Chrome: swipe left/right, jump, double jump and slide.
- [ ] Android Chrome: test each obstacle type and verify hitboxes feel fair.
- [ ] Android Chrome: collect coins, magnet and shield.
- [ ] Android Chrome: test all four modes and confirm each mode's best score is isolated.
- [ ] Android Chrome: verify sound and vibration toggles persist after reload.
- [ ] Android Chrome: verify environment, runner and selected mode persist after reload.
- [ ] Android Chrome: check layout on narrow portrait screens and landscape.
- [ ] Android Chrome: check sustained play for frame drops, overheating or memory growth.
- [ ] Desktop browser: test keyboard controls, fullscreen and Escape pause.
- [ ] Browser storage disabled / corrupted: verify the game still starts with default progress.
- [ ] GitHub Pages: verify latest commit is deployed and refresh does not serve stale HTML.

## Release gate

The game is not considered fully QA-approved until the pending manual checks have been completed on at least one Android phone and one desktop browser.

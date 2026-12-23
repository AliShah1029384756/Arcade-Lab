# Traffic Racer — Arcade Lab

Drive a three-lane highway, dodge cars and trucks, overtake traffic and use rechargeable nitro to extend your distance record.

## Play

[Play Traffic Racer on GitHub Pages](https://alishah1029384756.github.io/Arcade-Lab/games/traffic-racer/)

## Gameplay and rules

The road has three lanes and the player begins in the centre. Traffic cars spawn in a random lane; approximately 18% are trucks with larger collision dimensions and slower movement. The player changes one lane left or right. Distance increases continuously with speed, and each traffic vehicle passed adds a small distance bonus and increments overtakes. Traffic collision ends the run. Base speed is 250 logical units per second; difficulty rises with distance and affects target speed and spawn interval, with a capped difficulty factor. Nitro starts full at 100, drains at 34 units per second while held and recharges at 7 units per second when not active. Nitro adds a speed boost while available. Best distance is saved locally. Pause cancels the animation frame and releases nitro; resume starts a fresh frame timing baseline.

## Controls

Mobile: swipe horizontally on the playfield to change lanes, or use LEFT/RIGHT controls; hold NITRO for a boost. Desktop: Left/Right arrows or A/D change lanes; hold Space for nitro; P or Escape pauses/resumes. Start Engine, Pause, Restart and Sound On/Off controls are provided. Pointer Events handle steering swipes and nitro press/release, including pointerup, pointercancel and lostpointercapture for nitro.

## Implementation

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D with fixed 420×650 logical playfield; requestAnimationFrame loop using performance.now() and capped delta; three-lane road rendering; procedural car/truck spawning; lane interpolation; axis-aligned collision checks; distance-based speed/spawn scaling; nitro energy drain/recharge; Pointer Events; keyboard events; localStorage best distance; Web Audio API; visibilitychange auto-pause; responsive CSS and touch controls.

## Data and privacy

Single-player endless driving game. Best distance stored locally under arcadeLab.trafficRacer.best. No backend, account or external game API identified.

## Verification status

This README reflects static inspection of `index.html`; no browser, automated, physical-device, performance or accessibility test is claimed. See the [central source audit](https://github.com/AliShah1029384756/portfolio/blob/main/docs/repositories/arcade-lab-traffic-racer.md) for source observations and pending QA.

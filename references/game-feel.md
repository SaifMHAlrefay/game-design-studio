# Game feel

Steve Swink (*Game Feel*, 2009): game feel = **real-time control** of a virtual object in a
**simulated space**, with interactions emphasised by **polish**. Feel is tuned with numbers and
feedback, then tested by hand — repeatedly.

## Input and latency

- 60 fps = 16.7 ms per frame; 30 fps = 33.3 ms. Total input-to-photon latency under ~100 ms feels
  responsive for most action games; competitive shooters and rhythm games aim lower.
- Respond to input **on the same frame** where possible (start the animation/sound immediately;
  physics can follow). Avoid long anticipation animations on core actions.
- Read input every frame; never miss a press between fixed-update steps (buffer it).

## Forgiveness tricks (invisible, players feel "tight controls")

| Trick | Typical value | Purpose |
|---|---|---|
| **Coyote time** | 80–150 ms after leaving a ledge | Jump still works just after walking off |
| **Input buffering** | 100–200 ms | A press slightly before landing/attack end still fires |
| **Corner correction** | a few pixels/cm | Nudge player around ledge corners instead of bonking |
| **Variable jump height** | cut upward velocity on release | Control without extra buttons |
| **Aim assist / magnetism** | small cone, stronger on gamepad | Intent over precision |
| **Generous hitboxes for the player, strict for enemies' hits** | — | Feels fair |
Celeste (Maddy Thorson) popularised several of these and published them as accessibility and feel notes.

## Juice (feedback layering)

For each important event, layer: **animation** (squash/stretch, anticipation, follow-through) ·
**particles** · **sound** (pitch-varied, ±5–10%) · **camera** (shake, FOV kick, zoom) · **time**
(hit-stop) · **UI** (number pop, flash) · **haptics**.
- **Hit-stop / hit-pause**: freeze attacker and target 2–6 frames (≈30–100 ms) on a meaningful
  hit; scale with damage.
- **Screen shake**: short (100–300 ms), decaying, mostly translational/rotational noise (Perlin)
  rather than random jitter; scale by event importance; always offer an option to reduce it.
- **Easing**: nothing important moves linearly. Ease-out for arrivals, ease-in for departures.
- Talk: "Juice it or lose it" (Martin Jonasson & Petri Purho, 2012) shows how much feel comes
  from feedback alone — and the risk of overdoing it (clarity first).

## Camera

- The camera is half the feel. Follow with damping (frame-rate-independent:
  `lerp(a, b, 1 - exp(-k * dt))`), look-ahead in the direction of motion, and dead zones.
- Increase FOV slightly with speed (e.g. +5–15°) to sell velocity; add subtle motion blur/speed
  lines; lower the camera near the ground for speed sensation.
- Avoid camera collisions that snap; use spring arms with smooth probe and lag.

## Traversal and swinging (Spider-Man-style)

Lessons from Insomniac's *Marvel's Spider-Man* (2018) traversal talks and the many indie analyses:
- Web lines attach to **real geometry** (buildings), chosen by an attach-point search ahead and
  above the player — the player aims roughly, the system picks a good point (assist).
- The swing is a **pendulum with designer control**: physics for the arc, but tune gravity,
  rope length, release boost and air control to feel heroic, not realistic. Releasing near the
  bottom/forward part of the arc gives the most speed; reward good timing with a boost.
- **Momentum preservation** is the core joy: transitions (swing → wall-run → point-launch →
  dive → swing) should keep or add speed; collisions should glance, not stop dead.
- Separate **cruise** (easy, auto-assisted) from **expressive** inputs (tricks, precision
  launches) so beginners flow and experts show off.
- Speed sensation: camera FOV, wind audio rising with speed, cloth/particle trails, near-misses
  with geometry. Cap or soft-cap speed only for readability/streaming, and tell the player when
  they hit it.
- Tricks: grant style/score, small boosts or meter — never break physics (no hovering from
  chained tricks; apply gravity throughout).
- Falling: a long fall should be fun (dive pose, wind roar, quick recovery), not a punishment.

## Driving

- **Arcade vs sim**: arcade (Need for Speed, Burnout) exaggerates grip, drift and speed;
  sim-cade (Forza Horizon, Gran Turismo) models tyres and weight but adds assists (ABS, traction
  control, stability, braking line). Choose by audience; offer assists as options.
- Key feel parameters: steering response curve vs speed (less steering at high speed), tyre grip
  curve and slip angle, weight transfer (braking dives nose, accelerating squats), drift
  initiation and recovery, downforce at speed, engine torque curve and gear shift timing.
- Sense of speed: camera low and close, FOV increase, camera shake from road texture, motion
  blur, roadside objects passing close (lamps, barriers), engine and wind audio layering,
  exaggerated tyre squeal.
- Real car stats (0–100 km/h, top speed, power, weight) are a **starting point**; tune for feel
  and parity, and keep the numbers on the UI honest or label them "in-game".
- AI opponents: rubber-banding is effective but players notice and resent heavy-handed versions;
  keep it subtle and disabled in time trials.
- Police/traffic: readable telegraphs, fair spawns (not inside the player's path at speed).

## Tuning workflow

Expose every feel parameter in a data asset/config and live-tune while playing. Record a short
video of each iteration; compare side by side. Get someone else to play — the developer is the
worst judge of feel because they've adapted.

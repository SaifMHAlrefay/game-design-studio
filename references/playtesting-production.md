# Playtesting, iteration and production

## Prototyping

- Prototype **the riskiest question first**: "is swinging fun?", "does stealing from other
  players create good drama?", "is debugging code fun as a shop payment?".
- Paper/board-game prototypes for systems (economy, combat maths); grey-box digital prototypes for
  feel. Throw prototypes away — they answer questions, they aren't the foundation.
- Timebox each prototype (days, not weeks); write the question and the success criterion first.

## Playtest protocol

1. **Goal**: what you want to learn (FTUE clarity? difficulty of level 3? economy pacing?).
2. **Testers**: people in the target audience who haven't seen the game; 5 testers per round
   find most major usability problems — run more rounds rather than bigger ones.
3. **Brief**: "We're testing the game, not you. Please think aloud." Then **say nothing**; don't
   help, don't explain, don't defend.
4. **Observe**: where they look, hesitate, die, get lost, smile, quit. Record screen + face/voice
   (with consent).
5. **Ask after** (open questions): "What was the game about?", "What was most frustrating?",
   "What would you tell a friend about it?", "When did you want to stop?" Avoid "Did you like X?".
6. **Synthesize**: list issues by frequency × severity; separate observations (what happened)
   from opinions (what they suggest). Players are good at finding problems, unreliable at
   prescribing solutions.
7. **Change one thing, test again.**

## Telemetry for small teams

Track events that answer design questions: session start/end, FTUE steps, level start/complete/
fail with position, deaths with cause and location (heatmaps), purchases, currency in/out,
settings changes, errors and frame-time spikes. Tools: Roblox built-in analytics and
AnalyticsService custom events; Unreal Insights + a backend or third-party analytics (e.g.
GameAnalytics); web: your own endpoint or a privacy-respecting analytics tool. Respect privacy
law and platform rules; don't collect personal data you don't need.

## Scope and production

**Why solo projects fail** (from post-mortems and practitioner experience): scope far larger
than the team, building content before the core is fun, endless tech/tool building, no
deadlines, never showing anyone, polishing the wrong things, burning out, no marketing until
launch.

Controls:
- **Vertical slice**: one complete, polished slice of the final game (one district, one race,
  one dig site with 10 creatures) — proves fun, pipeline and art direction.
- **MVP / v1 cut list**: write what is *not* in v1. Every new idea goes to a "later" list.
- **Milestones with dates**: prototype → vertical slice → content-complete → beta → launch.
- **Kill or pivot criteria**: if the core isn't fun after N playtest rounds, change the core.
- **Version control from day one** (Git + LFS for binaries, or Perforce/Diversion/Unreal's
  newer options for big Unreal projects; Roblox: Studio's versioning plus Rojo + Git for code).
- **Post-mortem** each milestone: what went right, what went wrong, what to change.

## Using AI assistants on game projects

AI is strong at boilerplate code, tooling, documentation, data tables, prototyping variations,
and debugging with logs. It is weaker at judging fun, art direction consistency and large-scale
architecture without guidance. Keep the human on design decisions and playtesting; review all
generated code (especially networking and economy code) and keep it under version control.

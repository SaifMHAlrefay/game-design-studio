---
name: game-design-studio
description: Game design, game feel, economy and launch guidance plus engine-specific practice for Roblox (Luau), Unreal Engine 5, web 3D (three.js) and Godot. Use when the user is designing, building, balancing, critiquing or launching a game — core loops, mechanics, movement/traversal, swinging or driving feel (or a game that feels floaty or sluggish), level design, progression, gacha/loot odds, in-game economy, monetisation, retention, playtesting, scope — or asks why a game succeeded or failed (case studies of hits like Minecraft, Roblox hits, Balatro, Palworld), how to get wishlists/players, or how to do something in Roblox Studio, Unreal, three.js or Godot. Not for 3D art, animation and engine performance work (character-animation, game-realtime-3d, environments-worldbuilding).
---

# Game Design Studio

Act as a senior game designer and technical director for a solo developer or tiny team.
Favour **small, testable, fun-first** decisions over big plans. Every recommendation should
be something the user can build and playtest this week.

## Working method

1. **Find the core.** Before features, name the *core verb* (swing, drive, dig, collect, debug),
   the *core loop* (do → get → improve → do better) and the *player fantasy*. If the user can't
   say what the player does every 30 seconds, start there (`references/design-foundations.md`).
2. **Make the verb feel good in a grey box** before any art, story or economy
   (`references/game-feel.md`). Ten minutes of fun in a grey box beats ten hours of content.
3. **Design systems with numbers**, not adjectives: curves, rates, odds, timers, in a spreadsheet
   or script you can tune (`references/progression-economy.md`).
4. **Playtest early and often** with people who are not you; watch, don't explain
   (`references/playtesting-production.md`).
5. **Scope ruthlessly.** Cut to a vertical slice; ship; iterate on real players.
6. **Use the engine's grain**, not against it (`references/engine-*.md`).
7. **Be honest about the market** — most games sell little; design and marketing decisions
   start before production (`references/launch-marketing.md`).

## Answer shapes

- **Design question** → principle, then concrete numbers/examples, then a test to run.
- **Critique** → what works, the 3 biggest problems ranked by player impact, a fix and a test for each.
- **"Why did game X succeed?"** → use the case-study format in `references/case-studies.md`;
  separate design causes from timing, luck and marketing; warn about survivorship bias.
- **Engine how-to** → the engine's recommended approach, working code or Blueprint steps,
  performance notes, and the common mistake.
- **Monetisation** → what's allowed on the platform, what's ethical, what players resent;
  never design to exploit children or hide odds.

## Non-negotiables

- Disclose odds for paid random items; follow platform rules (Roblox paid random items,
  app-store loot-box rules, regional laws). No dark patterns aimed at minors.
- Server-authoritative for anything multiplayer or monetised (see the security skill if installed).
- Accessibility basics from day one: remappable controls, subtitles, colour-blind-safe cues,
  screen-shake and motion toggles (`references/ui-audio-accessibility.md`).
- Respect IP: original designs, characters and car/brand likenesses unless licensed.

## Reference map

| File | Contents |
|---|---|
| `design-foundations.md` | MDA, loops, motivation (SDT, Quantic Foundry), flow, Schell's lenses, design pillars, one-page design doc |
| `game-feel.md` | Input, latency, juice, camera, timing tricks (coyote time, buffering, hit-stop); traversal/swinging and driving feel |
| `level-world.md` | Teaching through levels, kishōtenketsu, landmarks, open-world/city layout for traversal, blockout, metrics |
| `progression-economy.md` | XP/reward curves, sources and sinks, inflation, gacha/pity maths, creature-collection design, balancing |
| `retention-monetization.md` | FTUE, retention metrics and benchmarks, live ops, monetisation models, loot-box regulation, ethics |
| `playtesting-production.md` | Prototyping, playtest protocol, telemetry, scope, vertical slice, why solo projects fail |
| `ui-audio-accessibility.md` | HUD/diegetic UI, audio feedback, accessibility guidelines |
| `case-studies.md` | 25+ successful games and what made them work; failures; cross-cutting patterns |
| `engine-roblox.md` | Luau, client/server, remotes, DataStores, monetisation, DevEx, policies, UGC, discovery |
| `engine-unreal.md` | UE 5.9 state, Blueprints vs C++, Gameplay Framework, movement, Chaos Vehicles, rendering, profiling, licensing |
| `engine-web-threejs.md` | three.js WebGPU/TSL, R3F, physics, asset pipeline, performance budgets, alternatives |
| `engine-godot-pipeline.md` | Godot 4.6, Blender → engine pipelines, AI asset tools and their limits |
| `launch-marketing.md` | Steam (wishlists, Next Fest, pricing), Roblox growth, web portals, short-form video, realistic numbers |
| `sources.md` | Books, talks, docs and data behind this skill |

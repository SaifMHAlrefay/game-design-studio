# Level and world design

## Teach through play

- **Kishōtenketsu (four-act) level structure** as described by Nintendo's Koichi Hayashida
  (Super Mario 3D Land/World): **introduce** a mechanic safely → **develop** it with a harder
  variation → **twist** it (combine with something or invert it) → **conclude** with a final
  test or a celebratory use. Then retire it before it gets stale.
- Teach without text: a safe first encounter, consequences visible before they are dangerous,
  one new idea at a time.
- **Gating**: the player should have to *use* the new ability to progress, proving they learned it.

## Guidance and readability

- **Landmarks** (tall unique structures, lights, colour accents) for orientation — players
  navigate by them in open worlds.
- **Leading lines** (roads, rooftops, light, rivers), **breadcrumbs** (pickups, enemies,
  graffiti), **contrast** to mark paths (lit vs dark, coloured paint on climbable ledges —
  use it consistently or not at all).
- **Weenies** (Disney's term for a visual magnet, e.g. a castle) at the end of sightlines.
- Readable silhouettes for interactive objects; consistent visual language for "climbable",
  "breakable", "dangerous".

## Pacing

Alternate intensity and rest; vary activities (combat → traversal → puzzle → story). Use an
intensity graph over the level/session and look for flat stretches.

## Open-world and city design for traversal

- Design the city as **traversal infrastructure**: varied building heights create swing anchors
  and launch points; avenues as fast lanes; parks/plazas as low-anchor challenge areas; landmarks
  every few blocks.
- Block out at true scale with the actual movement first; measure time-to-cross (e.g. "a block
  should take ~X seconds at cruising speed") and adjust street widths and building heights to
  the movement metrics, not the other way round.
- Districts with distinct palettes, architecture and sound make the city learnable.
- Density of activities: something interesting visible from any point (Ubisoft's "towers"
  became a cliché — prefer organic discovery).
- For driving: wide arterial roads for top speed, technical sections (curves, junctions) for
  skill, shortcuts that reward knowledge, clear racing lines, run-off space.

## Blockout (greybox) process

1. Define **metrics**: player height, jump height/length, run/drive speed, swing radius, camera
   distance, cover height, door width.
2. Build with simple shapes at those metrics; play it; iterate layout before art.
3. Lock layout → art pass → lighting → polish. Late layout changes after art are expensive.
4. Use engine tools: Unreal modelling tools/BSP/Cube Grid, PCG for scatter; Roblox parts and
   terrain; Blender/ProBuilder-style modelling for web.

## References

Totten, *An Architectural Approach to Level Design*; Rogers, *Level Up!*; GDC level-design
workshops; Game Maker's Toolkit (Mark Brown) videos on level design.

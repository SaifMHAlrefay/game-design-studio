# UI, audio and accessibility in games

## UI / HUD

- **Diegetic** UI exists in the world (Dead Space's health spine); **spatial** in the world but
  not seen by characters (waypoints); **meta** (screen effects like blood vignette); **non-diegetic**
  (classic HUD). Mix by need: minimal HUD for immersion, clear HUD for competitive/complex games.
- Show only what the player needs now; context-sensitive prompts; fade non-critical HUD
  during traversal.
- Readability: large enough at TV distance (scale UI with resolution; test on a phone for
  Roblox — most Roblox players are on mobile), contrast against busy backgrounds (backing
  plates, outlines), consistent iconography and colour meaning.
- Every action needs feedback within a frame (hover, press, confirm, error).
- Menus: controller and keyboard navigable; back always works; settings persist.

## Audio

- Audio carries feel and information: footsteps, wind with speed, engine RPM, impact weight,
  UI confirmation. Vary pitch/volume slightly to avoid repetition.
- Mix: dialogue > key gameplay cues > music > ambience; duck music during important cues.
- Adaptive music (layers or stems that rise with intensity) is achievable with Unreal
  MetaSounds, FMOD/Wwise, or simple layered loops in Roblox/web.
- Spatial audio cues for off-screen threats, with a visual equivalent for deaf/HoH players.

## Accessibility (Game Accessibility Guidelines; Xbox Accessibility Guidelines)

Basic (do these in every game):
- Remappable controls; support for both hold and toggle; no essential simultaneous button presses.
- Subtitles on by default or offered at first launch; size and background options; speaker names.
- Don't rely on colour alone (shape/icon/pattern too); colour-blind-safe palettes for teams/rarity.
- Options to reduce or disable screen shake, camera bob, motion blur, flashing; FOV slider.
- Adjustable difficulty or assist options (Celeste's Assist Mode is the reference example).
- Readable text sizes; UI scaling.
- Pause anywhere in single-player; no time limits on reading.

Intermediate: aim assist options, audio cue visualisation, high-contrast mode, screen-reader
support for menus, one-handed control schemes.

Platforms: Xbox's guidelines (XAGs) are detailed and free; Apple/Google store pages surface
accessibility features; Roblox experiences should check text scaling and mobile controls.

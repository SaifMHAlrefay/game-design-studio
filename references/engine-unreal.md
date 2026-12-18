# Unreal Engine 5 (state as of December 2026: 5.9 current)

## Version notes

- **5.7 (Nov 2025)**: PCG framework production-ready (plus PCG Editor Mode and the Procedural
  Vegetation Editor), **Substrate** materials production-ready and on by default, refactored
  Animation Mode, MetaHuman Creator plugin on Linux/macOS, an in-editor AI assistant.
- **5.9 (late 2026)**: much more of the editor exposed to **Python APIs**; **Unreal Assistant**
  and **Unreal MCP** so external AI agents (Claude Code, Codex, Cursor and others) can drive
  the editor; **experimental web platform** (WebAssembly + WebGPU; initially needs a source
  build, Blueprint-only projects supported from Preview 2); faster Nanite culling; Nanite ray
  tracing across multiple views; dynamic wind; Gaussian-splat support; experimental **Lore**
  version-control plugin; updated EULA allowing redistribution of engine source with projects.
  Press coverage expects Unreal Engine 6 early access around 2027 — treat claims about what UE6
  removes as rumour until Epic documents it.
- Always read the release notes' "known issues" and upgrade on a copy/branch.

## Blueprints vs C++

- **Blueprints**: fast iteration, designers can tune, great for gameplay glue, UI, prototypes.
  Slower for heavy loops; large Blueprint graphs become hard to diff/merge.
- **C++**: performance-critical systems (movement, AI maths, custom components), reusable
  systems, anything needing engine hooks. Expose tunables with `UPROPERTY(EditAnywhere)` and
  functions with `UFUNCTION(BlueprintCallable)`.
- Common pattern: C++ base classes + Blueprint subclasses for data and tuning. Data in
  **Data Assets / Data Tables** (e.g. car stats, creature stats) rather than hard-coded.

## Gameplay Framework

`GameMode` (rules, server only) · `GameState` (replicated match state) · `PlayerController`
(input owner, per player) · `Pawn`/`Character` (body) · `PlayerState` (replicated per-player
data) · `HUD`/UMG widgets · `GameInstance` (persists across levels) · Subsystems (clean
singletons). **Enhanced Input**: Input Actions + Mapping Contexts (supports remapping,
modifiers, triggers like Hold/Tap — e.g. "hold F + WASD for tricks").

## Movement and traversal

- **Character Movement Component (CMC)**: walking/falling/swimming/flying + `MOVE_Custom`
  custom modes. For swinging: a custom movement mode or apply forces in `PhysCustom`; keep it
  in the CMC so networking prediction (saved moves) works if multiplayer is ever added.
- **Mover** plugin (newer, more modular movement framework; check its maturity status in the
  current version before committing).
- **Cable Component** for visual rope/web lines; rope physics with constraints if needed.
- **Motion Matching** (Pose Search) + **Chooser** tables for natural locomotion; the free
  Game Animation Sample project demonstrates it.
- **Control Rig** / IK Rig / retargeting for procedural adjustments (hand reaching anchor, foot IK).

## Vehicles

- **Chaos Vehicles** (`WheeledVehiclePawn` + `ChaosWheeledVehicleMovementComponent`): engine
  torque curve, gear ratios, differential, wheel setups (friction, suspension, steer angle vs
  speed). Start from the Vehicle template; tune with data assets.
- For arcade feel, many developers add custom forces (extra downforce, drift assist, steering
  curves) on top of Chaos rather than fighting raw physics.
- Traffic/AI: splines for lanes, ZoneGraph/MassAI for crowds and traffic at scale (City Sample
  shows Mass traffic), simple Behaviour Trees/StateTree for police logic.

## Worlds and rendering

- **World Partition** (automatic streaming grid; One File Per Actor for collaboration), **Data
  Layers**, **HLODs** for distant geometry. **Level Instances/Packed Level Actors** for reusable
  building chunks.
- **PCG** for scattering buildings props, vegetation, street furniture by rules.
- **Nanite** (virtualised geometry for high-poly static meshes; now foliage via Nanite
  assemblies), **Lumen** (dynamic GI/reflections — tune for performance; hardware ray tracing on
  RTX cards), **Virtual Shadow Maps**, **MegaLights** (many dynamic shadowed lights — check status).
- **Substrate** materials: layered materials (wet surfaces, clear coat on car paint) — rain
  wetness via material parameters driven by a weather system.
- **Niagara** for particles (rain falling *with gravity*, sparks, wind debris), **Volumetric
  clouds/fog**, **Heterogeneous Volumes** for smoke.
- **MetaSounds** for procedural audio (engine RPM, wind by speed, rain intensity).

## Performance

- Targets: 60 fps = 16.6 ms frame budget; check CPU game thread, render thread and GPU separately.
- Tools: `stat unit`, `stat gpu`, `ProfileGPU`, **Unreal Insights**, `stat scenerendering`
  (draw calls), Lumen/Nanite visualisation modes, Shader Complexity view.
- Common wins: scalability settings with real low/medium presets, Lumen software vs hardware
  choice, shadow distances, fewer dynamic lights, texture streaming pool sizing, Nanite for heavy
  static meshes, actor tick reduction (disable Tick where unused, timers instead), object pooling
  for projectiles/particles, HLODs.
- Package a **Shipping/Development build** and test outside the editor regularly; editor
  performance is not game performance.

## Project hygiene for a solo developer

- Source control: Git + Git LFS (lock binary `.uasset`s) or Perforce/Diversion; the new Lore
  plugin is experimental. Ignore `Binaries/`, `Intermediate/`, `Saved/`, `DerivedDataCache/`.
- Keep the content browser organised by feature; naming conventions (`BP_`, `M_`, `MI_`, `T_`,
  `SM_`, `SK_`, `ABP_`, `WBP_`, `DA_`).
- Build with Visual Studio 2022 (or the version the release notes require) + the right Windows
  SDK; Live Coding for C++ iteration; close the editor before full rebuilds when headers change.
- Fab marketplace for assets — check each licence (Standard vs Personal; AI-generated flags);
  Quixel Megascans are now on Fab.

## Licensing (check current Epic EULA)

Free to use; **5% royalty on gross revenue above US$1 million lifetime per product**; Epic's
"Launch Everywhere with Epic" programme (2025) reduces the royalty to 3.5% for games that
launch on the Epic Games Store at the same time as other stores. Revenue from the Epic Games
Store itself is royalty-free.

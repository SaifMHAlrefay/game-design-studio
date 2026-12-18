# Godot, Blender pipelines and AI asset tools

## Godot 4 (4.6 stable since Jan 2026; 4.7 in beta late 2026)

- Open source (MIT), small download, fast iteration, excellent 2D, capable 3D for stylised games.
- 4.6 highlights: **Jolt physics default** for new 3D projects, overhauled screen-space
  reflections, **Direct3D 12 default on Windows**, **LibGodot** (embed the engine in other apps),
  inverse kinematics returned, new "Modern" editor theme, OpenXR 1.1.
- Languages: **GDScript** (Python-like, best integrated, use static typing for speed and
  safety), C# (.NET; web export support has historically lagged — check), GDExtension for C++/Rust.
- Scene-and-node composition; signals for decoupling; autoloads for global services; Resources
  for data (stats tables).
- **When Godot fits better than Unreal for a solo dev**: 2D games, stylised 3D, small downloads,
  web/mobile targets, low-spec hardware, wanting full source control without royalties. When
  Unreal fits better: high-fidelity 3D, large open worlds, photoreal lighting, vehicles and
  animation tech, marketplace assets.

## Blender → engine pipelines

General: real-world scale (1 unit = 1 m; Unreal uses cm internally — export at scale 1.0 with
correct unit settings), apply transforms (Ctrl+A) before export, clean topology, consistent
naming, UVs unwrapped without overlaps (except intentional mirrored ones), a second UV channel
for lightmaps where needed.

| Target | Format & notes |
|---|---|
| **Unreal** | FBX (or USD/glTF via Interchange). Forward axis -Y/+X as per Epic docs; collision meshes named `UCX_<mesh>`; LODs or Nanite for statics; skeletal meshes on an Unreal-compatible skeleton (retarget with IK Rig) |
| **Roblox** | FBX or glTF via the 3D Importer. Respect triangle limits per mesh; **avatar items** use Roblox's Blender add-ons and templates (cages for layered clothing, R15 rig for bodies, FACS poses for animatable heads); validate in Studio; textures ≤1024 typically |
| **Web (three.js)** | glTF/GLB with Blender's exporter; bake textures/lighting; compress with gltf-transform (Meshopt/Draco + KTX2) |
| **Godot** | glTF/GLB (preferred) or `.blend` direct import (needs Blender installed); import presets per asset |

Hard-surface vehicles: separate wheels (pivot at centre), body, doors; naming wheels
consistently for vehicle setup; collision simplified (boxes/convex hulls).

## AI 3D and art tools — what they are good for (2026)

- **Image-to-3D / text-to-3D** (Meshy, Tripo, Rodin, Roblox Cube, Hunyuan3D and others): fast
  blockouts, props, concept sculpts, background assets. Typical issues: messy topology, baked-in
  lighting, poor UVs, no proper rig, symmetry and detail artefacts, inconsistent style across a
  set. Plan a clean-up pass (retopology/decimation, UVs, texture re-bake, rigging) for hero
  assets; check licence terms for commercial use and platform moderation.
- **AI textures/materials**: good for variations; keep a consistent palette and roughness range.
- **AI code assistants and engine MCP integrations** (Unreal MCP/Assistant, Roblox Studio MCP,
  Blender MCP): very effective for repetitive editor tasks, scaffolding systems and debugging —
  keep version control and review changes, especially networking, saves and purchases.
- **Disclosure**: Steam requires developers to disclose AI-generated content in games (content
  survey); Roblox has its own AI policies. Record which assets were AI-assisted.
- Copyright: purely AI-generated material may not be copyrightable in some jurisdictions (US
  Copyright Office reports, 2025) — significant human authorship and modification strengthen
  ownership.

# Web 3D games with three.js (state as of December 2026)

## Renderer choice

- **WebGPURenderer** (`import * as THREE from 'three/webgpu'`) is the forward path: node-based
  materials, **TSL** (three.js Shading Language — write shaders in JS that compile to WGSL or
  GLSL), compute shaders, and **automatic fallback to WebGL 2** when WebGPU isn't available.
  WebGPU now ships in Chrome/Edge, Safari 26+ and Firefox (Windows first), so greenfield
  projects can start on WebGPURenderer.
- Initialisation is async (`await renderer.init()`, or let `setAnimationLoop` handle it).
- APIs around TSL and post-processing are still moving release to release (e.g. the
  post-processing class was renamed around r183) — **pin the three.js version** and read the
  migration guide when upgrading.
- **WebGLRenderer** remains fine for existing projects and for using older GLSL shader code
  and libraries that haven't moved to TSL.

## Ecosystem

- **React Three Fiber (R3F)** + **drei** helpers for React apps (R3F v9 targets React 19);
  `@react-three/rapier` physics; `@react-three/postprocessing`. Great for UI-heavy 3D apps;
  plain three.js gives more control for game loops.
- **Physics**: Rapier (Rust → Wasm; fast, deterministic options, character controller),
  cannon-es (simple, older), Jolt via Wasm builds (heavier, very capable).
- **Tools**: three.js editor, `gltf-transform` CLI, Blender glTF exporter, Spector.js / browser
  WebGPU inspectors, `stats.js`, `renderer.info` for draw calls and memory.

## Asset pipeline

- **glTF 2.0 / GLB** as the format. Compress geometry with **Meshopt** (fast decode) or **Draco**;
  textures as **KTX2 (Basis Universal)** so they stay compressed on the GPU.
- `gltf-transform optimize in.glb out.glb --texture-compress ktx2` (check current CLI flags):
  dedupe, prune, weld, simplify, instance, compress in one step.
- Texture sizes: 1K–2K for heroes, 512 or less for props on mobile; power-of-two; atlases.
- Bake lighting/AO in Blender for static scenes; it's the biggest quality-per-cost win on the web.

## Performance budgets (practitioner guidance, verify on target devices)

- **Draw calls**: aim under ~100–200 per frame on mobile; use `InstancedMesh` and `BatchedMesh`
  for repeated objects; merge static geometry; share materials.
- **Triangles**: a few hundred thousand visible on mobile, low millions on desktop GPUs.
- **Pixel ratio**: cap `renderer.setPixelRatio(Math.min(devicePixelRatio, 2))`; lower on
  mobile under load (dynamic resolution).
- Avoid real-time shadows from many lights; one shadowed directional light with tight frustum;
  bake the rest.
- Dispose of geometries/materials/textures when unloading levels (memory leaks are common).
- Pause the loop when the tab is hidden; stop rendering when nothing changes for non-game pages.
- Load progressively: small first scene, stream the rest; show a real progress bar.

## Game architecture

- Fixed-timestep simulation (e.g. 60 Hz physics) with interpolated rendering:
  accumulate `dt`, step physics in fixed increments, render with interpolation.
- Entity-component patterns (e.g. a small ECS like bitecs or Koota) help for many objects.
- Input: Pointer Lock API for mouse-look; Gamepad API; touch controls with virtual joysticks;
  handle focus loss (pause).
- Audio: Web Audio API (three.js `PositionalAudio`/Howler); browsers require a user gesture to
  start audio.
- Saves: `localStorage`/IndexedDB with try/catch; server saves for anything competitive.

## Running player code safely (coding games)

If players write code that runs in the game (e.g. debugging puzzles): run it in a **Web Worker**
or a **sandboxed iframe** (`sandbox="allow-scripts"`, no same-origin), with a timeout to kill
infinite loops, no network or DOM access, and message-passing for inputs/outputs. For languages
other than JS, use Wasm interpreters (Pyodide for Python, etc.) inside the worker.

## Deployment

Static hosting with a CDN (Cloudflare Pages, Netlify, Vercel, GitHub Pages, itch.io for game
builds); correct MIME types for `.wasm` and `.ktx2`; long cache headers for hashed assets;
compress with Brotli. Web portals (CrazyGames, Poki) have their own SDKs for ads and requirements
(size limits, mobile support, no external links).

## Alternatives

| Engine | Choose when |
|---|---|
| Babylon.js | Full-featured engine in JS with editor tooling, physics (Havok) and WebGPU — more "batteries included" than three.js |
| PlayCanvas | Collaborative cloud editor, strong mobile web performance, now open-source editor |
| Godot (web export) | 2D or small 3D games; WebGL 2 export (no multithreading needed in recent versions); larger download |
| Unreal 5.9 web (experimental) | Already an Unreal project; expect large downloads and source-build requirement for now |
| Unity WebGL/WebGPU | Existing Unity skills; larger builds |

# Blood Bay

A native, GPU-accelerated **3D Model, Animation & Simulation Review Bay** written in [Blood](https://github.com/anomalyco/blood) (`v0.0.24+`) for AI-agent 3D workflows.

Drop a folder of `.glb` / `.obj` assets or inspect live `bbox3d` physics simulations at 60 FPS — orbit, pan, zoom, switch between **PBR / Wireframe / Normals / Bounds**, compare against a live **Reference PiP** overlay, pin an exact 3D surface defect, and click **Send to Agent** to emit `.blood-bay/feedback.json` + a lossless PNG snapshot + a clipboard-ready agent prompt. When your coding agent overwrites the asset, Blood Bay hot-reloads instantaneously.

<p align="center">
  <img src="media/hero_alabaster.png" alt="Blood Bay — Alabaster Studio light theme with CNC synth deck, Studio Lighting drawer, and floating controls" width="100%">
</p>

<p align="center">
  <img src="media/hero_pbr.png" alt="Blood Bay — Obsidian Metal dark theme with PBR synth deck, Reference PiP, and Agent Feedback rail" width="100%">
</p>

## Highlights

- **Reproducible View Replay + Pure-Blood Visual Diff (`v0.3`):** Every defect pin and MCP `capture_snap` persists exact replay metadata (`yaw`, `pitch`, `dist`, `target`, `part_id`, `frame`, `theme`, `lighting`, `sim_seed`) in `.blood-bay/feedback.json`. On hot-reload (or via MCP `verify_diff` / CLI `--verify-replay`), Blood Bay replays the exact pinned view, computes `{ changed_pct, max_delta, changed_bbox_px, target_moved, background_quiet }` in pure Blood, and emits a Blood Red (`#dc1f3a`) contour + bounding-box diff overlay PNG confirming only the defect moved while the background stayed quiet.
- **Embedded MCP Physics & Part-Assembly Server (`blood-bay --mcp`, v0.2–v0.3):** Built-in JSON-RPC 2.0 / MCP (`2024-11-05`) stdio server so Claude Code, Cursor, Codex, and Antigravity can build scenes part-by-part (`world_reset`, `spawn_part`, `spawn_glb`, `update_part`, `remove_part`), run deterministic 180-frame `bbox3d` physics checks mid-turn in **< 4 ms** (`step_physics`), capture 1280×720 4× MSAA Vulkan verification PNGs in **~3 ms** (`capture_snap`), run pure-Blood visual diffs (`verify_diff`), and export clean binary `.glb` assets (`export_glb`).
- **Interactive Part Picking & Highlight (`part_id`):** Click any named submesh or physics body directly in the 3D viewport to highlight its Blood Red (`#dc1f3a`) selection AABB, display its `part_id` in the inspector rail, and pre-fill the defect target into `.blood-bay/feedback.json`.
- **Authentic Blood-Style UI (`Alabaster Studio` & `Obsidian Metal`):** Signature Blood Red (`#dc1f3a`) accents, razor-sharp `1px` architectural hairlines, floating capsule controls, and one-click Light / Dark theme switching (`D` or `--theme alabaster|obsidian`) that synchronizes both the native UI shell and the 3D GPU cyclorama stage.
- **Hardware GPU 3D Viewport (`bgpu`):** Direct3D 12, Vulkan, and Metal via 4× MSAA offscreen rendering, 2048×2048 3×3 PCF soft shadows, Cook-Torrance GGX PBR + RGB emissive glow, anti-aliased `fwidth()` metric ground grid, barycentric **Wireframe**, **World Normals**, and **Bounds** modes.
- **Studio Lighting Library & Floating Look-Dev Bar:** Collapsible left HDRI lighting drawer with 5 real-time studio rigs (`Soft Octabox Studio`, `Photography Studio`, `Contrasting Studio Lights`, `Broad Studio Fill`, `Noir Rim`), live **Studio bg / HDRI bg** dome switcher, **Rotate** & **Exposure** sliders, and toggleable **Reference PiP**.
- **Native `.glb` & `.obj` Loaders + Keyframe Animations:** Parses binary glTF 2.0 (`.glb`) PBR materials, node TRS transforms, and keyframe animation channels (with quaternion slerp), plus Wavefront `.obj` meshes with automatic smooth normal synthesis and SHA-256 content digests.
- **Live `bbox3d` 60 Hz Physics & Timeline Scrub:** Built-in 40-body architectural monolith demolition simulation running on `bbox3d` (`v0.2.2`) with deterministic frame caching for instant bidirectional scrubbing (`0..300` at 60 FPS), step-by-step inspection, and awake/contact telemetry.
- **Auto-Watch & Instant Hot-Reload:** Watches your working asset directory (`--dir`) via stat + SHA-256 verification and reloads assets immediately when an AI agent writes a new revision.
- **One-Click Agent Feedback Loop:** Right-click (or toggle **Pin**) to ray-pick an exact 3D world point and surface normal, choose a defect category (`Silhouette`, `Normals`, `Material`, `Physics`, `Scale`), enter a note, and click **Send to Agent**:
  - Saves a crisp viewport capture to `.blood-bay/snapshots/review-NNN.png`
  - Writes a structured [`blood-bay/feedback/v1`](docs/AGENT_PROTOCOL.md) packet to `.blood-bay/feedback.json`
  - Copies a paste-ready prompt straight to your OS clipboard for Claude Code, Cursor, Codex, or Antigravity

<p align="center">
  <img src="media/hero_feedback.png" alt="Noir Rim lighting with 3D Defect Pin and Agent Feedback packet receipt" width="49%">
  <img src="media/hero_modes.png" alt="Technical-art barycentric Wireframe mode with live PBR Reference PiP" width="49%">
</p>

<p align="center">
  <img src="media/hero_sim.png" alt="Live 40-body bbox3d kinetic monolith demolition in Blood Bay" width="100%">
</p>

## Live MCP Physics-Verification & Part Assembly (`v0.2`)

Run `blood-bay --mcp` to expose a live native `bbox3d` + `bgpu` verification server over JSON-RPC 2.0 stdio (supports both NDJSON and `Content-Length` framing). An AI agent can assemble multi-part structures mid-turn, catch real rigid-body collapses in milliseconds, repair supports, visually inspect 1280×720 4× MSAA Vulkan renders, and export the verified scene straight to binary `.glb`:

<p align="center">
  <img src="media/mcp_bridge_collapse.png" alt="MCP mid-turn physics check catching unsupported bridge collapse (max displacement 2.21 m)" width="49%">
  <img src="media/mcp_bridge_repaired.png" alt="MCP mid-turn repair with central Blood Red cylinder pier settled to 0.0005 m" width="49%">
</p>

| MCP Verification Stage (`180` frames @ `60 Hz`) | `bbox3d` Step Time | `max_displacement` | `all_settled` | `overlapping_pairs` | Vulkan 4× MSAA Snap |
| --- | ---: | ---: | :---: | :---: | ---: |
| **Before (missing right & center piers)** | `3.55 ms` | `2.2053 m` (collapse) | `true` (rubble) | `[]` | `3.00 ms` |
| **After (repaired piers + `update_part`)** | `0.78 ms` | `0.0005 m` (`< 0.01 m`) | `true` | `[]` | `2.62 ms` |

```json
{
  "mcpServers": {
    "blood-bay": {
      "command": "blood-bay",
      "args": ["--mcp"]
    }
  }
}
```

<p align="center">
  <img src="media/hero_part_pick.png" alt="Interactive viewport named part picking with Blood Red selection AABB and part_id feedback packet" width="100%">
</p>

## Reproducible View Replay & Pure-Blood Visual Diff (`v0.3`)

Every defect pin or MCP `capture_snap` persists exact camera & stage replay fields (`yaw`, `pitch`, `dist`, `target`, `part_id`, `frame`, `theme`, `lighting`, `sim_seed`) in `.blood-bay/feedback.json`. After an agent edits an asset or repairs a part, Blood Bay replays the exact view (automatically on hot-reload, via `verify_diff`, or via `--verify-replay`) and computes a pure-Blood pixel/contour diff overlay confirming that only the targeted defect changed while the surrounding frame stayed quiet:

<p align="center">
  <img src="media/mcp_visual_diff.png" alt="Pure-Blood visual diff highlighting only the added central Blood Red pier while surrounding bridge and studio stay quiet" width="49%">
  <img src="media/mcp_collapse_diff.png" alt="Pure-Blood visual diff comparing collapsed vs repaired bridge poses" width="49%">
</p>

## Verified Stack (`Blood v0.0.24`, MIT / Apache-2.0)

| Component | Source | Version / Pin | License | Role |
| --- | --- | --- | --- | --- |
| **Language & Native UI** | [`anomalyco/blood`](https://github.com/anomalyco/blood) | `v0.0.24` | MIT / Apache-2.0 | Compiler, `pkg/ui`, `pkg/motion`, `pkg/image` |
| **GPU Graphics** | [`Joseluk/bgpu`](https://github.com/Joseluk/bgpu) | `v0.1.3` (`16028550`) | MIT | 4× MSAA D3D12 / Vulkan / Metal renderer & `bnaga` WGSL compiler (workspace submodule at `vendor/bgpu`) |
| **3D Physics** | [`Joseluk/bbox3d`](https://github.com/Joseluk/bbox3d) | `v0.2.2` (`768bfeed`) | MIT | Pure-Blood 60 Hz rigid-body physics & collision simulation |
| **Theme & Icons** | [`Porabuild/BloodHeroUI`](https://github.com/Porabuild/BloodHeroUI) | `v0.1.2` (`0dd182e5`) | Apache-2.0 | `hero.core` + `hero.theme` (BloodRed dark skin, OKLab tokens, 245 vector Lucide icons) composed over Blood `v0.0.24` native `pkg/ui` |

> **Blood `v0.0.24` note:** `Porabuild/BloodHeroUI@v0.1.2` `hero.core` and `hero.theme` compile cleanly on Blood `v0.0.24`; its `packages/components` still references Blood `v0.0.23` (`ui.motion.*`). Blood Bay uses `hero.core` + `hero.theme` directly with a dedicated dark-studio component kit (`app/ui_kit.blood`) over Blood `v0.0.24`'s native `pkg/ui` and `pkg/motion`.

## Build & Run

### Prerequisites
- **Blood `v0.0.24+`** (`blood --version`)
- **Clang 16+** and **`lld-link`** (on Windows: LLVM + MSVC C++ Build Tools + Windows SDK)
- **Git** (with submodules)

### Clone & Build

Keep `BLOOD_DB` and `BLOOD_PKG_CACHE` in a directory outside the git checkout:

```sh
git clone --recursive https://github.com/rustybladerunner/blood-bay.git
cd blood-bay

# Configure compiler store and package cache outside the checkout
export BLOOD_DB="$HOME/.cache/blood-bay/store"
export BLOOD_PKG_CACHE="$HOME/.cache/blood-bay/pkgs"

blood pkg fetch
blood check app
blood test app
blood lint app
blood build blood_bay.main -o out/blood-bay
```

On Windows PowerShell:

```powershell
git clone --recursive https://github.com/rustybladerunner/blood-bay.git
cd blood-bay

$env:BLOOD_DB = Join-Path $env:TEMP "blood-bay-store"
$env:BLOOD_PKG_CACHE = Join-Path $env:TEMP "blood-bay-pkgs"

blood pkg fetch
blood check app
blood test app
blood lint app
blood build blood_bay.main -o out\blood-bay.exe
.\out\blood-bay.exe --dir examples/studio_assets
```

## CLI & Controls

```sh
# Run embedded MCP JSON-RPC 2.0 stdio server for Claude Code / Cursor / Codex / Antigravity
./out/blood-bay --mcp

# Headlessly replay exact camera/stage from a saved feedback packet and emit a pure-Blood visual diff
./out/blood-bay --verify-replay .blood-bay/feedback.json --out-diff out/replay-diff.png

# Launch interactive review bay watching the bundled CC0 studio demo assets
./out/blood-bay --dir examples/studio_assets

# Launch in Alabaster Studio light mode or Obsidian Metal dark mode
./out/blood-bay --dir examples/studio_assets --theme alabaster
./out/blood-bay --dir examples/studio_assets --theme obsidian

# Launch directly into the live 60 FPS bbox3d monolith demolition simulation
./out/blood-bay --scene sim --mode pbr

# Capture a headless 1280x720 window-only PNG screenshot (zero OS chrome)
./out/blood-bay --scene synth --theme alabaster --mode pbr --pin --send-feedback --snap out/review.png

# Capture a 15-second 60 FPS PNG frame sequence (900 frames) for video encoding
./out/blood-bay --video-dir out/frames --frames 900
```

| Input / Key | Action |
| --- | --- |
| **Left-Drag** | Orbit studio camera |
| **Scroll Wheel** | Smooth camera zoom |
| **Right-Click** (or **Pin** toggle + click) | Raycast and anchor 3D defect pin + surface normal |
| **`1` / `2` / `3` / `4`** | Switch **PBR** / **Wireframe** / **Normals** / **Bounds** |
| **`D`** | Toggle **Alabaster Studio** (light) / **Obsidian Metal** (dark) theme |
| **`L`** | Toggle Left **Studio Lighting Library** drawer |
| **`H`** | Toggle **Studio bg** vs **HDRI bg** 360° dome |
| **`Space`** | Play / Pause animation or `bbox3d` simulation |
| **`T`** | Toggle studio turntable rotation |
| **`P`** | Toggle **Reference PiP** overlay |
| **`R`** | Reframe camera & reset exposure |

## Demo Assets (CC0 / Procedural)

Included under [`examples/studio_assets/`](examples/studio_assets/) so cloning gives an immediate studio look-dev experience:

- `synth_deck.glb` — 21,936-triangle binary glTF 2.0 CNC hard-surface industrial field audio synth with chamfered anodized aluminum chassis, perforated acoustic speaker grille, smoked-glass emissive LED EQ spectrum display, 4 animated knurled rotary encoders, animated motorized fader, 20 chamfered mechanical keycaps, and rear 3.5mm TRS / USB-C I/O bay.
- `studio_gyro.glb` — 8,576-triangle binary glTF 2.0 precision gimbal & sculpted `(3, 5)` torus-knot core with 3 PBR metallic materials and a smooth 5-second keyframe precession animation.
- `turbine_rotor.obj` — 8,448-triangle Wavefront OBJ 12-blade machined axial turbine rotor with cambered airfoil blades, nosecone hub, and chamfered outer shroud.
- `Monolith Sim` (`bbox3d`) — Live 40-body chamfered basalt, brushed titanium, and anodized crimson architectural vault struck by a high-momentum kinetic sphere at 60 Hz.

## Origin

Blood Bay wasn't conjured from scratch in a single prompt — it is the **Blood port ("hematopoiesis")** of a 3D agent-review bay we have been building and dogfooding daily for months.
It started as a live web Three.js review bay, evolved into a native Rust desktop viewer for high-throughput asset inspection, and is now rewritten into native Blood on `bgpu`, `bbox3d`, and `BloodHeroUI`.
Every workflow primitive here — directory hot-reload, side-by-side Reference PiP, 3D surface defect pinning, and the `.blood-bay/feedback.json` agent loop — comes directly from daily AI-assisted 3D production use.

## Documentation

- [Architecture & Rendering Pipeline](docs/ARCHITECTURE.md)
- [AI-Agent Feedback Protocol (`blood-bay/feedback/v1`)](docs/AGENT_PROTOCOL.md)

## License

MIT — see [LICENSE](LICENSE). Third-party dependencies retain their respective MIT / Apache-2.0 licenses.

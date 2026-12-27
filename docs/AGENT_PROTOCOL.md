# Blood Bay Agent Feedback, Visual Diff & MCP Protocol (`v0.3`)

Blood Bay closes both the **visual human-in-the-loop review cycle** (`blood-bay/feedback/v1`) and the **mid-turn autonomous physics-verification loop** (`blood-bay --mcp`, MCP `2024-11-05` JSON-RPC 2.0 stdio) for **Claude Code**, **Cursor**, **Codex**, **Antigravity**, and custom scripts.

## How the Loop Works

1. Point Blood Bay at your working 3D asset folder:
   ```sh
   blood-bay --dir path/to/assets
   ```
2. Inspect the model, animation, or `bbox3d` simulation in **PBR / Wireframe / Normals / Bounds** mode with live **Reference PiP**.
3. Right-click (or toggle **Pin** and click) directly on a surface defect to anchor an exact 3D world coordinate and surface normal.
4. Choose a defect category (`Silhouette`, `Normals`, `Material`, `Physics`, `Scale`), enter a concise note, and click **Send to Agent**.
5. Blood Bay atomically:
   - Saves a lossless PNG viewport capture to `.blood-bay/snapshots/review-NNN.png`
   - Writes `.blood-bay/feedback.json`
   - Copies a ready-to-paste Markdown prompt directly to your OS clipboard
6. Your agent reads `.blood-bay/feedback.json` + the PNG snapshot, updates the `.glb` / `.obj` asset in place, and **Blood Bay hot-reloads instantaneously** upon SHA-256 content change.

## `.blood-bay/feedback.json` Schema

```json
{
  "schema_version": "blood-bay/feedback/v1",
  "review_id": 1,
  "asset": "examples/studio_assets/studio_gyro.glb",
  "format": "glb",
  "sha256": "a1b2c3d4...",
  "reload_rev": 1,
  "frame": 48,
  "time_s": 0.8,
  "sim_active": false,
  "sim_seed": 1,
  "mode": "pbr",
  "theme": "alabaster",
  "lighting": "octabox",
  "exposure": 1.15,
  "hdri_bg": false,
  "category": "Normals",
  "part_id": "SynthChassis",
  "note": "[SynthChassis] Refine bevel and shading",
  "camera_pose": {
    "eye": { "x": 1.143, "y": 2.328, "z": 3.367 },
    "target": { "x": -0.28, "y": 0.14, "z": 0.18 },
    "yaw": 24.064,
    "pitch": 32.086,
    "dist": 4.12,
    "azimuth_deg": 24.064,
    "elevation_deg": 32.086,
    "distance": 4.12,
    "fov_deg": 38.0
  },
  "pin": {
    "world_pos": { "x": 0.312, "y": 1.482, "z": 0.244 },
    "surface_normal": { "x": 0.42, "y": 0.71, "z": 0.56 },
    "screen_u": 0.48,
    "screen_v": 0.42
  },
  "snapshot_png": ".blood-bay/snapshots/review-001.png",
  "agent_prompt": "[Blood Bay Review · Normals]\nAsset: examples/studio_assets/studio_gyro.glb (sha256:a1b2c3d4e5f6)\n..."
}
```

## Integrating with Coding Agents

### Clipboard Paste (Zero Setup)
After clicking **Send to Agent**, press `Ctrl+V` / `Cmd+V` into Claude Code, Cursor, Codex, or Antigravity:

```text
[Blood Bay Review · Normals]
Asset: examples/studio_assets/synth_deck.glb (sha256:1805de2b44fe)
Part: SynthChassis
View: mode=pbr frame=36 eye=(1.14, 2.33, 3.37) dist=4.12
Pin 3D: (0.374, 0.283, -0.545) normal (1.00, 0.00, 0.00)
Snapshot: .blood-bay/snapshots/review-001.png
Feedback: [SynthChassis] Refine bevel and shading
Action: Update examples/studio_assets/synth_deck.glb in place; Blood Bay will hot-reload on save.
```

### Automated Watch Loop
Any agent or CI hook can watch `.blood-bay/feedback.json` for a new `review_id`:
1. Read `.blood-bay/feedback.json`.
2. Inspect `snapshot_png` visually and locate `pin.world_pos` / `pin.surface_normal`.
3. Regenerate or patch `asset` at its exact path.
4. Blood Bay detects the updated `sha256` and refreshes the live 3D viewport automatically.

---

## Embedded MCP Server (`blood-bay --mcp`, `2024-11-05`)

Launch Blood Bay in headless MCP stdio mode:

```sh
blood-bay --mcp
```

The server speaks standard **JSON-RPC 2.0 over stdio** (automatically detecting both newline-delimited JSON and `Content-Length` framing; `stdout` emits protocol frames only).

### Tool Reference

| Tool | Arguments | Behavior & Output |
| --- | --- | --- |
| `world_reset` | `preset?: "studio_floor" \| "empty_void"` | Resets `bbox3d` world (`g = -9.81 m/s²`, sleep & continuous collision enabled) with or without static floor plane at `y = 0`. |
| `spawn_part` | `id`, `shape?: "box" \| "cylinder" \| "sphere" \| "ramp" \| "panel" \| "glb" \| "obj"`, `mesh_path?`, `pos?: [x,y,z]`, `rot?: [rx,ry,rz] \| [x,y,z,w]`, `scale?: [w,h,d]`, `material?`, `mass?`, `static?` | Spawns (or replaces by `id`) a parametric beveled solid or imported mesh into both `bgpu` and `bbox3d`. `scale` gives full meter dimensions for primitives. |
| `spawn_glb` | `id`, `path`, `pos?`, `rot?`, `scale?`, `material?`, `mass?`, `static?` | Convenience alias to load a binary `.glb` mesh as a named rigid body. |
| `update_part` | `id`, plus any subset of `pos`, `rot`, `scale`, `material`, `mass`, `static` | Mutates an existing named part live, rebuilds its `bbox3d` body, resets displacement baseline, and wakes neighboring bodies. |
| `remove_part` | `id` | Destroys the named `bbox3d` body, removes the part, and wakes remaining dynamic bodies. |
| `step_physics` | `frames?: 180`, `dt?: 0.0166667` | Advances deterministic `bbox3d` physics `N` frames (4 substeps/frame) and returns aggregate + per-body telemetry: `{ id, pos, rot, lin_vel, max_displacement, settled, fell_below_floor, contacts_count, overlapping_pairs }`. |
| `capture_snap` | `out_path`, `camera?: "hero" \| "front" \| "side" \| "top" \| "iso" \| { eye \| yaw, pitch, dist, target }`, `mode?`, `theme?: "alabaster" \| "obsidian"`, `lighting?`, `exposure?`, `highlight_part?`, `replay_from?`, `feedback_path?` | Renders a 1280×720 4× MSAA Vulkan/D3D12 PNG (zero EXIF/text chunks), optionally replaying a saved `.blood-bay/feedback.json` camera/stage recipe, persists reproducible replay state to `.blood-bay/feedback.json`, and returns path, GPU frame time, and exact replay coordinates. |
| `verify_diff` | `before_png`, `after_png`, `out_diff_png?`, `threshold?: 10` | Runs a pure-Blood pixel/region diff with 3×3 speckle suppression, writes a Blood Red (`#dc1f3a`) contour + bounding-box diff overlay PNG, and returns `{ changed_pct, max_delta, changed_bbox_px, target_moved, background_quiet }`. |
| `export_glb` | `out_path` | Exports all currently assembled parts at their live post-physics poses and PBR materials into a standalone binary glTF 2.0 `.glb` file for Blender, Unreal Engine, or Blood Engine. |

### Mid-Turn Verification Pattern

1. `world_reset({ "preset": "studio_floor" })`
2. Assemble structural parts via `spawn_part` / `spawn_glb`.
3. Run `step_physics({ "frames": 180 })` — check `all_settled`, `any_fell_below_floor`, `max_displacement`, and `overlapping_pairs`.
4. If unstable, call `capture_snap` (persisting `.blood-bay/feedback.json`), patch supports with `spawn_part` / `update_part`, and re-run `step_physics({ "frames": 180 })`.
5. Replay the exact pinned view via `capture_snap({ "replay_from": ".blood-bay/feedback.json", ... })` and run `verify_diff` to confirm `target_moved: true`, tight `changed_bbox_px`, and `background_quiet: true`.
6. Once verified (`all_settled == true`, `max_displacement < 0.01`), call `export_glb` to emit the verified `.glb` asset.

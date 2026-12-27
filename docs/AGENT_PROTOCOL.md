# Blood Bay Agent Feedback Protocol (`blood-bay/feedback/v1`)

Blood Bay closes the visual review loop between a human technical artist and any 3D-capable coding agent (**Claude Code**, **Cursor**, **Codex**, **Antigravity**, or custom scripts).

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
  "mode": "pbr",
  "category": "Normals",
  "note": "Increase bevel crease sharpness on inner torus knot collar.",
  "camera_pose": {
    "eye": { "x": 2.41, "y": 2.25, "z": 3.12 },
    "target": { "x": 0.0, "y": 1.25, "z": 0.0 },
    "azimuth_deg": 37.8,
    "elevation_deg": 15.0,
    "distance": 3.85,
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
Asset: examples/studio_assets/studio_gyro.glb (sha256:a1b2c3d4e5f6)
View: mode=pbr frame=48 eye=(2.41, 2.25, 3.12) dist=3.85
Pin 3D: (0.312, 1.482, 0.244) normal (0.42, 0.71, 0.56)
Snapshot: .blood-bay/snapshots/review-001.png
Feedback: Increase bevel crease sharpness on inner torus knot collar.
Action: Update examples/studio_assets/studio_gyro.glb in place; Blood Bay will hot-reload on save.
```

### Automated Watch Loop
Any agent or CI hook can watch `.blood-bay/feedback.json` for a new `review_id`:
1. Read `.blood-bay/feedback.json`.
2. Inspect `snapshot_png` visually and locate `pin.world_pos` / `pin.surface_normal`.
3. Regenerate or patch `asset` at its exact path.
4. Blood Bay detects the updated `sha256` and refreshes the live 3D viewport automatically.

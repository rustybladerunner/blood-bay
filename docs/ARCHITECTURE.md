# Blood Bay Architecture

Blood Bay is a native, GPU-accelerated 3D asset, animation, and physics simulation review bay written in [Blood](https://github.com/anomalyco/blood) (`v0.0.24+`).

## System Overview

```mermaid
flowchart LR
    Dir["Watched Asset Folder (.glb / .obj / .png)"] --> Watch["DirWatcher (stat + SHA-256)"]
    Watch --> Loaders["OBJ & Binary glTF 2.0 Loaders"]
    Sim["bbox3d 60 Hz Physics World"] --> Scene["DrawInstance + Overlay Line Builder"]
    Loaders --> Scene
    Scene --> GPU["bgpu 4x MSAA Offscreen Renderer (D3D12 / Vulkan / Metal)"]
    GPU --> Slot1["External Texture Slot 1 (960x616 Viewport)"]
    GPU --> Slot2["External Texture Slot 2 (192x120 Reference PiP)"]
    Slot1 --> UI["Native Blood pkg/ui + hero.theme Dark Studio Shell"]
    Slot2 --> UI
    UI --> Feedback["Feedback Bundle (.blood-bay/feedback.json + PNG + Clipboard)"]
```

## Module Map (`app/`)

| Module | Responsibility |
| --- | --- |
| `math.blood` | `Vec3`, `Quat` (slerp), column-major `Mat4`, `Aabb`, `OrbitCamera`, screen-to-ray unprojection, Moller-Trumbore ray-triangle & ray-AABB picking |
| `mesh.blood` | 48-byte `Vertex` with per-triangle barycentric coordinates, `PbrMaterial`, `SubMesh`, `AnimClip`, chamfered studio box & smooth sphere builders, 3D pin gizmo |
| `loader_obj.blood` | Wavefront `.obj` parser with n-gon fan triangulation, smooth normal synthesis, tight bounds, and SHA-256 hashing |
| `loader_glb.blood` | Binary glTF 2.0 (`.glb`) parser reading JSON/BIN chunks, PBR metallic-roughness materials, node TRS transforms, and keyframe animation channels |
| `sim.blood` | Live `bbox3d` 60 Hz rigid-body architectural monolith demolition simulation with deterministic frame caching for instant bidirectional scrubbing |
| `renderer.blood` | Hardware `bgpu` renderer: 2048×2048 PCF shadow pass, cyclorama backdrop, anti-aliased metric floor grid, Cook-Torrance GGX PBR + procedural softbox IBL, barycentric Wireframe, World Normals, Bounds + 3D Pin line pass, and live Reference PiP |
| `watcher.blood` | Non-blocking directory watcher combining file size/mtime stat checks with SHA-256 verification for instant AI-agent hot-reload |
| `feedback.blood` | Structured `.blood-bay/feedback.json` writer, lossless PNG snapshot exporter, and clipboard-ready agent prompt formatter |
| `ui_kit.blood` | Dark-studio technical-art UI widgets built on `hero.core`, `hero.theme` (BloodRed dark skin + 245 Lucide vector icons), `pkg/ui`, and `motion` |
| `ui_view.blood` | 1280×720 16:9 studio workspace layout, interactive viewport drag/wheel/pin gestures, right inspector rail, and 60 FPS timeline scrubber |
| `main.blood` | CLI driver, interactive desktop event loop, and deterministic headless offscreen capture (`--snap` and `--video-dir`) |

## Rendering Pipeline

Every frame executes two GPU passes on the native `bgpu` device (Direct3D 12, Vulkan, or Metal):

1. **Shadow Depth Pass (`2048 × 2048`, `Depth32Float`)** — Renders all active scene meshes or `bbox3d` bodies from the warm-white studio key softbox.
2. **Main 4× MSAA Studio Pass (`Rgba8Unorm` + `Depth32Float` -> resolved `Rgba8Unorm`)**:
   - **Cyclorama Backdrop**: Fullscreen triangle with subtle dark-studio radial vignette.
   - **Studio Floor & Metric Grid**: `fwidth()`-antialiased 0.5m/2.0m technical grid with crimson X-axis, steel-blue Z-axis, radial fade, subtle reflection, and 3×3 PCF soft shadow receiver.
   - **Scene Geometry**: Switches cleanly per frame via uniform between **PBR** (Cook-Torrance GGX + 3-point + crimson grazing rim + procedural studio softbox reflections + ACES Filmic), **Wireframe** (`fwidth(bary)` anti-aliased edges over dark clay), **Normals** (world-space RGB normal map with silhouette rim), and **Bounds** (technical clay).
   - **3D Overlay Lines**: Origin triad, scene/object AABBs in Bounds mode, and glowing crimson 3D Defect Pin reticle + surface normal beacon.

The resolved RGBA8 texture uploads directly to Blood's native GPU window compositor via `ui.Window.upload_external`, achieving crisp 1:1 pixel presentation inside the native Blood UI chrome.

## Blood `v0.0.24` Dependency Verification

| Dependency | Version / Tag | License | Status on Windows Blood `v0.0.24` |
| --- | --- | --- | --- |
| `Joseluk/bgpu` | `v0.1.3` (`16028550`) | MIT | Verified clean (`D3D12`, `Vulkan`, `OpenGL`) via workspace submodule `vendor/bgpu` |
| `Joseluk/bbox3d` | `v0.2.2` (`768bfeed`) | MIT | Verified clean via pinned `.Git` dependency |
| `Porabuild/BloodHeroUI` (`hero.core`, `hero.theme`) | `v0.1.2` (`0dd182e5`) | Apache-2.0 | Verified clean via pinned `.Git` dependency (BloodRed dark skin, OKLab tokens, 245 Lucide vector icons); `packages/components` still targets Blood `v0.0.23` (`ui.motion.*`), so Blood Bay composes `hero.core` + `hero.theme` directly over Blood `v0.0.24`'s native `pkg/ui` and `pkg/motion` |

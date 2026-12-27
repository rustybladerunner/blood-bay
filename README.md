# Blood Bay

A native, GPU-accelerated 3D model, animation, and simulation review bay written in [Blood](https://github.com/anomalyco/blood) for AI-agent 3D workflows.

Drop a folder of `.glb` / `.obj` assets, animations, or physics/fluid simulation frames into Blood Bay, inspect them live at 60 FPS (orbit, wireframe, normals, turntable, side-by-side reference PiP, live file watch), pin exact visual defects, and send structured review feedback straight back to your coding agent in one click.

## Stack (MIT / Apache-2.0)

- **Language:** Blood (`v0.0.24+`)
- **Graphics & Compute:** [`bgpu`](https://github.com/Joseluk/bgpu) (MIT)
- **Simulation / Physics Playback:** [`bbox3d`](https://github.com/Joseluk/bbox3d) (MIT)
- **Desktop UI:** [`BloodHeroUI`](https://github.com/Porabuild/BloodHeroUI) (Apache-2.0)

## Status

In active MVP build. See `docs/` for architecture and benchmarks.

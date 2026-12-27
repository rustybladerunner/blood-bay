# Blood Bay ? Agent Instructions (Public-Bound MIT Repo)

This repository is **PUBLIC-BOUND** (`github.com/rustybladerunner/blood-bay`, MIT license).

## Non-Negotiable Public Hygiene Rules
1. **Zero PII or machine traces in tracked files, commits, screenshots, or videos:**
   - Never commit personal names, local usernames, absolute `C:\` or `T:\` user paths, hostnames, internal workspace names, or private project assets.
   - Use only synthetic/CC0 demo assets in `examples/` and screenshots/videos.
   - Strip EXIF/container metadata from any exported media and inspect every image/frame by eye (no OS taskbars, window chrome leaks, browser tabs, or other projects).
2. **Real compiling code only (zero vaporware):**
   - Must compile cleanly on Blood (`v0.0.24+`) with `blood test`, `blood check`, and `blood lint` (`0` findings).
   - Never claim a 3D renderer or viewer works from a build exit code alone?capture and visually inspect real rendered frames.
3. **No Roblox / low-poly / toy-like look:**
   - Demo scenes and UI must look crisp, high-craft, dark-studio technical-art quality (clean studio HDRI/rim lighting, sharp typography, accurate normals/wireframe/PBR modes).
4. **Build/cache placement:**
   - Route compiler caches (`BLOOD_DB`), temp directories, and binaries outside git (or in gitignored `out/`/`.blood/`). Never write scratch files to `C:\`.
5. **Publishing gate:**
   - Do NOT create the GitHub remote or `git push` until the MVP builds, passes all tests + visual verification + full PII scan, and the operator gives explicit final go-ahead.

# ez-render-cycles-build

Build-only repository: builds **Cycles Standalone for Windows**
(Apache-2.0, blender/cycles) with the EZ Render pass patch, for
the EZ Render SketchUp plugin's standalone engine (Fase 2).

Contents:
- `.github/workflows/build-cycles-windows.yml` — MSVC + CUDA +
  OptiX build on windows-latest; smoke-renders a test scene and
  verifies the depth/normal/albedo pass files; publishes
  `cycles-windows-x64.zip` as artifact + release asset.
- `standalone/passes.patch` — app-level patch (src/app only):
  `<pass type="depth|normal|diffuse_color" />` XML elements write
  `<stem>_depth.exr`, `_normal.exr`, `_albedo.exr` next to the
  main output. Stock behavior unchanged without `<pass>`.
- `standalone/smoke.xml` — CI smoke scene (procedural checker texture, no binary assets).

Cycles is pinned to `6ea3d9bcd81a24e880f3b0cb71863cc8077c3288`
(5.4.0), the commit the Linux proof used. CUDA kernels target
sm_75 (RTX 2070) for the prototype gate.

Install the result: unzip `cycles-windows-x64.zip` into
`%APPDATA%\EZRender\cycles\`, then EZ Render's Engine setting
"Cycles Standalone" finds it automatically.

Cycles is Copyright the Blender Foundation / Cycles contributors,
Apache License 2.0. This repo contains no EZ Render plugin source.

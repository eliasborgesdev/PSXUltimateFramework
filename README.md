# PSX Ultimate Framework 1.2.1

**Retro visuals. Modern workflow.**

Free retro rendering toolkit for Unity 6.5 / Universal Render Pipeline (URP).

PSX Ultimate Framework (formerly PSX Framework) combines early 3D console-inspired materials, atmosphere and analog display effects in one modular toolkit. Use individual effects or combine them to build your own aesthetic.

## Features

| Category | Features |
|---|---|
| Materials | Surface, Vegetation, Opaque Water, Transparent Water, Lava |
| Retro Screen | Pixelation (resolution or fractional pixel scale), color reduction, dithering |
| Atmosphere | Distance Fog, height influence, sky control |
| Post processing | Bloom (Full/Economy), Vignette, RGB Split (3 modes), Bleach Bypass, Film Grain |
| Analog | CRT Display and VHS Signal |
| Water | Waves, procedural ripples, crest/contact foam, vertical absorption, transparency |
| Environment 1.1 | Global wind, atmospheric particle shader, Rain/Snow/Ash/Dust/Leaves presets, vegetation integration |
| Liquid Physics 1.2 | Optional buoyancy, drag, currents, pooled ripples and splash particles, underwater volume treatment, procedural lava |
| Editor | Hub, 8 profile presets, material creation, validation and three demo scene generators |

## Requirements and compatibility

- Target: Unity 6.5 (6000.5), Universal 3D / URP with Render Graph enabled.
- Use a Base camera and enable Post Processing for screen effects. For the combined water/fog path, disable MSAA and use opaque depth capture.
- Built-in Render Pipeline and HDRP are not supported. XR, camera stacking, mobile, other graphics APIs and other Unity versions have not been certified. No external packages beyond the Unity rendering dependencies are required.
- The previous candidate 0.9.1 was reported working in the developer's Unity 6.5 tests. No independent Player build or GPU benchmark was run for this release packaging.

## Installation

1. Back up the project. Download the official ZIP and close Unity.
2. Merge the ZIP's `Assets` folder into your Unity project's `Assets`; preserve the included `.meta` files. Do not create duplicate framework folders.
3. Open Unity. In the Universal Renderer Data actually used by your camera, add **PSX Retro Renderer Feature** once. If necessary, assign `Assets/PSXFramework/Shaders/RetroScreen.shader` to Screen Shader.
4. Enable Post Processing on the camera. Create a Global Volume, create or assign a profile, and select **Add Override > PSX Ultimate Framework > 01 - Retro Screen**. Enable the relevant parameter overrides and set Global Intensity and Pixelation Intensity to 1.
5. For water, enable Depth Texture in the active URP asset, set depth copy to After Opaques where available, enable Water Depth Capture on the feature, and keep MSAA disabled for combined fog/water. Water meshes should be subdivided for geometric waves.
6. Open **Tools > PSX Ultimate Framework > Welcome & Tools** for presets, materials, guides and diagnostics. Optional Setup is not required when the feature has been manually configured.

Updating from 1.1 or earlier? Merge the files and retain your existing Renderer Feature, materials and profiles. Do not duplicate the feature.

## Environmental Foundation 1.1

Use `Tools > PSX Ultimate Framework > Environment` to create a Global Wind controller or a dedicated particle emitter. No external texture or Volume required. Use Play Mode; the emitter can follow an assigned target or MainCamera. See `Assets/PSXFramework/Documentation/TESTE-AMBIENTE.txt` for settings, demo and limitations. Transparent particles may be hidden by depth-based Retro Fog; no weather manager, collision, wetness or accumulation is included yet. Existing shader names and folder remain unchanged. Unity compilation and GPU validation of 1.1 are pending.

## Water & Liquid Physics 1.2

In Play Mode, add a PSX Liquid Volume to a horizontal water/lava surface, remove the solid surface collider, and add PSX Buoyant Body to Rigidbody objects with colliders. Configure relative density (water = 1; less floats, more sinks), sample points, immersion band, drag and current. The existing water material is not changed. Optional PSX Liquid Effects generates pooled ring meshes and splash particles; PSX Underwater View drives a dedicated volume using camera depth. Lava uses a new procedural shader and optional liquid physics. Use the Water menu or Hub to create a standalone demonstration scene. See `Assets/PSXFramework/Documentation/TESTE-LIQUIDOS.txt` for setup, expected results and limitations. Unity compilation, GPU and Player tests are pending.

## Tools and troubleshooting

- `Tools > PSX Ultimate Framework > Quality > Run Editor Validation` checks the editor configuration, not GPU or build correctness.
- `Create Demo Scene` generates an additive scene and separate assets; open that scene alone to test. It does not overwrite existing assets or modify your renderer.
- `Reimport PSX Shaders` helps if material UI changes are not visible.
- If screen effects are absent, check the active renderer, feature, camera post processing, Volume Mask, weights and overrides. For Scene View, enable its post-processing display.
- Water depth issues: use Capture, Depth, Contact and Absorption previews, and check the Frame Debugger. See `Assets/PSXFramework/Documentation/TESTE-AGUA.txt`.
- Terrain uses native URP Terrain/Lit; no dedicated retro geometry distortion for Terrain. Water physics is optional and approximate; no refraction or physically accurate reflections. Contact foam and depth effects are screen-space approximations, and other transparent objects may not supply depth. Bloom is a local approximation. Compatibility and performance depend on the project.

## License

Free for personal and commercial projects, with optional credits. You may modify the asset for your own projects and distribute completed games incorporating it. Do not redistribute or sell the asset itself, publish its source or claim authorship. This is proprietary source-available freeware, not open source. See [LICENSE.txt](LICENSE.txt) and [LICENSE-PT-BR.txt](LICENSE-PT-BR.txt) for full terms, including private collaboration and end products.

## Documentation and credits

Local documentation is in `Assets/PSXFramework/Documentation/`. See [CHANGELOG.md](CHANGELOG.md) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Independent project; not affiliated with Sony, PlayStation or Unity. No third-party visual assets are bundled.

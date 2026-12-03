# 📘 PSX Ultimate Framework 1.0 | Built-in Legacy Preview | Complete user guide

English labels match the Unity interface. All tool paths begin at `Tools > PSX Ultimate Framework Built-in` unless otherwise noted. You do not need every module: pick the ones your game needs.

## 1. Installation and first steps

This is a **legacy preview with initial developer testing, not exhaustive validation** for Unity 6.5 Built-in Render Pipeline, separate from the URP edition. Start in a fresh Built-in 3D project, Forward camera, Windows Direct3D 11/12. No URP, HDRP, SRP Core or Post Processing Stack is required. Unity UI is used for the camcorder; TMP is optional. Other versions and platforms are not certified.

1. Back up your project. Close Unity and copy the ZIP's Assets folder into the root of a **new Built-in project**. Do not merge with the URP edition. Retain this edition's .meta files.
2. Open Unity and check the Console. Select Main Camera, then `Tools > PSX Ultimate Framework Built-in > Setup > Add Camera Effects`. Enable Capture Depth and Screen Effects. Turn off camera MSAA and Quality anti-aliasing for first tests.
3. Create a preset under `Create Profile > Authentic PSX` and assign the asset to Base Profile on PSX Builtin Camera. Open the profile, click an effect to edit its settings. Base Profile uses every setting; global volumes blend only checked overrides. Add effects in the profile Inspector. Use Setup > Create Global Effects Volume to assign a separate global override profile; Weight and Priority control blending. Only global volumes are implemented; the camera Volume Mask selects layers.
4. Use `Setup > Create Basic Demo Scene`; open the saved scene alone. Press Play. Try the other module demos only after this first test.
5. Water requires Capture Depth, which uses the native opaque camera depth texture. Unlike URP, transparent water is not separately captured for fog. Keep native RenderSettings fog off when testing PSX fog to avoid double fog.

## 2. Basic materials and screen effects

Under `Create Material`, choose Retro Surface or Vegetation and assign it to a MeshRenderer. Base Texture/Color set appearance; Point Sampling keeps pixels sharp; Vertex Snapping moves vertices onto a grid; Affine Distortion approximates old texture interpolation. Lighting Mode selects Unlit, Vertex Lit, Pixel Lit or Flat Lit. Use Alpha Clipping for cutouts and Face Culling for visible faces. Subdivide meshes when deformation needs more vertices.

| Override | Purpose |
|---|---|
| Retro Screen | Resolution or scale pixelation, fractional color quantization and dithering. |
| Distance Fog | Distance, height, noise and local fog. |
| Retro Bloom | Stylized glow, Full/Economy. |
| Vignette | Darkens screen edges. |
| RGB Split | Separates channels: Classic, Red Cyan and Magenta Green. |
| Bleach Bypass | Contrast and desaturation. |
| Film Grain | Film noise, including fine finishing grain. |
| CRT | Simulates a tube display. |
| VHS | Simulates tape signal and analog distortion. |

Create ready-made profiles in Create Profile: Authentic PSX, Modern Retro, Low Color, Analog Horror, CRT Arcade, Silent Fog, Clean VHS and Soft Film. Adjust overrides independently; each effect is optional. The PSX camera Volume Mask must include the global effects volume layer.

## 3. Water and lava

Create Opaque Water or Transparent Water on a horizontal Plane. Wave Height, Frequency and Speed define waves; use a subdivided mesh. Ripple Intensity adds small variations; Crest Intensity controls wave foam; Contact Intensity/Width/Softness/Breakup control object outlines. Depth Range and Absorption Strength/Density control depth color and absorption. Surface Opacity controls transparency. Rain Ripples responds to global rain or Local Rain Preview without real droplet collisions. Lava has flow, crust, glow and waves, without automatic damage.

Foam test: place an opaque cube through water, temporarily disable Fog and other effects, set Contact Intensity 1, Width .45, Softness .25, Breakup 0, Crest 0. Use red Foam Color. Water Preview: Capture green = geometry detected, cyan = no geometry, magenta = unavailable capture. Contact shows the mask; Depth and Absorption show other stages. Check Capture Depth on PSX Builtin Camera and MSAA Off. Return to Normal for final appearance.

Limits: screen-space depth, no physical refraction or reflections; other transparent objects may not provide depth. Fog uses opaque scene depth, not the composited water surface; water and transparent objects may show fog artifacts.

## 4. Liquid physics

1. Remove the solid surface collider; create a separate floor below. In Water, use Add Liquid Volume to Selected Surface, Depth 4 and Density 1 (lava 2.5).
2. Create cubes with a Collider and non-kinematic Rigidbody; use Add Buoyancy to Selected Objects. Body Density .5 floats and 1.6 sinks in water. Immersion Band and sample points tune stability; Current moves bodies and Drag resists motion.
3. On water, Add Ripples and Splashes; on the body, enable Emit Effects. Set speed thresholds, interval and radius. On the camera, Add Underwater View to Selected Camera for tint and vignette when submerged. Use separate Volume masks for multiple cameras.
4. Create Liquid Physics Demo Scene provides an example. Waves are sampled approximately; horizontal liquids only, no full fluid simulation or gameplay rules.

## 5. Particles and wind

In Environment, create Rain, Snow, Ash, Dust or Leaves. Atmospheric Emitter uses a dedicated Particle System; Follow Main Camera or Follow Target sets coverage, Intensity/Particles Per Second/Max Particles/Lifetime control density and Fall Speed, Turbulence, Wind Influence tune motion. Apply selected preset resets settings. Use Shape and an optional texture for variation.

Create Global Wind controls XZ Direction, Strength, Gust Strength/Frequency and Priority. On Vegetation, Global Wind Influence 1 and local Wind Strength 0 isolate global wind. Set local root Y=0 and a suitable Bend Height. Rain does not detect roofs and snow does not accumulate; transparent particles may conflict with depth fog. Use Create Environment Demo Scene to test.

## 6. Retro lighting

In Lighting, use Presets > Warm Street Lamp, Cold Street Lamp or Flickering Fluorescent. Light Beam is a hollow transparent cone; Halo is camera-facing glow; Ground Light projects a flat patch onto a collider. Fake Point Light adds artificial lighting to compatible materials: Fake Light Influence 1 and a Lighting Mode other than Unlit. Up to eight global lights by priority. Fake lights do not calculate occlusion.

Select an object and use Add Blob Shadow to Selected Objects; the floor needs a Collider, and the shadow follows height and ground normal. Add Flicker to Selected Light controls PSX or Unity lights (Smooth, Fluorescent, Pulse, Broken). Set color, intensity and range; reduce the Directional Light for comparison. Create Lighting Demo Scene combines the effects. Flat projections are not decals or physical volumetric lighting.

## 7. Advanced materials and Terrain

Layered Surface combines a base and two Overlay layers, with texture, tint, tiling, offset, strength and Multiply/Color Blend/Add. RGB mask: red for layer 1, green for 2. Dirty Surface and Wet Surface are presets. Local Wetness/Global Wetness Influence control stylized darkening and highlights; Materials > Create Global Wetness gives shared control.

Retro Glass/Frosted Glass: adjust Face Opacity, Edge Opacity/Sharpness, Dirt Strength and Procedural Frost; test a Quad in front of an opaque object. No real refraction or blur. PSX Terrain: create Terrain and up to four Terrain Layers, select it and use Materials > Prepare Selected Terrain. Draw Instanced is disabled; experimental four-layer Terrain, no dedicated distant basemap or Meta pass. Native Terrain remains an option. Create Advanced Materials Demo Scene for comparison.

## 8. Boids and living vegetation

In Living Environment, Create Fish School, Bird Flock or Insect Swarm. Agent Prefab replaces the model; use a visual prefab without gameplay or dynamic Rigidbody. Count, Area Size, Speed, Neighbor Radius, Separation, Alignment, Cohesion, Boundary Strength, Wander, Simulation Hz control flocking. Rebuild flock applies population/model changes in Play. No obstacle avoidance; default procedural models are not animated.

Add Vegetation Interactor to Selected Objects creates a visual deformation point; set Radius and Strength. On the material, set Interaction Influence 1, a suitable Bend Height and a subdivided mesh. Up to eight interactors by priority; colliders do not deform. Rain Influence, Local Wetness, Global Wetness Influence, Wet Darkening, Wet Highlight and Rain Flutter tune rain response. On water, Global Rain Influence 1 and Local Rain Preview 0 receive procedural rain rings. Create Living Environment Demo Scene tests modules together.

## 9. Fog and sky

In Distance Fog, set Intensity 1, Start 3, End 25, Sky Fog 1 and Horizon Match 1. Ground edges must lie beyond End. Ground Fog Density .35, Top 1.5, Thickness 2 produce ground fog; Noise Strength/Scale/Speed animate it; Exponential Blend/Density shape falloff. Enable overrides. To isolate a zone, use Atmosphere and Sky > Create Local Fog Zone, Radius 3, Density .8, red color and Local Fog Influence 1; the sphere is a gizmo, not a mesh. Up to eight zones per camera.

Create Day/Sunset/Night Sky Material and assign in Lighting > Environment > Skybox Material; set camera background to Skybox. Time of Day, Azimuth, exposure, colors and Retro Finish shape sky; Sun/Moon/Stars control discs, phases and stars. Cloud Shape offers Cumulus, Stratus, Cirrus and Pixel Blocks; Coverage, Scale, Stretch, Rotation, Seed, Detail, Edge Softness, Horizon Fade and speed refine them. For horizon diagnosis, reduce Cloud Minimum Elevation, increase Horizon Fade, disable Sky Angular Grid/Color Steps. Create Atmosphere Demo Scene includes examples. Clouds are not physical volumes.

## 10. Day/night and weather

Create Sky Time Controller: assign Sky Material, set Hour 12/0 to compare day/night, Animate Time and Day Length Seconds for a cycle. Drive Sun Light controls an optional Directional Light; Environment Influence, Lit Material Influence and Fog Color Influence affect PSX materials and water; per-material Environment Light Influence opts out. Drive Unity Ambient is optional for native materials. No baked GI recalculation.

Weather > Create or Connect Weather Manager binds/creates Rain, Snow, Wind, Wetness and Lightning. Presets Clear, Overcast, Rain, Storm, Snow, Custom; Transition Seconds smooths changes; Auto Cycle defines a sequence. Drive Sky and Material Lighting Influence darken the scene; Drive Fog is opt-in on existing scenes (separate Volume). Lightning adjusts distance, width, segments, interval and flash; Test lightning / thunder in Play. Use your own sounds or procedural thunder; disable flashes for accessibility. Global weather, no roofs or snow accumulation. Create Dynamic Weather Demo Scene to test.

## 11. Camcorder, FPS and audio

Retro Media > Create Camcorder Overlay creates a Canvas in the Editor. Text Backend Auto/TMP/Legacy Text, optional fonts, color, size, margins, Recording/Playback/Security/Custom, REC dot, battery, real/fictional clock, tape counter and guides. For TMP, install the package, create a TMP Font Asset from your font and assign it; Build / Rebuild Camcorder Canvas applies changes. Home Video is optional: install from the original ZIP you own (Art/Fonts/HomeVideo) or use the local script. No font binaries included. Canvas does not block clicks; overlay does not record video or automatically receive VHS distortion.

Add Visual Framerate to Selected Camera: PSX Builtin Camera, Screen Effects on, MSAA Off, FPS 15. Holds the image, not a GPU saving; UI and simulation continue. XR, stacking and dynamic resolution are not certified. Create Application Framerate Controller limits actual FPS; optional Override VSync, no fixedDeltaTime changes.

Add Retro Audio to Selected Source or Listener: Clean, PSX, EightBit, Radio, Tape, Underwater, Custom presets. Apply selected preset sets values; Mix 0 bypasses; Bit Depth/Sample Rate degrade signal, High/Low Pass filter, Drive saturates, Noise follows signal, Output Gain adjusts output. Start at Noise 0; avoid unintended filter stacking. Underwater is manual; not exact PS1 hardware emulation. Create Retro Media Demo Scene tests all three modules.

## 12. Developer Toolkit

Open Tools > PSX Ultimate Framework Built-in > Developer Toolkit in Edit Mode.

| Tab | How to use |
|---|---|
| Presets | Select material/component/profile; Use selected asset / component; Save custom preset in project or Export settings JSON. Apply saved preset or Import and apply JSON restores values to a compatible target. Create new material / profile makes a new asset; Duplicate full asset preserves local references. |
| Materials | Select opaque Standard, Unlit/Texture or Unlit/Color; Convert to PSX Surface copies creates copies without reassigning. Batch retro geometry edits compatible PSX material properties; Undo restores values. |
| Quality | Select Volume Profile; Full 17 Bloom samples, Economy 9, Minimal disables Bloom; creates a copy. Does not change pipeline settings, resolution or VSync. |
| Diagnostics | Scan loaded scenes and active pipeline; Copy report/Save report; Run preset smoke test checks value and override round-tripping. |

JSON does not store textures, object references, lists, scripts, keywords or render queues. Existing profiles update only existing effects. Not a full backup. Conversion does not reproduce full PBR, normal maps, emission or transparent materials. Reports may contain local names; review before sharing.

## 13. Troubleshooting, integration and performance

| Symptom | Check |
|---|---|
| Pink material | Console, active Built-in pipeline, shader import errors. |
| Missing screen effect | PSX Builtin Camera, Screen Effects, Base Profile or global profile, Volume Mask/weight/overrides. |
| Missing foam | Capture/Contact, Capture Depth, MSAA Off, opaque geometry and Frame Debugger. |
| Fog horizon seam | Intensity/Sky Fog/Horizon Match 1, End before edge, disable noise initially. |
| Objects do not darken | Sky Time and Environment Influence, material Environment Light Influence, Drive Sun Light/Ambient if needed. |
| Missing camcorder | Canvas and backend/font asset, Rebuild in Edit Mode. |
| Noisy audio | Noise 0, Mix 0 for comparison, stacked filters, Drive/Gain. |

Use only needed modules; disable Capture Depth on cameras that do not need depth-based water. Limit particles and boids, use Economy Bloom and measure GPU/CPU/Memory in Profiler. Global limits are cost controls, not FPS guarantees. Run Editor Validation, Preset Smoke Test and a standalone build. XR, HDRP, Deferred, camera stacking, mobile and other platforms are not certified. This is an audiovisual toolkit, not player, inventory or crafting gameplay.

C# integration: namespace `EB.PSXFramework.Builtin`; Editor `EB.PSXFramework.Builtin.Editor`. Separate namespace, shader names and GUIDs; do not migrate existing URP scenes or presets directly. See Inspector tooltips. Initial hands-on testing by the developer was successful; individual modules and standalone builds have not all been verified. Shader support, native depth, lighting, terrain and integration require real testing. Directional illumination and fake lights are supported in design; native real-time shadow reception and additional real lights were not ported.

## License

See `LICENSE.txt` and `THIRD-PARTY-NOTICES.txt`. Free personal/commercial use, optional credit, no redistribution of the asset.

# PSX Ultimate Framework 1.0

![PSX Ultimate Framework](Assets/PSXFramework/Editor/PSXInspectorBanner.png)

[English](README.md) | [Português](README-PT-BR.md)

**😎 Build the retro game you’ve always wanted to make! 😎**

Love chunky pixels, wobbly textures, mysterious fog and nostalgic VHS visuals? You’re in the right place! :D

**PSX Ultimate Framework** is a free, modular audiovisual toolkit for Unity. Whether you’re making a creepy horror game, an adventure or something completely weird, pick the tools you need and make it your own. No player controller or inventory: your game, your rules.

Available for **URP and Built-in Render Pipeline**.

## 🎮 Choose your edition

| Edition | Status |
|---|---|
| URP Edition | Main, recommended edition; active development |
| Built-in Legacy Edition | Preview, initial testing successful; limited compatibility, no planned future updates |

**URP** is the main edition and the reference for the feature list below. **Built-in** is a separate legacy alternative, provided as-is. Some features may behave differently, be incomplete or fail. Transparent-water fog, native real-time shadow reception, additional real lights and distant Terrain rendering do not have full parity; Terrain is experimental. No ongoing maintenance or new features are planned for Built-in.

## 📦 Download

Download the ZIP for your pipeline from the official itch.io page linked in the repository’s **About** section. This repository contains documentation and support only.

> ⚠️ Install only one edition in a project. Do not merge URP and Built-in files, scenes or presets.

## ✨ What is inside

| Module | Features |
|---|---|
| 🎨 | Retro materials, glass, terrain, layers and lava |
| 📺 | Pixelation, color reduction, dithering, fog, bloom, vignette, RGB split, bleach, grain, CRT and VHS |
| 🌊 | Water, foam, absorption, buoyancy, splashes and rain |
| 🌿 | Wind, particles, boids, interactive vegetation and wetness |
| 💡 | Fake lights, halos, beams, shadows and flicker |
| ⛈️ | Procedural sky, day/night, local fog and weather |
| 📼 | Camcorder, visual/real FPS and retro audio |
| 🛠️ | JSON presets, conversion, quality, diagnostics and demos |

## 🚀 Get started

### URP Edition

1. Create a Universal 3D project in Unity 6.5 (6000.5), using URP and Render Graph. Back up existing projects.
2. Close Unity and merge the ZIP's `Assets` folder into your project. Keep all `.meta` files.
3. Open Unity and check the Console. Under `Tools > PSX Ultimate Framework > Welcome & Tools`, open optional Setup or configure your active Universal Renderer Data manually: add **PSX Retro Renderer Feature** once and assign `Shaders/RetroScreen.shader` if needed.
4. For screen effects, use a Base camera with Post Processing enabled. Create a Global Volume with a Profile, then `Add Override > PSX Ultimate Framework > 01 - Retro Screen`. Enable the override checkboxes and adjust intensity/pixelation.
5. For water and fog, enable Depth Texture, After Opaques when available, disable MSAA and enable Water Depth Capture. Start with Render Scale 1.
6. Use `Quality > Create Demo Scene` to generate a new scene, save it and open it alone before Play. Demos do not reinstall the feature. For updates, merge files; do not run Setup again.

### Built-in Legacy Edition

1. Create a fresh Unity 6.5 3D Built-in project (Forward rendering). Back up your project and close Unity before merging the ZIP’s `Assets` folder. Keep `.meta` files.
2. Open Unity and check the Console. Select Main Camera and use `Tools > PSX Ultimate Framework Built-in > Setup > Add Camera Effects`.
3. Enable Capture Depth and Screen Effects; disable MSAA for initial tests.
4. Create `Create Profile > Authentic PSX` and assign it to Base Profile on PSX Builtin Camera. Or use `Setup > Create Basic Demo Scene` to try a ready-made scene.
5. Follow the Built-in manual for the remaining modules. No Post Processing package or URP/SRP Core installation is required.

## 🧪 Compatibility

| Requirement | URP | Built-in Legacy |
|---|---|---|
| Unity 6.5 | Tested during development | Initial developer test successful |
| Unity 6.0–6.4 | Not officially tested | Not officially tested |
| Render Graph | Required | Not required |
| Post Processing package | Not required | Not required |
| HDRP | Unsupported | Unsupported |

Earlier Unity 6 releases may work, but compatibility is not guaranteed. XR, mobile and other platforms are not certified. Built-in has not undergone exhaustive module or standalone build validation.

## 📚 Documentation

| Edition | English | Português |
|---|---|---|
| URP | [Manual](Assets/PSXFramework/Documentation/MANUAL-EN.md) | [Manual](Assets/PSXFramework/Documentation/MANUAL-PT-BR.md) |
| Built-in | [Manual](docs/builtin/MANUAL-EN.md) | [Manual](docs/builtin/MANUAL-PT-BR.md) |

[Changelog](CHANGELOG.md) · [Third-party notices](THIRD-PARTY-NOTICES.txt)

## 🐛 Support

Use Issues for reproducible URP bugs and Discussions for questions and ideas. Built-in limitations can be discussed, but fixes or ongoing support are not promised. Include your edition, Unity version and reproduction steps; do not upload the framework ZIP, credentials or private project files.

## 📜 License

Free for personal and commercial projects, optional credit. Modify for your own projects and sell finished games. Do not redistribute or resell the asset or claim authorship. Source available under a custom license, **not open source**. Read [the license](LICENSE.txt).

AI-assisted development, with developer direction and testing. Independent project, not affiliated with Sony, PlayStation or Unity.

**Happy game development! :D**

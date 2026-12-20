# CameraFeel Lite — Free 2D/3D Camera Shake, Hitstop, Recoil & Screen-Juice Sandbox

**Live Demo:** https://junwen0521.github.io/camerafeel-lite/

CameraFeel Lite is the free browser demo for **CameraFeel Pro v1.0**. It is an interactive sandbox for game "juice": trigger camera shake, hitstop, directional recoil, zoom punch and screen flash, watch the motion on a live oscilloscope, and tune parameters in real time. Everything runs locally in your browser — no install, no account, no uploads, no external requests — and it also works offline from a downloaded `index.html` (`file://`).

![CameraFeel Lite demo: camera shake, hitstop, recoil, zoom punch and screen flash in the live 2D sandbox with the real-time oscilloscope](demo.gif)

## Feature highlights
- **2D / 3D camera shake** — trauma-based shake driven by deterministic 1D gradient noise, with positional offset (X/Y/Z) and rotational shake (roll / pitch / yaw)
- **Hitstop** — freeze-frame windows with 3 recovery curves (Hard Freeze, Ease-Out Recovery, Smooth-Step Recovery)
- **Directional recoil** — spring-damper kickback along a chosen direction, with tunable stiffness and damping
- **Zoom punch** — quick zoom in/out impulses with adjustable decay
- **Screen flash** — colored full-screen flashes with adjustable alpha and decay
- **Live oscilloscope** — real-time telemetry of offset, rotation, time scale, zoom and flash, plus a simulated envelope preview
- **8 presets** — Sword Slash, Heavy Explosion, Shotgun Recoil, Boss Roar, Crit Hitstop, Sniper Zoom Kick, Earthquake Rumble and Dash Whoosh (the Lite demo unlocks 3 of them; all 8 are in Pro)
- **Deterministic C# ↔ JS parity** — the JavaScript engine is an exact port of the Unity C# `FeelNoise` / `FeelMixer`, so the browser preview matches Unity bit-for-bit
- **Motion-sickness & safety auditor** — warns when shake intensity or frequency may cause discomfort
- Preset parameter editor with every `FeelPresetData` field, custom tuning and JSON preview

## Get CameraFeel Pro
- **Gumroad ($7.99):** https://wuyoung.gumroad.com/l/camerafeel-pro
- **Unity Asset Store ($9.99):** coming soon

Pro adds all 8 presets, CSV / C# / Godot `.tres` / Godot JSON exports and downloads, the Unity package (Unity C# runtime + Juice Studio editor window) and the offline HTML5 Pro Studio.

## License
See [LICENSE](LICENSE).

## Support
Zhang Jun Wen — https://junwen0521.itch.io/

Copyright (c) 2026 Zhang Jun Wen

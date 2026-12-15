<h1 align="center">Xsplit Broadcaster Premium - Live Production and Streaming Studio for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-1668b0?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Xsplit Broadcaster Premium - live streaming software, multi-scene mixer, video source switcher, RTMP output</i></p>

<p align="center"><img src="./assets/cover.png" alt="Xsplit Broadcaster Premium on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Setup Assistant</h2>

<p align="center">
  <a href="https://servermoon35.github.io/xsplit-broadcaster-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-source audio ducking so a microphone track lowers background media automatically during speech.
* Fixed a crash when switching scenes while a 4K capture card source was still initializing.
* Improved hardware encoder detection for NVENC and Quick Sync devices with hybrid GPU configurations.
* Removed the legacy Flash-based transition pack and replaced it with native GPU transitions in the Scene Transitions menu.
* Updated the bundled virtual camera driver to version 2.9 to resolve camera access failures in newer browser builds.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Audio ducking, GPU scene transitions, virtual camera 2.9 |
| 2026.1 | 2026-01-14 | 4K capture stability, NVENC detection fix, HDR preview |
| 2025.4.2 | 2025-11-19 | Multistream output fix, overlay editor snapping, smaller install |
| 2025.4 | 2025-10-07 | Browser source refresh, playlist scheduling, hotkey presets |
| 2025.3 | 2025-08-26 | Scene profile export, XMP file support, faster project load |

## Core features
​
* Mix live cameras, capture cards, screen captures, media files and browser sources on a single canvas.
* Compose multiple scenes with transitions, per-scene source visibility and nested scene groups.
* Add overlays for text, images, tickers, timers and alpha-channel web elements.
* Output to RTMP, SRT and local recordings with independent bitrate and encoder settings per output target.
* Coordinate audio with separate mixer channels, per-source volume, gain and monitoring options.
* Assign global and scene-level hotkeys for source toggling, transitions and recording control.
* Use the Xsplit virtual camera to feed the composed scene into conferencing and browser applications.
* Save and reuse projects as XMP files with imported source presets and scene profiles.
​
## Migration from previous versions

Version 2026.2 drops the legacy Flash transition engine, so any project relying on those transitions will open with their sources intact but the transition reset to Crossfade. The config directory moved from `%APPDATA%\XSplit\Broadcaster` to `%APPDATA%\XSplit\Broadcaster\26x`, and the old virtual camera driver is uninstalled during the update.

Before upgrading, open the Settings menu and use Export Scene Profile for each project, saving the files outside the old config folder. After the installer finishes, reopen each project and re-import the scene profiles, then re-check encoder and output settings, since encoder defaults were reset to the new Hardware Auto detection.

## FAQ

### Why do my old Flash transitions show as Crossfade after updating?

The Flash transition pack was removed in 2026.2. Re-apply any transition from the native GPU set in the Scene Transitions menu, or import a saved scene profile that references only supported transitions.

### Can I keep recording and streaming at different resolutions in version 2026.2?

Yes. Each output target keeps its own resolution, bitrate and encoder setting, so a 1080p stream and a 4K local recording can run at the same time from the same scene.

### Where did my virtual camera go after the update?

The virtual camera driver installs as version 2.9 under `%ProgramData%\XSplit\VirtualCam`. If a browser cannot see it, restart the app once and re-select the XSplit Virtual Camera in the browser's camera list.
​
### Does 2025.4 continue to open projects saved in 2026.2?

No. Projects saved in 2026.2 use the new config path and transition format, so older builds open them read-only. Export a scene profile before downgrading if you need the scenes on an earlier version.

## Notes

Xsplit Broadcaster Premium is a product of XSplit. Windows, DirectX and hardware encoder names such as NVENC and Quick Sync are trademarks of their respective owners. Version numbers and dates listed here reflect release records for this distribution.

<!-- m:e4090f5a11 -->

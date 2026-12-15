<h1 align="center">Vmix HD - Multi-Camera Live Production Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a7ea4?style=flat" alt="Release 2026"></p>

<p align="center"><i>Vmix HD - live production software, multi-camera switching, video mixing, streaming encoder</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vmix HD on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ One-Click Setup</h2>

<p align="center">
  <a href="https://codjua59.github.io/vmix-hd/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a per-input audio delay trim in Settings > Audio that persists across preset reloads.
* Fixed a desync bug where NDI sources drifted from the master clock after 90 minutes of continuous switching.
* Improved replay buffer write throughput so 1080p60 recording to NVMe no longer drops frames during a four-camera cut.
* Removed the legacy DirectShow capture path; all capture cards now route through the unified Media Foundation pipeline.
* Updated the bundled FFmpeg build to 7.1, which adds AV1 output to the built-in recorder and stream encoder.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-11 | Per-input audio delay, NDI clock fix, AV1 recording |
| 2026.2 | 2026-01-28 | Unified capture pipeline, FFmpeg 7.1, replay buffer tuning |
| 2026.1.3 | 2025-12-09 | Multicorder bitrate presets, vMix Call reconnect, UI scaling fix |
| 2026.1 | 2025-11-18 | New mixer dock layout, 4K input preview, SRT output |
| 2025.4.2 | 2025-10-02 | Transition editor fixes, XML preset import repair |

## Core features

* Switch up to 1000 inputs with real-time mixing on a single Windows machine.
* Mix live cameras, NDI sources, video files, and screen captures in one bus.
* Record every input and the program output simultaneously with Multicorder.
* Stream to RTMP, RTMPS, SRT, and SRTLA endpoints from the built-in encoder.
* Insert graphics, titles, and media using the Overlay and virtual input channels.
* Control audio with per-input faders, compression, and a master bus limiter.
* Build and recall shows with XML presets that capture every routing and mix decision.
* Take vMix Call guests and remote contributors directly into the switcher.

## Migration from previous versions

Version 2026.2 retires the legacy DirectShow capture code path, so older capture card profiles stored in the settings folder are no longer read at startup. Any input bound to a DirectShow device needs to be re-added through Add Input > Capture Devices, and XML presets written before 2026.1 will import with those inputs flagged as missing until reassigned. The NDI discovery cache also moved from the install directory to `%APPDATA%\vMix HD\cache`.

Before upgrading, open Settings > Presets and export your current preset XML files, then copy the entire `C:\Users\<you>\Documents\vMix HD` folder to a backup location. Install 2026.2 over the existing version, launch it, and use Settings > Import Preset to bring the backed-up XML back in; items that fail to bind will be listed in the import summary for reassignment.

## FAQ

### Does Vmix HD support outputting to multiple streaming destinations at once?
​
Yes. Add each destination in the Stream settings, give it its own encoder profile, and enable them together; per-stream bitrate is set independently so a backup RTMP endpoint can run at a lower rate than the primary.

### Can I run Vmix HD on a machine with more than one graphics card?

It works, but the renderer is bound to the adapter selected at launch. Open Settings > Display and pick the adapter you want before starting a show, since changing it mid-session requires a restart.

### What happens to my Multicorder files when a recording stops unexpectedly?

Incomplete recordings are written to the output folder with an `.mcr` extension and can be recovered through Tools > Recover Multicorder; the tool rebuilds the container index from the raw streams already on disk.

### How do I move a show preset between two Windows machines?

Export the preset as XML from Settings > Presets, copy the XML plus any media it references, and import it on the second machine; input paths and capture device names are matched by name, so mismatches appear in the import report.

## Notes

Vmix HD is an independent product and is not affiliated with, endorsed by, or sponsored by vMix or StudioCoast Pty Ltd. All other trademarks are the property of their respective owners. Feature availability and behavior may differ across Windows builds and hardware configurations.

<!-- m:d4ca6dfc16 -->


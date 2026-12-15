<h1 align="center">Spitfire Audio Albion Tundra - Orchestral Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6366f1?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><i>Spitfire Audio Albion Tundra - orchestral sample library, string and brass sections, dynamic articulations, Windows composer tools</i></p>

<p align="center"><img src="./assets/cover.png" alt="Spitfire Audio Albion Tundra on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://script-fast-free.github.io/spitfire-audio-albion-tundra/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added 14 new legato articulations for the low strings section, including sul tasto and flautando transitions.
* Fixed a memory leak in the plugin host that caused RAM usage to climb after repeated patch switches in Kontakt.
* Improved disk streaming performance for the 24-bit sample pool, reducing initial load times by roughly 20 percent.
* Added native support for the VST3 plugin format alongside the existing VST2 and AAX builds.
* Removed the legacy 16-bit sample set from the default installer to reduce the download footprint.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-01-15 | New legato articulations, VST3 support, memory leak fix |
| 2025.4 | 2025-10-03 | Expanded brass dynamics, improved disk streaming, installer cleanup |
| 2025.2 | 2025-06-21 | Added sul ponticello strings, fixed note-off hanging, UI scaling |
| 2024.6 | 2024-11-08 | Rebalanced string sections, new mic positions, faster patch loading |
| 2024.3 | 2024-07-19 | Initial 100+ articulation set, dynamic range mapping, brass shorts |

## Core features

* Delivers 100+ articulations spanning strings, brass, and dynamic layers.
* Includes full string section patches with sustained, shorts, and legato variants.
* Provides brass section patches with dynamic crossfade mapping across velocity layers.
* Ships with multiple microphone positions for stereo and surround mixing.
* Supports VST2, VST3, and AAX plugin formats on Windows 10 and 11.
* Offers a broad dynamic range from pianissimo to fortissimo with smooth crossfades.
* Includes a standalone instrument host alongside the plugin builds.
* Uses a 24-bit sample pool with disk streaming for large patch loads.

## Migration from previous versions

Version 2026.2 removes the legacy 16-bit sample set from the default installer and changes the plugin registration path from the old VST2-only folder to a unified VST3 location. Existing projects that reference the 16-bit patches will show missing sample warnings until those patches are re-pointed to the 24-bit equivalents. Any custom microphone mix presets saved in the old format are still readable, but they will be converted on first load and cannot be saved back in the legacy format.
​
To upgrade, back up your existing patch presets and microphone mix files from the Spitfire Audio settings folder under your Windows user profile before running the new installer. After installation, open the plugin host and use the Import Presets option in the Settings menu to migrate your saved mixes. Re-save any project that used 16-bit patches with the 24-bit equivalents, then verify your VST3 plugin path in your DAW's plugin manager.
​
## FAQ
​
### Does Albion Tundra require Kontakt or does it run standalone?

Albion Tundra ships with its own standalone host and also runs as a VST2, VST3, or AAX plugin. You do not need a separate Kontakt license to load the library, though the plugin builds can be hosted inside any DAW that supports those formats.

### Can I install Albion Tundra on a secondary drive?

Yes. The installer lets you choose a sample library location on any connected drive during setup. If you move the library later, use the Relocate Library option in the Settings menu so the plugin host can find the sample pool without reinstalling.

### How large is the full sample library download?

The 2026.2 installer downloads approximately 42 GB for the 24-bit sample set. The standalone host and plugin binaries add under 200 MB. Disk streaming means you do not need to load the entire library into RAM at once.

### Does Albion Tundra support surround or multi-channel output?

The plugin exposes multiple microphone positions that can be routed to separate output channels in your DAW. This allows stereo, quad, and surround mixing configurations depending on your host's channel layout support.

## Notes

Spitfire Audio Albion Tundra is a product of Spitfire Audio Holdings Ltd. Windows is a trademark of Microsoft Corporation. Kontakt is a trademark of Native Instruments GmbH. All other trademarks are the property of their respective owners.

<!-- m:ee48071b23 -->

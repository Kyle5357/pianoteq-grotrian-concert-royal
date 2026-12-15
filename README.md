<h1 align="center">Pianoteq Grotrian Concert Royal - Modelled Concert Grand Piano on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2563eb?style=flat" alt="Version v1.0"></p>
​
<p align="center"><i>Pianoteq Grotrian Concert Royal - physical modelling piano, concert grand VST, 92-key piano, soundboard resonance, per-note voicing</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Pianoteq Grotrian Concert Royal on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Install Now</h2>

<p align="center">
  <a href="https://kyle5357.github.io/pianoteq-grotrian-concert-royal/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a per-note voicing panel under Instrument > Voicing with independent hammer hardness, strike point and unison detune sliders stored in the preset.
* Fixed sympathetic string vibration dropping out above C7 when the 92-key range was extended past the default keyboard map.
* Improved soundboard resonance rendering, cutting idle CPU load by roughly 18 percent on four-core CPUs during sustained pedalling.
* Removed the legacy 32-bit VST2 build; the installer now deploys VST3 and standalone only.
* Updated the bundled audio engine to version 8.4, which fixes a rare click when switching sample rate inside a running host.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 8.4.2 | 2026-02-11 | Per-note voicing panel, VST2 32-bit removed, engine 8.4 |
| 8.4.0 | 2025-11-27 | 92-key range extension, soundboard resonance rework, CPU reduction |
| 8.3.1 | 2025-09-04 | Pedal noise layer fix, preset browser search, installer rollback |
| 8.3.0 | 2025-06-18 | Unison detune control, MIDI CC mapping editor, 14 new presets |
| 8.2.3 | 2025-03-05 | Undo history for voicing edits, DPI scaling fix, licence check |

## Core features

* Physically modelled Grotrian Concert Royal grand with a full 92-key range from F0 to C8.
* Adjustable soundboard resonance depth and decay, controllable from the instrument panel or via MIDI CC.
* Sympathetic string vibration modelled per string group, with independent level and damping.
* Per-note voicing controls for hammer hardness, strike point and unison detune across all 92 keys.
* Standalone application plus VST3 plugin, sharing the same preset library and audio settings.
* Preset browser with tag filtering, A/B compare and undo history for voicing edits.
* Microphone and output stage with movable stereo pairs and per-channel delay and gain.
* MIDI mapping editor for continuous controllers, aftertouch and pedal curves.

## Migration from previous versions

Version 8.4 drops the 32-bit VST2 plugin and moves all voicing parameters into a new per-note data block inside the preset file. Presets saved under 8.3 and earlier still load, but any per-note edits made in the old global voicing panel are flattened to the new panel's default curve and must be re-applied. The legacy `voicing.ini` file in the user data folder is no longer read at startup and can be deleted after the first launch of 8.4.

Before upgrading, copy your preset folder and your `voicing.ini` to a backup location outside the Pianoteq directory. Run the 8.4 installer, launch the standalone once so the preset store is rebuilt, then use File > Import Presets to bring your backed-up `.ptq` files into the new library. Check each preset's voicing panel after import and re-enter any per-note settings you relied on.

## FAQ

### Does the 92-key range affect how existing MIDI files play back?

No. Files written for an 88-key controller map identically, and the extra four keys at the top and bottom only respond to notes that were previously out of range. You can clip the range back to 88 keys in Instrument > Keyboard if you want the old behaviour.

### Where are per-note voicing settings stored now?
​
They live inside the preset file as a per-note block, so they travel with the `.ptq` when you export or share it. Global voicing values remain in the user data folder as before.

### Can I still use the 32-bit VST2 build with an older host?

Not in 8.4. If your host is 32-bit only, stay on 8.3.1, which remains available from the archive and installs side by side under a separate program folder.

### Why does the CPU meter read higher right after loading a preset?

The soundboard resonance model recalculates its impulse response on load, which causes a short spike. Readings settle within a few seconds of the first note, and the sustained idle load is lower than in 8.3.

## Notes

Grotrian and Grotrian Concert Royal are trademarks of Grotrian Piano Company GmbH. Pianoteq is a trademark of Modartt SAS. This page distributes the official Windows build of the instrument and is not affiliated with either company beyond licence terms.

<!-- m:37181dc20f -->

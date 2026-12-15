<p align="center">
  <img src="./VOIDWORM_Master_Artwork_512.png" width="160" alt="VOIDWORM product icon">
</p>

<h1 align="center">VOIDWORM</h1>

<p align="center"><em>Source-reactive industrial distortion for Windows.</em></p>

<p align="center">
  <a href="https://github.com/lew0nn/voidworm/releases/tag/v1.2.1"><img alt="Version 1.2.1, open release" src="https://img.shields.io/badge/version-1.2.1-8A00E6?style=flat-square&amp;labelColor=201726"></a>
  <a href="#download"><img alt="Windows x64 and macOS downloads" src="https://img.shields.io/badge/platform-Windows%20x64%20%7C%20macOS-0078D4?style=flat-square&amp;labelColor=17202A"></a>
  <a href="#download"><img alt="VST3, AU and Standalone downloads" src="https://img.shields.io/badge/formats-VST3%20%7C%20AU%20%7C%20Standalone-FF0051?style=flat-square&amp;labelColor=28171D"></a>
  <a href="https://github.com/juce-framework/JUCE/releases/tag/8.0.17-security"><img alt="JUCE 8.0.17-security" src="https://img.shields.io/badge/JUCE-8.0.17--security-00A8B5?style=flat-square&amp;labelColor=152326"></a>
  <a href="CMakeLists.txt"><img alt="C++17 project definition" src="https://img.shields.io/badge/C%2B%2B-17-F0A030?style=flat-square&amp;labelColor=282116"></a>
  <a href="LICENSE"><img alt="GNU AGPL v3 license" src="https://img.shields.io/badge/license-AGPL%203.0-7ED321?style=flat-square&amp;labelColor=182519&amp;logo=gnu&amp;logoColor=white"></a>
  <a href="https://github.com/lew0nn/voidworm/releases/latest"><img alt="Total VOIDWORM release downloads" src="https://img.shields.io/github/downloads/lew0nn/voidworm/total?style=flat-square&amp;label=downloads&amp;labelColor=1C0B36&amp;color=7340D8&amp;logo=github&amp;logoColor=white"></a>
</p>

<p align="center">
  <img src="./Media/VOIDWORM_Master.png" width="100%" alt="VOIDWORM MASTER workspace">
</p>

<p align="center"><strong>The controls set the processing. The source determines how it reacts.</strong></p>

VOIDWORM follows the incoming signal instead of laying the same static distortion response over everything. Dynamics, transient shape, sustain, and spectral balance drive four parallel paths - MASS, FURNACE, ARC, and FEEDBACK - before they are recombined, welded, torn, tone-shaped, and contained.

## Reactors

- **MASS:** Fundamental weight, low-order harmonics, low-end pressure. Past the middle, SATURATION clips the lows much harder and squares them off, and HARMONICS lets that grit through.
- **FURNACE:** Starvation, grind, fuzz, folding, hostile midrange.
- **ARC:** Source-derived metallic/electrical intermodulation.
- **FEEDBACK:** Short bounded nonlinear recursion and unstable texture. Past the middle, RETURN wakes it up on short notes too, drives it harder and brings it forward.

At their default middle position the character controls sound exactly as before; the extra bite lives in the upper half.

**SURGE** and **SAW** are two stages after the reactor blend, side by side with WELD on the MASTER page. SURGE escalates thresholds, sag, density and compression; SAW bends the signal through a saw, square, or triangle transfer shaped by the source's own level. Each has an icon to click, a lamp that lights while it is on, and its own amount. Right-click or scroll SAW's icon to change the shape.

<p align="center">
  <img src="./Media/VOIDWORM_Reactor.png" width="100%" alt="VOIDWORM REACTOR workspace">
</p>

## Presets & interface

**49 factory presets across 11 families, plus persistent user presets.**

`INIT · IMPACT · GRIND · MASS · FURNACE · ARC · FEEDBACK · TEAR · WELDED · COLLAPSE · EXTREME`

Void Hammer, Core Breach, Iron Maw, Machine Wound, and Steel Teeth are starting points for different kinds of impact, pressure, abrasion, and failure.

<p align="center">
  <img src="./Media/VOIDWORM_Preset_Matrix.png" width="100%" alt="VOIDWORM preset family matrix">
</p>

Factory and user presets share one browser, matrix, and real-time search system. The interface also provides scalable workspaces, independent meter preferences, a compact input gate, and twelve faceplates.

<details>
<summary><strong>More interface views</strong></summary>

<p align="center">
  <img src="./Media/VOIDWORM_Themes.png" width="92%" alt="VOIDWORM faceplate theme browser">
</p>

<p align="center"><sub>Twelve faceplates, selected from the dedicated appearance panel.</sub></p>

<p align="center">
  <img src="./Media/VOIDWORM_Save_Preset.png" width="92%" alt="VOIDWORM Save User Preset dialog">
</p>

<p align="center"><sub>Name and store custom sounds directly from the preset browser.</sub></p>

</details>

## Download

### [Windows installer](https://github.com/lew0nn/voidworm/releases/download/v1.2.1/VOIDWORM-1.2.1-Windows-x64-Setup.exe)

Installs the VST3 plug-in, the Standalone application, or both.

### [MSI installer](https://github.com/lew0nn/voidworm/releases/download/v1.2.1/VOIDWORM-1.2.1-Windows-x64.msi)

Installs both the VST3 plug-in and Standalone application through Windows Installer.

### [VST3](https://github.com/lew0nn/voidworm/releases/download/v1.2.1/VOIDWORM-1.2.1-Windows-x64-VST3.zip)

The complete `VOIDWORM.vst3` bundle for Windows x64 hosts.

### [Standalone](https://github.com/lew0nn/voidworm/releases/download/v1.2.1/VOIDWORM-1.2.1-Windows-x64-Standalone.zip)

Runs VOIDWORM without a DAW and includes integrated Audio/MIDI device settings, with ASIO drivers alongside Windows Audio.

### [macOS installer](https://github.com/lew0nn/voidworm/releases/download/v1.2.1/VOIDWORM-1.2.1-macOS.dmg)

One installer for the AU, the VST3 and the standalone app; Customize lets you leave any of them out.
Universal (Apple Silicon and Intel), macOS 10.13 or later. If macOS says it can't check the installer, open System Settings,
Privacy & Security, scroll down and press Open Anyway.

## Technical details

<details>
<summary><strong>Controls & signal path</strong></summary>

INPUT (-24 to +12 dB) sets the level into the whole plugin, dry path included; the input meter shows the level after it. The input gate is stereo-linked, enabled by default, and positioned after INPUT and before dry capture, DRIVE, source analysis, and the reactor engine. BREACH cross-contaminates reactor paths; TEAR introduces post-reactor micro-fragment damage; ROT and OVERLOAD control nonlinear severity; SURGE escalates the engine dynamically, by as much as its amount sets.

Each reactor has independent amount, on/off, Solo, high-pass and low-pass boundaries, two focus bands, and path-specific character controls. WELD is the artistic nonlinear stage after recombination. SAW follows the dry/wet mix and runs at about 400 kHz internally whatever the oversampling factor, so its shapes stay clean; its latency is constant and reported whether it is on or off. LOW, MID, HIGH, RANGE, and OUTPUT shape the master signal before the dedicated final limiter.

MIX uses a latency-aligned dry path and a straight crossfade with an even taper: half the knob is half the change, with no loudness bump in the middle. Sessions and presets saved before 1.2.0 convert on load and keep their exact dry/wet balance. Oversampling supports 1X, 2X, 4X, and 8X with a separate HQ processing mode.

</details>

<details>
<summary><strong>CPU cost</strong></summary>

VOIDWORM runs four parallel nonlinear reactor paths, each with its own pre-EQ, at the
oversampled rate. That is inherently expensive, and the oversampling factor is by far the
largest influence on cost.

Measured on one core at 44.1 kHz, stereo, 128-sample blocks, all four reactors active,
expressed as a share of realtime for a single instance:

| Oversampling | CPU (HQ off) | CPU (HQ on) | Approx. instances per core |
| --- | --- | --- | --- |
| 1X (default) | ~4% | ~4% | ~27 |
| 2X | ~7% | ~8% | ~14 |
| 4X | ~13% | ~15% | ~8 |
| 8X | ~24% | ~28% | ~4 |

HQ mode swaps the IIR halfband filters for linear-phase FIR ones. It adds up to about a
fifth and is off by default, so it is rarely the control worth reaching for first.
Stepping the oversampling factor down one notch saves considerably more.

SAW, when switched on, adds about 7.5 points of a core at any factor: it runs its own oversampling
at about 400 kHz. Switched off it costs nothing.

The defaults are 1X with HQ off: the clips and folds are anti-aliased in themselves, so 1X is
already cleaner than older versions were at 2X. Sessions keep the factor they were saved with.
Presets deliberately preserve whatever factor you have selected rather than overriding it, so
raising or lowering it is a global choice that survives preset changes.

</details>

<details>
<summary><strong>Presets, themes & state</strong></summary>

User presets support Save, Load, Overwrite, Rename, Delete, and Search. They are stored as versioned `.voidwormpreset` files under the user's application-data directory, and include SAW, SURGE's amount and INPUT; presets saved before 1.2.0 load with SAW off, SURGE at full amount and INPUT at 0 dB. Factory presets switch SAW off.

The twelve faceplates are UV STEEL, HELLFORGE STEEL, KRYPT CYAN, XENO ACID, VOID AMBER, TOXIC BRASS, PLASMA BLUE, NUCLEAR LIME, BLOOD COPPER, ASHEN GOLD, GLACIER TEAL, and RUPTURE RED. UV STEEL is the default.

Host state uses stable parameter IDs. Reactor Solo is a transient runtime control and is not restored as persistent session state.

</details>

<details>
<summary><strong>Manual installation</strong></summary>

### VST3

Extract the VST3 package and copy the complete `VOIDWORM.vst3` bundle to:

```text
C:\Program Files\Common Files\VST3
```

Rescan plug-ins in the host.

### Standalone

Extract the Standalone package and run `VOIDWORM.exe`. Audio/MIDI configuration is available from the Settings panel. With an audio interface, choose its ASIO driver there for the lowest latency; input and output on two different devices (for example an interface in and a USB headset out) run on two clocks and can glitch.

</details>

<details>
<summary><strong>Build from source</strong></summary>

Requirements: Windows x64, CMake 3.22+, Visual Studio 2022 with the MSVC desktop C++ toolchain, Git, and the pinned JUCE submodule.

Clone the `voidworm` branch together with its pinned submodules. From the repository root, run:

```powershell
powershell -ExecutionPolicy Bypass -File .\build-release.ps1
```

Raw distributable outputs are written to:

```text
dist/VOIDWORM.vst3
dist/VOIDWORM.exe
```

Built with C++17, JUCE 8.0.17-security, and CMake.

</details>

## License

<p align="center">
  <strong><a href="LICENSE">GNU Affero General Public License v3.0</a></strong>
</p>

<p align="center">VOIDWORM original source code and original project assets are free and open-source software.</p>

<p align="center">JUCE and all other third-party components retain their respective licences.<br>See <a href="THIRD_PARTY_NOTICES.md">Third-Party Notices</a>.</p>

<p align="center"><sub>Copyright © 2026 lewonn / LWNX DSP.</sub></p>

<p align="center"><strong>VOIDWORM 1.2.1 · LWNX DSP</strong></p>

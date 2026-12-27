![ModiLab QA PS3](images/en/cover.png)

# ModiLab QA PS3 · 1.0.0-beta.1

[English](README.md) · [Polski](README.pl.md) · [Feature gallery](GALLERY.md) · [Release notes](RELEASE.md)

ModiLab QA PS3 is a diagnostic application developed for our repair workshop and tested on real PlayStation 3 consoles. It helps technicians and enthusiasts identify which hardware section to investigate and compare the console before and after repair.

**Free first public beta.** This repository provides downloads, documentation and known issues; the application source code is private. ModiLab QA PS3 is a separate application, not a custom firmware or an official Sony service tool. The gallery contains illustrative renders prepared to demonstrate the interface, with example readings rather than live hardware test results.

## Three key diagnostic features

- **Frankenstein Mod:** compare the detected 40 nm or 65 nm RSX variant with the original factory configuration. Useful when checking a console that may have had an RSX replacement.
- **Max Load NEC/TOKIN:** a demanding CELL and RSX stress test developed to reproduce instability related to the NEC/TOKIN power section. If a console equipped with these capacitors shuts down during the test, start by checking that section.
- **DualShock 3:** identify the factory 3-pin or 4-pin calibration layout through USB, without opening the controller. Check whether it corresponds to the original magnetic-stick configuration; a previously repaired controller may have different sticks fitted.

| Frankenstein Mod | Max Load NEC/TOKIN | DualShock 3 |
|---|---|---|
| ![Frankenstein Mod](images/en/frank.png) | ![Max Load](images/en/max-load.png) | ![DualShock 3](images/en/sticks.png) |

## 13 diagnostic modules

| Module | What it helps you check |
|---|---|
| SYSCON history | Stored error codes, with a decoder and guidance on which area to investigate. |
| Console information | Model, motherboard, RSX, firmware, runtime, boot count and available hardware information. |
| Drive / SMART | Our SMART decoder, drive condition, and console-versus-drive runtime comparison. A separate temporary-file test checks read/write performance. |
| CELL ↔ RSX | Data transfer between the CPU and graphics subsystem. |
| Memory | XDR, RSX VRAM and local SPU memory in the tested areas. |
| Power Test | Whether the console remains stable through rapid changes in workload. |
| Controller tester | Buttons, analogue sticks, drift, pressure, motion, battery, LEDs and vibration where supported. |
| PS1 / PS2 | Graphics and backwards-compatibility checks; PS2 RDRAM testing on supported hardware. For a failure on a hardware-based PS2 configuration, start with the PS2 subsystem. |
| Flash backup | Backup of the accessible flash area on supported configurations. |
| Video and audio | HDMI mode changes, image patterns, movement, 3D geometry and left/right audio. |
| Save Reports | Save a diagnostic report to USB or the console's drive. |
| Compare Results | Compare thermal runs before and after service, including temperatures and fan duty. |
| Full Test | Seven-stage automatic check of the core diagnostic tests. |

| SYSCON | Drive / SMART |
|---|---|
| ![SYSCON history](images/en/syscon.png) | ![Drive and SMART](images/en/quick5.png) |

## Before and after a repair

Did the new thermal paste help, or is the fan simply running faster? Record a baseline and repeat the same workload under comparable conditions after the repair. Compare CELL and RSX temperatures along with fan duty, rather than judging temperature alone.

![Compare Results](images/en/pair.png)

The app offers temperature histories and workload profiles, including Max Load, as well as fan control and clock readings on compatible systems. See the [complete gallery](GALLERY.md) for all example views.

## Compatibility and beta

Tested by us on real CECHA, CECHC, CECHJ, CECHL, CECH-2004B, CECH-2504 and CECH-3000 consoles, including Japanese units, on firmware 4.93 across HEN, HEN + FrameShift, CFW Evilnat and qCFW configurations. Function availability depends on the console and environment. PS1/PS2 tests in this beta require a supported full CFW configuration with Cobra; these two tests are not supported on HEN or qCFW. RSX clock adjustment is unavailable on standard HEN without active LV1 access; it was tested on HEN + FrameShift with LV1 active.

[Download ModiLab QA PS3 – 1.0.0-beta.1 (PKG)](https://github.com/modyfikatorcasper/modilab-qa-ps3/releases/download/v1.0.0-beta.1/ModiLab-QA-PS3-1.0.0-beta.1.pkg) · [GitHub release](https://github.com/modyfikatorcasper/modilab-qa-ps3/releases/tag/v1.0.0-beta.1)

See [release notes and known issues](RELEASE.md).

## Community acknowledgements

Many members of the PS3 community contributed knowledge and tools to the scene over the years. We acknowledge **Kafuu, Zaxo, aldostools (webMAN MOD), deank, Sage (FrameShift), Joonie, the PS3HEN team, aomsin2526, Evilnat, mohasi, Calyps0man**, and all the developers, researchers, testers and repair technicians who have kept the PS3 scene alive. Thank you to Lewy and everyone on our team, and to everyone who shared advice, ideas or encouragement along the way.

Special thanks to the **Modibox service team** for the test hardware and workshop facilities.

## Feedback and support

Found a bug or an unexpected result? Please share your experience on our [Zmodyfikowani Discord community](https://discord.gg/9Y6akmdsM) or open an issue in [GitHub Issues](https://github.com/modyfikatorcasper/modilab-qa-ps3/issues). Include your console model, firmware, app version and the test result so we can investigate. Hide serial numbers and personal information before posting.

Include steps to reproduce the issue; do not attach flash dumps or private identifiers.

**Modyfikator & the team**

![ModiLab QA PS3](images/en/cover.png)

# ModiLab QA PS3 · 1.0.0-beta.1

[English](README.md) · [Polski](README.pl.md) · [Feature gallery](GALLERY.md) · [Release notes](RELEASE.md)

We built ModiLab QA PS3 for our own repair bench. After months of development and testing on real consoles, we want to share it with repair technicians and enthusiasts. The goal is simple: find the area worth checking first, save time during diagnosis, and compare the console before and after service.

**Free first public beta.** The gallery contains PC renders of the interface with example readings, not live test results.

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

Tested by Modibox on real CECHA, CECHC, CECHJ, CECHL, CECH-2004B, CECH-2504 and CECH-3000 consoles, including Japanese units, on firmware 4.93 across HEN, HEN + FrameShift, CFW Evilnat and qCFW configurations. Function availability depends on the console and environment. PS1/PS2 tests have separate requirements.

See [release notes and known issues](RELEASE.md). The release package is listed under Releases once published.

Thank you to everyone who has supported our work. We hope this helps other repair technicians and hobbyists.

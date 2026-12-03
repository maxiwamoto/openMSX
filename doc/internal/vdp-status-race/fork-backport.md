# Backport to the custom openMSX 22 fork

Based on the installed 2026.10.28 source fc3038445aebcb786095c1ef53527c70705ace45.
Cherry-picked upstream PR #2279 measurement and implementation commits:
ffc78952e6b2e09aad4fef1e3880c85d4d6797b9 and
0dd5c7afe54c381033a35816c1f99287525061b1.

The custom Makoto/YM2608, V9968, FlashROM persistence, media reload,
development restore and mouse-capture implementations are retained.
Only the VDP flag loss model and its state are changed.

Two fork adaptations are required:

* Multiply the measured 21.48 MHz windows by CLK_MUL when constructing a
  VDPClock duration. This fork uses a four-times internal VDP clock for V9968.
* Use VDP savestate version 16 for the four new timestamps. Version 15 is
  already used by this fork's V9968 state and must remain loadable without
  the new fields. The V9968 version-15 loader is unchanged.

The focused Windows workflow builds a candidate without publishing a release.
Game acceptance must include current and old latch-polling Dizzy builds on
MSX2+ and turbo R, with no simulated lost flag injected into either run.
Physical hardware testing remains separate from emulator verification.

## Validation on 2026-12-03

Windows x64 Release (MSVC v143), source
4fc03b1b75de2c742e65960b83b40ef68063cbdf, executable SHA256
66b38645ed0aa2aa177841aa52cdba48e651019abff49775390923306e537bbb.
Build: https://github.com/maxiwamoto/openMSX/actions/runs/47127740976

The original latch-polling Dizzy interrupt was rebuilt into an isolated control
ROM. With identical inputs and no injected flags, the previous emulator ran
1,000 publications on both machines without noticing a stall. This backport
reproduced a 67.653 ms line-handler stall on Sanyo MSX2+ (128 KiB RAM), and
66.970 ms on turbo R FS-A1ST (256 KiB). Both occurred after the first gameplay
publication. This control is a reconstruction, not the exact hardware-tested
old cartridge. The maintained game ROM remains unchanged.

The corrected game's non-clearing FH level polling passed on both machines:

* 1,000 gameplay publications with MoonSound and 180 without it.
* 1,500-tick raster/music route, 6,118 sky colour commits per machine, none
  during active pixels; exact HUD/ground pixels and no missed publications.
* Full forest route with all five spiders, exact music and no missed frames.
* 16 ESC fade transitions (112 palette steps), exact restoration and music.

Ten local feature suites passed: ROM replacement, ROM reload, media reload,
hard reset, V9968 integration including old v15 state loading, Makoto basic,
Makoto integration, native-stream pitch/state/rewind, Makoto state layout and
sprite status timing. The complete five-suite Flash CI command also passed
locally using this exact executable, including 29 persistence sessions,
device geometry, retry/recovery/replay and development restore.

The GitHub job built successfully but its Flash lifecycle test timed out in
its file-based command channel. The complete identical suite passed locally
without relaxed timeouts or omitted cases. This is recorded rather than
claiming a green CI run. No mouse-routing code changed; a new interactive
mouse-driver run was not performed. Physical hardware retesting is separate.

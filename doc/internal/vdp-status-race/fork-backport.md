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

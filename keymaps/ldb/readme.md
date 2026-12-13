# ldb keymap

Layers:

- `_BASE` — 104-key ANSI. The FN key is at the Menu position, bottom row next to RCtrl.
- `_FN` — hold FN: media keys and F13–F18, dynamic-macro keys, `QK_LOCK` on Caps, meme macros on A/S/F/G/J/Y/I/M, `RSTGPU` on LGUI, `TOGG_RA` on RAlt, `NK_TOGG` on RCtrl.
- `_CT` — hold FN+Space: `EE_CLR` on E, `QK_BOOT` on R, `QK_RBT` on B, SOCD on/off on S/X, typed diagnostics on Q, `PDF(_OSX)` on LGUI.
- `_OSX` / `_XFN` — persistent macOS default layer (Space opens `_XFN`); `PDF(_BASE)` on LGUI returns to PC mode.

Diagnostics (`FN+Space+Q`) type firmware version, build date, layer/default-layer/modifier state, LED and config flags (NKRO, RAlt swap, Caps swap, SOCD), uptime, the capsense calibration thresholds, and the raw matrix rows.

Bootloader: hold FN+Space, tap R (or short the PROG pins).

# Kernel patch attempt: ALC287 DAC volume on Lenovo Yoga Slim 7 14AKP10

## Why this was attempted

The ALC287 DAC amplifier at HDA node 0x02 ignores volume changes. The "Front
Playback Volume" ALSA control updates its reported value, but the actual hardware
output level stays fixed. On Windows, the Realtek driver initializes vendor-specific
COEF (coefficient) registers at node 0x20 during boot. Without those writes, the
Linux generic HDA driver leaves the codec in a state where the DAC amplifier gain
stage is bypassed.

## What was tried

### COEF register extraction from Windows driver

The 62 MB `RTAIODAT.DAT` file from the Windows driver partition was analyzed.
It contains encrypted/compressed verb tables — the data could not be decoded.

### Individual COEF writes

Five candidate COEF registers were tested via `hda-verb`, based on documented
behavior for related Realtek codecs (ALC256/285 family) and known ALC287 quirk
patterns in the kernel source:

| COEF | Value tested | Purpose |
|---|---|---|
| 0x10 | 0x0020 | DAC configuration |
| 0x36 | 0x3717, 0x5717 | Internal routing / amplifier enable |
| 0x45 | 0xc089 | Class-D amplifier power stages |
| 0x4a | 0x007f | Speaker output volume |
| 0x67 | 0xc002 | Amplifier power / volume enable |

None of these enabled the DAC hardware volume control. After each write, the
"Front Playback Volume" mixer still had no effect on actual output level.

### DKMS kernel patch

A quirk entry was added to `sound/hda/codecs/realtek/alc269.c` mapping
subsystem **17AA391A** to a fixup function that calls `snd_hda_override_wcaps()`
to strip the `AC_WCAP_OUT_AMP` flag from node 0x02. The intent was to prevent
ALSA from creating the hardware volume control, forcing PipeWire to use
software volume natively.

**The patch compiles and the module loads**, but it does **not** remove the
volume control.

### Why the wcaps override didn't work

`snd_hda_override_wcaps()` modifies the kernel's internal cache of widget
capabilities. However, the ALSA mixer control "Front Playback Volume" is
created from the amplifier parameters (`AC_PAR_AMP_OUT_CAP`), which are
read directly from hardware each time — they are not affected by the
cached wcaps value.

A fix that truly prevents the hardware volume control from being created
would require modifying `snd_hda_gen_build_controls()` in the HDA codec
core, which is a much deeper kernel change.

## Working solution

See [`README.md`](README.md) for the cross-distribution fix — no kernel patching required.


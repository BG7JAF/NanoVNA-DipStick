# F V2 Rev.C: missing dynamic AGC (PC1/PC2) and high-band (3 GHz) readings are wrong

Tested on a NanoVNA-F V2 **Rev.C**, `fv2-018` (V0.18), `make -C NANOVNA_F_V2 REVC=1`.

## Observed problems

* 3 GHz / 1.5 GHz measurements are unreliable. During bring-up on my unit with stock 72 MHz / 12 kHz / 300 kS/s timing:
  * 700 MHz and 1.5 GHz spans were ~700 counts at gain 0;
  * 3 GHz span was only **~90 counts** at gain 0;
  * with a short on PORT 1, 3 GHz uncalibrated S11 was **~2.893 @ 105 deg** (magnitude > 1 is impossible for a short) and 1.5 GHz short read ~0.16, both with the gain fixed at the lowest level.
* Manually stepping the receive gain to g1 raised the spans to ~1360 counts (700 MHz / 1.5 GHz) and ~171 counts (3 GHz), but the 3 GHz reading was still wrong.

## What the stock firmware does

From `update.bin` disassembly and live captures:

* The stock sampling ISR (`0x0801b2f8`, helper `0x08011de8`) adjusts the receive gain **PC1/PC2 (4 levels: g0..g3)** based on the ADC sample span during the measurement (up/down at thresholds), rather than only switching by frequency band.
* The stock firmware has a per-gain calibration table at `0x20006E54` (4 floats: 1.0 / 0.5332 / 0.3391 / 0.0994, about 0 / -5.5 / -9.4 / -20.1 dB). The receiver paths are measured/accumulated with the gain compensated, and REF/DUT are measured in the same gain state.
* `0x08011d10` has a **2.5 GHz boundary**: above 2.5 GHz it uses `PA7=0, PB1=1` and defaults to gain level 2 (PC1=1, PC2=0), with the other bands defaulting lower.
* Gain pins: PC1 = high bit, PC2 = low bit.

The V0.18 Rev.C port only sets PC1/PC2 statically per frequency in `sw_source()` and has no dynamic gain adjustment and no per-level gain correction.

## Suggested direction

* Port the stock 4-level gain handling into the Rev.C sampling path: adjust PC1/PC2 from the measured span (with the stock gain table), and keep REF and DUT in the same gain state so ratios stay valid.
* Check the >2.5 GHz branch/default gain (`0x08011d10`) and the bridge/switch state at 3 GHz against the stock firmware; the `|S11| > 1` short reading suggests the reference/test path gain or switch state is still not matched there.
* It would be useful to compare uncalibrated readings with stock (serial `cal off`) at 1.5 GHz and 3 GHz on the same unit.

I am not opening a PR, just reporting what I found and where the stock firmware differs.

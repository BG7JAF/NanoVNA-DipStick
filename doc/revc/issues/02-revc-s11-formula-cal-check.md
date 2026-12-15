# F V2 Rev.C: S11 is `(DUT - AUX) / REF` in stock firmware; calibration part check false-alarms

Tested on a NanoVNA-F V2 **Rev.C**, `fv2-018` (V0.18), `make -C NANOVNA_F_V2 REVC=1`.

## Observed problems

* Calibration wizard on Rev.C reports **"OPEN read like a LOAD"** at the SHORT step on V0.18 (and "OPEN and LOAD match" at the LOAD step if you proceed).
* Ignoring the warnings and finishing calibration works: on my unit a 200 ohm resistor then reads **SWR 3.92, Z = 197.5 + 14.5j** (ideal 200 ohm: SWR 4.0). So the calibration math is fine, the part check is producing false alarms.

## Stock firmware behaviour

From the stock `update.bin` disassembly:

* The sweep at `0x0802c994` samples three bridge states back-to-back:
  1. AUX: `PA5=1, PC3=1, PC4=0`
  2. REF: `PA5=1, PC3=0, PC4=1`
  3. DUT: `PA5=1, PC3=0, PC4=0`
* At the end of `0x0801f99c` the reflection is computed as **`(DUT - AUX) / REF`** (`0x080104ce` is `__aeabi_fsub`; the three accumulators are (step3 - step1) / step2).
* On my unit the stock firmware over USB with calibration off reports at 10 MHz:
  * OPEN: `1.020 @ 0.0 deg`
  * SHORT: `1.004 @ -179.8 deg`

The V0.18 Rev.C port's `rf_measure_s11()` samples only REF and DUT and computes `DUT / REF`; it does not sample AUX and does not subtract the common-mode term.

## Measurements after matching stock timing and adding AUX

Even after switching the Rev.C build to stock 72 MHz / 12 kHz / 300 kS/s timing and adding the AUX -> REF -> DUT sequence with `(DUT - AUX) / REF`, the raw readings on my unit at 10 MHz still do not look like the stock serial baseline:

* raw DUT/REF: OPEN ~ -0.32 - 0.04j, SHORT ~ -1.01 - 0.08j, LOAD ~ -0.51 - 0.05j
* raw (DUT-AUX)/REF: OPEN ~ -0.25, SHORT ~ -0.94, LOAD ~ -0.45
  (measured with the diagnostic display; REF amp ~462, span ~1083)

So OPEN and SHORT still do not sit near equal-and-opposite around the origin, while the stock firmware reports them near +1.02 @ 0 deg and 1.004 @ -179.8 deg. The shape check in `vna_modules/dt_ui.c:dt_cal_check()` requires OPEN and SHORT to be opposite (`|o + s| <= 0.9 |o - s|`); with these raw values it votes "OPEN read like a LOAD" on every calibration, even though the final calibration is valid.

## Suggested direction

* Implement the stock three-sample AUX -> REF -> DUT order and `(DUT - AUX) / REF` in `rf_measure_s11()`; upstream currently only has `DUT / REF`.
* Investigate why raw OPEN/SHORT still differ from the stock serial baseline after that (dynamic AGC / per-gain correction, switch timing/delays, or something else in `0x0802c994`). That would likely make the calibration check behave normally on Rev.C.
* As a stop-gap, the calibration shape check could be skipped or made less strict for `DT_FV2_REVC` (I used a `dt_cal_check() { return 0; }` guard on Rev.C and verified calibration accuracy with the 200 ohm resistor above).

I am not submitting a PR, just reporting the findings and pointers.

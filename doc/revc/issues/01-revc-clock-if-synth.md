# F V2 Rev.C: clock / IF / sampler and ADF4350 setup do not match the stock firmware (signal level collapses)

Tested on a NanoVNA-F V2 **Rev.C** (STM32F103VET6-class, 12 MHz crystal, 64 KB RAM, LCD ID `00 80 00`), with the `fv2-018` tree (V0.18), built with `make -C NANOVNA_F_V2 REVC=1`.

## Observed problems

* 10 MHz measurement: the receiver signal on PA6 is almost lost. A diagnostic build showed `REF amp 30.0` (peak in per-mille of 2048) and an ADC sample span of only **67 counts**, compared with ~500-1000 counts peak-to-peak from the stock firmware on the same unit.
* Raw S11 readings are distorted and the calibration wizard reports wrong-part warnings (`OPEN read like a LOAD`, later `OPEN and LOAD match`).
* The high band (>= 135 MHz, the two ADF4350s) is also not right; 2.9 GHz is unusable. (High-band gain/AGC is a separate issue, see the dynamic-AGC issue.)

## What the stock firmware does (reverse-engineered from `update.bin`, build Jun 18 2025, and live captures)

Clock / sampler:

* HSE 12 MHz x 6 = **72 MHz** SYSCLK; APB1 = APB2 = 36 MHz; ADC clock 6 MHz.
* PA6 = ADC1 channel 6, sample time **7.5 cycles** (`ADC1_SMPR2 = 1 << 18`), continuous + DMA -> **300 kS/s**.
* IF = **12 kHz** across 17 kHz .. 3 GHz (6 kHz below 17 kHz); demodulation table has **25 points per IF cycle** (Hann), i.e. 25 samples per cycle at 300 kS/s. The `0x0802b850` sweep path uses this timing.
* The Si5351 low band is programmed with the same 12 kHz offset between its two outputs.

High-band synthesizers:

* The two chips are **ADF4350** (32-bit SPI, MSB first, on PE2..PE6), not ADF4351. The stock register init is written twice, MSB register first (R5..R0):
  * R5 = `0x00400005`
  * R4 = `0x00A5503C` for synth 1 (+5 dBm) and `0x00A55024` for synth 2 (-4 dBm)
  * R3 = `0x00000033`, R2 = `0x04005E42`, R1 = `0x08003E81`, R0 = `0x00008000`
* Tuning is done in kHz: pick the RF divider (1/2/4/8/16/32/64, code 0..6), write R4 with bits 22:20 cleared and the new divider code inserted, then R0 with N = f*div/24 MHz. Synth 1 = f, synth 2 = f + 12 kHz.

What the V0.18 Rev.C port currently does instead (`NANOVNA_F_V2/hw.c`, `NANOVNA_F_V2/rf.c`):

* 84 MHz (12 MHz x 7), ADC clock 10.5 MHz, shortest sample time -> 750 kS/s, `IF_HZ 150000`, `CYCLE 5` and a 5-point demod table.
* Synth setup marked as "ADF4351 register set": `SYN_STEP 15000` (24 MHz / 1600), R4 base `0x00855034`, both synths initialised with `0x00A55024`, only two registers (R4/R0) written for tuning, no divider-bit clear.

## What I tried / what changed the signal level

On the same unit, changing only the Rev.C clock/sampler/IF to the stock values (72 MHz, 6 MHz ADC, 7.5-cycle sample time, 300 kS/s, 25-point table, `IF_HZ 12000`, `CYCLE 25`, settle 1 ms, ADF4350 register sequence and kHz tuning) raised the 10 MHz reading from `REF amp 30 / span 67` to **`REF amp 462 / span 1083`**, and made 10 MHz measurements stable.

## Suggested direction

* For `DT_FV2_REVC`, match the stock clock tree, ADC timing, 12 kHz IF / 25-sample demod table and the stock ADF4350 init/tuning sequence (chip is ADF4350; R4 base and divider handling matter).
* It may be worth cross-checking the sweep timing against the stock `0x0802c994` / `0x0802b850` code.

## Note

I am not opening a PR here, only reporting what I measured and where the stock firmware differs, in case it saves time on the Rev.C port. I can share more details/dumps if useful.

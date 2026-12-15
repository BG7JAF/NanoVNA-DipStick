# F V2 Rev.C: small GPIO/peripheral init differences vs stock firmware

Tested on a NanoVNA-F V2 **Rev.C**, `fv2-018` (V0.18), `make -C NANOVNA_F_V2 REVC=1`. These are minor compared to the timing/S11/AGC issues, but worth aligning for parity.

## Differences found against the stock firmware (live GPIO snapshot + disassembly)

* **PB7 level**: stock idle `GPIOB = 0x1341` -> `PB7 = 0`, `PB12 = 1`. The V0.18 `rf_init()` sets `PB7` high (`PIN_HI(GPIOB, 7)`). I changed it to low; it did not change the calibration warnings on my unit.
* **SPI2 device pins**: stock also initialises `PB12` (high), `PA9` (pulsed low then high as a reset), `PD12` (input), `PB13`/`PB15` (outputs low), `PB14` (input). At boot the stock firmware writes `00 00 11 00 00 14 01 40` on SPI2 and reads 33 bytes back (`0x0801a154` / `0x0801a1e0` / `0x08011e64`); it looks like an external memory/ID chip rather than part of the RF path. The V0.18 Rev.C port leaves these pins untouched. Adding the init also did not change the RF/calibration behaviour on my unit.
* **PA8**: stock drives PA8 high only while sweeping (`PA8=0` idle), whereas the port holds it high continuously.
* **PA10**: stock drives the backlight with TIM1_CH3 PWM; the port uses a simple GPIO on/off.
* **PD13**: stock pulses the LCD reset at start-up; the port relies on the bootloader having done it (intentional on this board?).
* **PB6**: stock uses it as the touch controller PENIRQ (EXTI); the port polls touch and leaves it unused.

## Suggested direction

* Align PB7/PB12/PA9/PD12/PB13-PB15 init with stock (cheap and avoids leaving an external chip in an undefined state), even if it is not the root cause of the measurement issues.
* PA8 / backlight PWM / touch IRQ can be separate follow-ups.

Not submitting a PR; just listing the differences I found while comparing against the stock firmware.

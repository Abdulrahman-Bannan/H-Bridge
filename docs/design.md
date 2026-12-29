[العربية](design.ar.md) · **English**

# Rev G design notebook

[Project overview](../README.md)

All figures below are nominal calculations or design choices. Bench results will go in the [test log](bring-up.md).

## Power path

For positive applied voltage, Q2 and Q4 conduct. Current flows from DC_BUS through Q2, VS1, the ACS712, OUT_A, the load, VS2 and Q4 to the shunt. Q5 and Q3 apply the opposite polarity. Inductive current can continue after a command changes. Never command Q2 with Q3 or Q5 with Q4 simultaneously.

| Position | Rev G | Gate | Series resistor | Gate return | Clamp |
| --- | --- | --- | --- | --- | --- |
| A high | Q2 | AH | R21 | R23 | D8 |
| A low | Q3 | AL | R22 | R24 | D9 |
| B high | Q5 | BH | R26 | R30 | D10 |
| B low | Q4 | BL | R28 | R29 | D11 |

The IRFB4110 was chosen for low conduction loss at the cost of gate charge. A pair with an assumed hot resistance of 7 mΩ per device dissipates 2 × 5² × 0.007 = 0.35 W during continuous conduction. Switching and diode losses must be added.

Each gate has 15 Ω in series, 10 kΩ to its own source and a 15 V Zener. For a 12 V drive, 5 V Miller plateau and an assumed 5 Ω of other series resistance, the plateau current is about 0.35 A. Moving 43 nC takes about 123 ns. This estimate cannot set dead time by itself.

## Driver supply and duty-cycle limit

U11 boosts J1's 5 V supply through L2 (22 µH) and D14. With a nominal 0.6 V feedback reference, R39 and R40 predict 0.6 × (1 + 100/4.7) ≈ 13.37 V. The net name 12V_DRV is approximate. Measure it under load and check component voltage ratings.

D12/D13 (UF4004), R37/R38 (2.2 Ω) and C38/C39 (1 µF) form the bootstrap paths. Each high-side supply floats with its switch node. A 1 µF capacitor loses 0.1 V per 100 nC removed. Include driver bias, leakage and the 10 kΩ gate return when estimating maximum on-time. At 12 V the return alone draws 1.2 mA, equivalent to 1.2 V/ms on an ideal 1 µF capacitor.

A charge pump was explored in LTspice. Rev G uses periodic bootstrap refresh to reduce complexity. Check VB−VS on both legs over the full intended PWM range. The original 50 kHz target remains unverified.

## Why two current measurements?

- **Load:** U1 is an ACS712-20A. For current from A to B the conductor runs from IP− to IP+. With 5 V supply and nominal sensitivity, expect about 2.5 V at zero, 2 V at +5 A and 3 V at −5 A. Calibrate offset and gain. C7 (1 nF) filters the sensor output.
- **Bridge return:** R25 and R27 in parallel give 50 mΩ. At 5 A through the pair, expect 250 mV and 0.625 W per resistor. At 10 A each would dissipate 2.5 W, above its intended 2 W rating. The top of the adjustment range is not a continuous rating.
- **Blind spots:** Current can circulate in the load with little shunt current. A same-leg fault may bypass the load sensor. A negative shunt voltage also needs checking against comparator input limits.

## Fault sequence

U2 supplies a nominal 2.495 V reference. R31, RV2, R32 and R33 total 12.47 kΩ. The wiper spans roughly 294–494 mV, corresponding to 5.88–9.88 A of positive shunt current. The proposed 7 A setting is 350 mV at U8 pin 3.

R35 and C28 give 470 Ω × 1 nF = 0.47 µs. A 500 mV step from zero reaches 350 mV after about 0.57 µs. Comparator, latch, driver and MOSFET delays add to that time.

The second comparator monitors the driver rail. With R43 + R52 = 36.3 kΩ, R44 = 10 kΩ and R47 = 330 kΩ, the ideal rising and falling thresholds are about 11.83 V and 11.28 V for 0/5 V feedback. The comparators share FAULT_N, so check interaction during simultaneous faults.

A low FAULT_N sets FAULT_Q. U7 inverts the latched state to turn Q1 off, allowing R42 to pull SHUTDOWN high on both drivers. Verify that clearing a fault alone cannot restart switching. Characterize reset behavior with RESET_IN held as well as pulsed.

## Energy and transients

C23 and C24 provide 940 µF nominal bulk capacitance. At 48 V they store about 1.08 J. Returning 0.2 J to this capacitance alone would raise it to about 52.2 V. C25 (100 nF, 100 V) and C26 (1 µF) provide local bypassing. Check the actual DC ratings of C23, C24 and C26 before assembly.

D1 (1.5KE62A) is marked DNP in Rev G. Review the voltage margin, polarity and clamping behavior before fitting it or raising the bus voltage. A transient suppressor cannot absorb sustained motor braking energy. Leave R48–R51 and C42–C45 unpopulated until ringing is measured.

## Footprint changes for local sourcing

| Positions | Rev G choice | Check before soldering |
| --- | --- | --- |
| D12, D13 | Vertical UF4004 in DO-41, 2.54 mm pitch | Banded cathode at pad 1, connected to VB1 or VB2. D14 remains an SMC SS34. |
| C7, C28 | 1 nF ceramic, 2.50 mm pitch | Check both lead spacing and the 5 × 2.5 mm body envelope. |
| C25 | 100 nF ceramic, 100 V, 5 mm pitch | Allow 7 × 2.5 mm for the body and keep leads short. |

SS110 and small surface-mount capacitors were difficult to source locally. The new footprints allow leaded parts while retaining the board outline. The 1206 marking alone cannot establish the voltage rating of a capacitor. Verify the remaining seven 100 nF surface-mount parts and both 22 µF boost capacitors against their part numbers.

## Component references

[UF4004](https://www.vishay.com/docs/88755/uf4001.pdf) · [IRFB4110](https://www.infineon.com/assets/row/public/documents/24/49/infineon-irfb4110-datasheet-en.pdf) · [ACS712](https://www.allegromicro.com/-/media/files/datasheets/acs712-datasheet.pdf) · [LM393](https://www.ti.com/lit/ds/symlink/lm393.pdf) · [TL431](https://www.ti.com/lit/ds/symlink/tl431.pdf) · [1.5KE](https://www.st.com/resource/en/datasheet/1-5ke.pdf)

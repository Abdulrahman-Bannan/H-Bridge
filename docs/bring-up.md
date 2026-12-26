[العربية](bring-up.ar.md) · **English**

# Rev D fabrication and bring-up log

[Overview](../README.md) · [Design calculations](design.md) · [Hardware files](../hardware/H-Bridge-RevD.zip)

## December 2026 · Bare board

The prototype was made at home using two-sided toner transfer and manual drilling. Aligning the drill template and toner images proved difficult. The revision enlarges many copper lands to tolerate hand drilling. A photo and dimensional inspection of the finished board are pending.

| CAD check | Rev D |
| --- | --- |
| Outline | 122 × 78 mm |
| Copper layers / vias | 2 / 0 |
| Minimum routed width | 0.50 mm |
| General clearance / power class clearance | 0.40 mm / 0.60 mm |
| Component holes | 139 including optional positions |
| Drilling | 105 at 1 mm, 34 larger |
| Minimum through-hole land width | 1.90 mm |
| KiCad DRC report | 0 violations, 0 unconnected pads |

These figures describe the CAD files. Inspect the etched copper independently. The minimum routed width does not specify the current capacity of the power path.

## Assembly checklist

- [ ] Use Rev D templates together. Confirm scale on both axes. C5 and C29 lead spacing changed since Rev C.
- [ ] Inspect drill breakout, burrs, broken traces and bridges, especially the two tracks under C36.
- [ ] Use Drilling.csv and page 6 of the assembly guide. Holes are unplated. The routing calls for 29 leads soldered on both sides and 35 with front-side connections, including optional pads.
- [ ] Test continuity from remote copper points across each required layer transition. Touching only the component lead can conceal an open joint.
- [ ] Confirm the ground tie at NT1 and inspect for accidental copper bypassing R25/R27.
- [ ] Check MOSFET drain-tab insulation if sharing a heatsink. Verify capacitor and diode polarity. Resolve D1 before increasing bus voltage.
- [ ] Leave all four RC snubber positions open for initial characterization.

## Measurement plan

| Stage | Record | Status |
| --- | --- | --- |
| Unpowered | Continuity, shorts, polarity, mounting isolation | Pending |
| Bus disconnected | Current-limited 5 V input, driver rail, reference, idle fault state | Pending |
| Protection | Simulated sense signal, trip threshold, undervoltage sweep, latch and reset | Pending |
| External control | Four commands, startup behavior, gate waveforms and dead time | Pending |
| Low-energy switching | Current-limited low bus, resistive load, VB−VS droop, VGS and VDS peaks | Pending |
| Load characterization | Sensor calibration, ripple, switching loss and temperature rise | Pending |

Keep the power bus disconnected until shutdown and drive behavior are verified. Test the fault path with a controlled sense signal rather than a deliberate short. Use a suitably rated differential probe for floating measurements. Never attach a grounded scope clip to a switch node.

For each run, save the board revision, supply limits, load, PWM frequency, duty cycle, dead time, probe reference, ambient temperature and scope captures. Record unexpected behavior before changing any parts.

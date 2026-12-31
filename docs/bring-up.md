[العربية](bring-up.ar.md) · **English**

# Revision history and bench plan

[Overview](../README.md) · [Design calculations](design.md) · [Current KiCad project](../hardware/H-Bridge-RevG)

## What changed

| Revision | Change | Evidence |
| --- | --- | --- |
| **G** | Moved C25 to a 5 mm through-hole footprint for a 100 nF, 100 V ceramic. Adjusted D1 placement and nearby routes. | Current CAD release. A prototype with local layout changes has been fabricated. Measurements are pending. |
| F | Moved the two 1 nF filter capacitors C7 and C28 to 2.5 mm through-hole footprints. | Design iteration |
| E | Replaced the two SS110 bootstrap diodes with vertical UF4004 parts and synchronized the schematic and PCB. | Design iteration |
| [D](https://github.com/Abdulrahman-Bannan/H-Bridge/tree/88f18e30b6a5d6cd0c4c565d77871f685666a979) | Made a bare board with two-sided toner transfer and manual drilling. Paper and toner templates were hard to align, so the design used wider copper lands. | Fabricated bare copper only |

The old copper and drill templates belong to Rev D. Generate both sides and the drill pattern from the same Rev G board. Check scale on both axes before transfer.

<a id="prototype"></a>

## Prototype before soldering

[Front photograph](pcb-front.jpg) · [Back photograph](pcb-back.jpg)

The prototype uses the through-hole C25 footprint introduced in Rev G. The print artwork retained the older `REV D` legend. Comparing the artwork with the published Rev G PCB shows shifts in C25 and R48 and changes to a few traces. The 149 component hole centers line up between the two digital copper patterns. Physical alignment, continuity and isolation still need inspection.

The main challenge was keeping the two toner patterns aligned during transfer and centering the drill on each copper pad. Before fitting parts, inspect the copper ring around each hole on both sides. A hole that looks centered on one side can cut into the pad on the other.

## Before assembly

The [drill table](../hardware/H-Bridge-RevG/RevG-Pad-Drill.csv) covers 149 component holes, including the optional positions. Of these, 111 are 1 mm and 38 are larger. The four mechanical mounting holes are separate. The smallest copper land is 1.90 mm across, including the hole. General and power clearances are 0.40 and 0.60 mm.

**Hand-drilled holes have no plated barrel.** Use the [per-pin track map](../hardware/RevG-Track-Sides.csv) to plan access before seating a part. F means front, B means back. The map counts routed tracks only. Inspect copper pours separately, particularly on GND.

| Track sides | Pins | Examples |
| --- | ---: | --- |
| F+B | 29 | U9 and U10 pins 2, 3 and 13. Solder both sides for layer transitions. |
| F | 37 | Both leads of C28 and J1 pin 1 |
| B | 77 | C7, C25, D12, D13 and both J2 terminals |
| No track | 6 | NC pins 4, 8 and 14 on each IR2110 |

- [ ] Inspect for drill breakout, burrs, shorts and open traces, including the tracks under C36. Check continuity between remote copper points across layer transitions.
- [ ] Confirm that NT1 is the intended ground connection and that no copper bypasses R25/R27.
- [ ] Check MOSFET drain-tab isolation on a shared heatsink, diode orientation and capacitor voltage ratings.
- [ ] Leave D1, R48–R51 and C42–C45 unpopulated per the [BOM](../hardware/RevG-BOM.csv). Review the transient protection and returned energy path before raising the bus voltage.

## Bench plan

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

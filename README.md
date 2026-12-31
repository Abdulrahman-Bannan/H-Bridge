**English** · [العربية](README.ar.md)

# H-Bridge

A two-layer power stage for studying PWM, motor drive and switching losses. The external controller supplies four gate commands, so the same bridge can be used to compare control strategies and observe how current flows through a load.

**Rev G** is the current design. The schematic and PCB pass the KiCad checks. I fabricated a two-layer prototype based on Rev G. Assembly and electrical checks are pending.

[**Download Rev G · KiCad 10**](https://raw.githubusercontent.com/Abdulrahman-Bannan/H-Bridge/main/hardware/H-Bridge-RevG-Unified.zip)　·　[View schematic](hardware/RevG-Schematic.pdf)　·　[Parts list](hardware/RevG-BOM.csv)　·　[Browse source](hardware/H-Bridge-RevG)

<a href="docs/front.png"><img src="docs/front.png" width="49%" alt="Rev G front with the MOSFET row, gate drivers, bulk capacitors and boost converter"></a>
<a href="docs/back.png"><img src="docs/back.png" width="49%" alt="Rev G back with the ACS712, gate resistors and logic ground tie"></a>

*KiCad renders of the front and back. Select either view for detail.*

## PCB fabrication

<a href="docs/pcb-front.jpg"><img src="docs/pcb-front.jpg" width="49%" alt="Front of the hand-drilled board with the MOSFET footprints along the top edge"></a>
<a href="docs/pcb-back.jpg"><img src="docs/pcb-back.jpg" width="49%" alt="Back of the bare board showing the copper traces, shunt pads and ground tie"></a>

*Front and back before soldering. Select either photo for a closer look.*

I transferred the copper patterns to both sides of the 122 × 78 mm board with toner and drilled the holes by hand. The printed legend still reads `REV D`. The [fabrication notes](docs/bring-up.md#prototype) explain how this board differs from the published Rev G layout.

## Design targets

| Parameter | Target | What still needs measurement |
| --- | --- | --- |
| DC bus | 12–48 V | Switching peaks and bus rise with an inductive load |
| Continuous load current | 5 A | Temperature rise in the switches, shunt and copper |
| PWM frequency | Up to 50 kHz | Dead time, switching losses and bootstrap droop |
| Logic supply | Separate 5 V input | Startup current and gate-drive rail under load |

## Inside the bridge

- **Power stage** — Four IRFB4110 MOSFETs form two half-bridges. Two IR2110 drivers use bootstrap supplies that need periodic recharge. Continuous high-side operation at 100% duty is outside the design envelope.
- **Current sensing** — The ACS712 measures bidirectional load current. A 50 mΩ shunt monitors bridge return current. Comparing the two reveals when current circulates in the load without crossing the shunt.
- **Fault handling** — An LM393 monitors overcurrent and driver undervoltage. A 74LS00 latch is intended to hold both drivers off after a fault. Trip delay and reset behavior remain unverified.

[Design calculations](docs/design.md) · [Revision history and test plan](docs/bring-up.md) · [Original proposal](docs/initial-specification.md)

## Open the project

Extract the [complete ZIP](hardware/H-Bridge-RevG-Unified.zip) and open `H-Bridge-RevG.kicad_pro` in KiCad 10. Keep the three subsheets, `BridgeD.pretty` and `fp-lib-table` together. The library retains its original name because Rev G uses those custom footprints.

| Hardware file | What to check |
| --- | --- |
| [Four-sheet schematic](hardware/RevG-Schematic.pdf) | Connectors, power stage, gate drivers and protection |
| [Assembly BOM](hardware/RevG-BOM.csv) | 36 surface-mount and 37 through-hole parts to fit. Nine positions marked DNP |
| [Pad and drill table](hardware/H-Bridge-RevG/RevG-Pad-Drill.csv) | 149 component holes on a 122 × 78 mm board with no vias |
| [Track sides by pin](hardware/RevG-Track-Sides.csv) | Identify front, rear and two-sided solder joints before fitting parts on an unplated board |
| [ERC](hardware/H-Bridge-RevG/H-Bridge-RevG-ERC.txt) · [DRC and schematic parity](hardware/H-Bridge-RevG/H-Bridge-RevG-DRC.txt) | Zero reported violations, unconnected pads or schematic mismatches |

## Connections

**J2** accepts bus power on pin 1 (`DC_BUS`) and pin 2 (`PGND`). **J3** connects the load between pin 2 (`OUT_A`) and pin 1 (`VS2`). Both outputs switch. **J1** has two header groups separated by an empty column.

| J1 | Signal | J1 | Signal |
| ---: | --- | ---: | --- |
| 1 | +5 V input | 2 | GND |
| 3 | HIN_A | 4 | LIN_A |
| 5 | HIN_B | 6 | LIN_B |
| 7 | RESET_IN | 8 | FAULT_Q |
| 9 | I_SENSE | 10 | GND |

> [!WARNING]
> Keep J2 disconnected until gate timing and shutdown have been verified. The controller must enforce dead time on each leg. Check logic thresholds and the analog input range before using a 3.3 V controller.

[Abdulrahman Bannan](https://github.com/Abdulrahman-Bannan) · Power Electronics

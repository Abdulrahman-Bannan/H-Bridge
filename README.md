# Laboratory H-Bridge

**Rev D · Bare PCB fabricated · Assembly and electrical testing pending**

A reusable full bridge for studying PWM, motor drive and switching losses with an external controller. The design targets **12–48 V DC and 5 A continuous**. These are goals. No operating voltage, load current, switching frequency or protection response has been verified on this board.

![Rev D front layout, showing the four MOSFETs, drivers, current shunts and boost supply](docs/front.png)

*KiCad layout preview, component side. See the [reverse side](docs/back.png) for the sensor, gate resistors and surface-mount parts.*

## Project files

| Resource | Contents |
| --- | --- |
| [Rev D hardware package](hardware/H-Bridge-RevD.zip) | KiCad 10 board, project rules, custom footprints, DRC report, copper and drill templates, assembly guide in Arabic |
| [Design decisions and calculations](docs/design.md) | Gate drive, sensing, fault handling and changes from the initial proposal |
| [دليل مرحلة القدرة بالعربية](docs/power-stage-ar.pdf) | 30 pages of diagrams, calculations, assembly checks and exercises |
| [Fabrication and test log](docs/bring-up.md) | Home fabrication notes, inspection steps and pending measurements |
| [Original proposal](docs/initial-specification.md) | Revision 0.1, December 2026 |

The archive contains PCB sources only. A matching editable schematic is pending. The study guide maps older schematic references to Rev D on page 3. Use the board references below for assembly.

## What changed during design

- Four IRFB4110 MOSFETs and two IR2110 drivers form the bridge. The controller must generate non-overlapping commands for each leg.
- Rev D uses bootstrap supplies. The charge pump was deferred, so continuous high-side operation at 100% duty is outside this revision's scope.
- A separate 5 V input powers the logic and an onboard MT3608 boost stage for the gate drivers. The DC bus alone cannot power the module.
- An ACS712 measures load current. A low-side shunt and LM393 provide a separate fault path with a 74LS00 latch. Fault timing and reset behavior still require testing.

## Connectors

J2 pin 1 is DC_BUS and pin 2 is PGND. Connect the load between J3 pin 2 (OUT_A) and pin 1 (VS2, output B). Both outputs switch.

| J1 odd | Signal | J1 even | Signal |
| --- | --- | --- | --- |
| 1 | +5 V input | 2 | GND |
| 3 | HIN_A | 4 | LIN_A |
| 5 | HIN_B | 6 | LIN_B |
| 7 | RESET_IN | 8 | FAULT_Q |
| 9 | I_SENSE | 10 | GND |

J1 is split into two header groups with a vacant column. Check pin numbers against the board. Verify logic thresholds and analog input range before connecting a 3.3 V controller. There is no separate ENABLE or V_SENSE pin on this revision.

## Progress

- [x] Define targets and select the power devices.
- [x] Design the driver supply, sensing and fault circuits.
- [x] Route a two-layer board and fabricate the bare prototype.
- [ ] Inspect and assemble the prototype.
- [ ] Verify the supplies, fault latch, bootstrap refresh and dead time.
- [ ] Test at low voltage with a current limit, then characterize switching and thermal performance.
- [ ] Publish scope captures, measured limits and any corrections.

**Before powering up:** The controller is a separate development stage. Keep the bus disconnected until the drive signals and shutdown path are verified. The board has no proven short-circuit protection or regenerative braking capacity.

Abdulrahman Bannan · Power Electronics · December 2026

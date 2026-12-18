# Sub-6 GHz RF Front End (transmit/receive board) PCB

A single-antenna RF front end for sub-6 GHz software-defined radio work with RFSoC boards. One board takes one DAC output and one ADC input of the radio and connects them, through a transmit amplifier and a receive amplifier, to one antenna port with a transmit/receive (T/R) switch. A single logic line selects transmit or receive.

The current revision is **Ver. B**.

<p align="center">
  <img src="docs/images/sub6rfe_verB_photo.jpg" alt="Fabricated Sub-6 GHz RF Front End, Ver. B, top side" width="60%">
  <br>
  <em>A fabricated Ver. B board (photo from the <a href="https://github.com/siderix/soru">SORU</a> repository).</em>
</p>

## Design files

| Item | Ver. B | Format |
|---|---|---|
| Schematic | [`verB/Sub_6GHz_RFE_VerB_schematic.pdf`](verB/Sub_6GHz_RFE_VerB_schematic.pdf) | PDF, 5 pages (4 sheets and a top view) |
| Editable design | [`verB/altium/`](verB/altium/), open `Sub_6GHz_RFE_VerB.PrjPcb` | Altium Designer 26.3 project |
| Fabrication package | release [`verB-v1.0.0`](https://github.com/Houdini-sdr/pcb_sub6RFE_txrxboard/releases/tag/verB-v1.0.0): `sub6rfe_txrx_verB_fabrication.zip` | Gerber RS-274X, Excellon drill, fab drawing |
| Assembly package | same release: `sub6rfe_txrx_verB_assembly.zip` | BOM, pick-and-place, assembly drawing |
| Bill of materials | same release: `sub6rfe_txrx_verB_bom.csv` (or `.xlsx`) | CSV / Excel |
| Revision details, build notes, known issues | [`verB/README.md`](verB/README.md) | Markdown |
| Change history | [`CHANGELOG.md`](CHANGELOG.md) | Markdown |

Generated files (Gerbers, drill files, BOM, drawings) are attached to the GitHub release of each revision and are not kept in git; the Altium project in git is the source they are generated from.

## Block description (Ver. B)

```
            J1 "DAC" ── C7 ── U4 PHA-1H+ ── C8 ──┐ RF1
                         (Tx amplifier)          │
                                                 U7 HMC536LP2E ── RFC ── C12 ── J3 "ANT"
                                                 │  (SPDT T/R switch)
            J4 "ADC" ── C4 ── U2 PSA2-6+ ── C3 ──┘ RF2
                         (Rx amplifier)

  P1 "SEL" ── U5 SN74AHCT1G125 (buffer, 5 V) ── U6 SN74LVC2G04 (dual inverter) ── A / B of U7
  J6 USB Type-C or P2 header ── +5V_RAW ── U8 TPS61252 (boost) ── U9 TPS7A2050 (LDO) ── +5V
```

- **Transmit path.** SMA J1 (marked DAC) feeds the Mini-Circuits PHA-1H+ amplifier (U4). Its output goes to port RF1 of the Analog Devices HMC536LP2E SPDT switch (U7).
- **Receive path.** Port RF2 of the switch feeds the Mini-Circuits PSA2-6+ amplifier (U2), whose output goes to SMA J4 (marked ADC).
- **Antenna.** The switch common port goes through C12 to SMA J3 (marked ANT).
- **Amplifier bias.** Each amplifier is supplied at its output through a Mini-Circuits TCCH-80+ bias tee from the +5V rail (U3 with R2 = 0 Ω for the transmit amplifier, U1 with R1 = 93.1 Ω for the receive amplifier). All RF ports are AC coupled.
- **T/R control.** Header P1 carries +5V (pin 3), SEL (pin 2) and GND (pin 1). SEL is pulled to ground by R5 (10 kΩ), buffered by U5 and split by the dual inverter U6 into the complementary switch controls A and B (through R3, R4). The silkscreen marks the +5V pin "T", the GND pin "R" and SEL "3–5V": SEL high selects transmit, SEL low or unconnected selects receive.
- **Power.** 5 V enters through the USB Type-C receptacle J6 (power only; CC1/CC2 pull-downs R6, R7) or the 2-pin header P2. The TPS61252 boost converter (U8) and the TPS7A2050 low-dropout regulator (U9) produce the +5V rail for the amplifiers and the logic. LED D1 shows that +5V is present.
- **Optional ports, not fitted.** J2 (marked Tx) and J5 (marked Rx) give direct access to the transmit-amplifier output and the receive-amplifier input. To use one, solder its SMA connector and move the series capacitor of that path to the optional position: C8 to C9 for J2, C3 to C5 for J5. J2, J5, C5 and C9 are not in the BOM.

### Board

| Item | Ver. B |
|---|---|
| Size | 45.0 mm × 72.7 mm |
| Layers | 4 (top signal, GND plane, PWR plane, bottom) |
| Stackup | RO4350B prepreg 0.25 mm on each side of an FR4 core 0.89 mm; 1.56 mm total |
| RF lines | 50 Ω grounded coplanar waveguide on the top layer, 17 mil wide, no solder mask |
| RF connectors | edge-mount SMA jacks (J1, J3, J4; J2 and J5 not fitted) |
| Mounting | four 3.0 mm holes at the corners (three non-plated, one plated) |

All values above are read from the schematic, the BOM and the fabrication drawing of Ver. B.

## Research use case: SORU

[**SORU**](https://github.com/siderix/soru) is an open-source 5G O-RAN Split 7.2x radio unit implemented on RFSoC boards. For over-the-air operation it pairs each RFSoC DAC/ADC channel with one of these boards, and the FPGA drives the T/R line from its TDD schedule. The SORU repository and paper report the measurements made with this board.

## Designer

Designed by [Wuqiong Zhao](https://wqzhao.org) (UC San Diego). The layout was routed entirely by hand in Altium Designer, without AI assistance, and is meant as a work of art as much as a piece of engineering.

## Contributing and support

Questions and contributions: please email info@houdini-sdr.org.

## License

[Houdini open source license](LICENSE). Publications that use this board must cite the Houdini project references, as condition 3 of the license states.

## Acknowledgment

Houdini is supported by National Science Foundation Grant No. CNS-2346550.

# Ver. B

Board text: "Sub-6 GHz RF Front End / Ver. B". Altium project: `altium/Sub_6GHz_RFE_VerB.PrjPcb`.

## Files

| Path | Content |
|---|---|
| `Sub_6GHz_RFE_VerB_schematic.pdf` | Schematic: top sheet, Rx amplifier, Tx amplifier, power; page 5 is a top view of the layout |
| `altium/Sub_6GHz_RFE_VerB.PrjPcb` | Project; open this file |
| `altium/Sub_6GHz_RFE_VerB.SchDoc`, `rx_amp.SchDoc`, `tx_amp.SchDoc`, `power.SchDoc` | Schematic sheets |
| `altium/Sub_6GHz_RFE_VerB.PcbDoc` | Layout |
| `altium/Sub_6GHz_RFE_VerB.BomDoc` | ActiveBOM document |
| `altium/Sub_6GHz_RFE_VerB_fab.PCBDwf`, `_assy.PCBDwf` | Draftsman fabrication and assembly drawings |
| `altium/Sub_6GHz_RFE_VerB.OutJob` | Output job used for the release outputs |
| `altium/Sub_6GHz_RFE_VerB.PcbLib` | Empty library file listed in the project (footprints are stored in the PcbDoc) |

Release outputs (Gerbers, drill files, BOM, pick-and-place, drawings) are attached to the release [`verB-v1.0.0`](https://github.com/Houdini-sdr/pcb_sub6RFE_txrxboard/releases/tag/verB-v1.0.0). Altium writes regenerated outputs to `Project Outputs for Sub_6GHz_RFE_VerB/`, which git ignores.

## Fabrication

From the fabrication drawing (`Sub_6GHz_RFE_VerB_fab.PCBDwf`, 3 sheets):

| Layer | Material | Thickness |
|---|---|---|
| Top layer (signal) | copper | 0.04 mm |
| Prepreg | RO4350B | 0.25 mm |
| GND plane | copper (CF-004) | 0.04 mm |
| Core | FR4 | 0.89 mm |
| PWR plane | copper (CF-004) | 0.04 mm |
| Prepreg | RO4350B | 0.25 mm |
| Bottom layer | copper | 0.04 mm |

- Total thickness 1.56 mm; outline 45.0 mm × 72.7 mm.
- 50 Ω lines: 17 mil on the top layer, no solder mask, 6 mil to the ground copper, 8 mil to the shielding vias (grounded coplanar waveguide without solder mask).
- Smallest drill 0.152 mm (vias); copper keeps 10 mil from the board edge except at the edge-mount SMA connectors.
- The board-house order number goes in the marked area on the bottom side (sheet 3).

## Assembly

- J2, J5, C5 and C9 are not fitted (not in the BOM). The pick-and-place file still lists them, as the project has no variant.
- The SMA connector center pins need solder wicking, per the connector's assembly guide.
- The BOM lists the Gwave SMA-KHD23 as the first choice for J1, J3, J4, with Molex 73251-4710 and Rosenberger 32K243-40ML5 as alternates.

## Corrections and known issues

- **R6, R7 (USB Type-C CC pull-downs, 5.1 kΩ).** The correct part is Vishay CRCW06035K10FKEA (5.1 kΩ, 1 %, 0603). The Ver. B Altium project links R6 and R7 to the 5.1 Ω part CRCW06035R10FNEA (library item CMP-2000-03495-2), so the project, its generated BOM and pick-and-place file, and the component properties in the schematic PDF (page 4) name the 5.1 Ω part; the printed schematic value, 5.1 kΩ, is correct. The BOM and pick-and-place files of release `verB-v1.0.0` were corrected by hand. The Altium files in `altium/` are unchanged: replace R6 and R7 with CRCW06035K10FKEA in Altium before regenerating outputs.
- R2 (ERJ-8GEY0R00V, 0 Ω) is marked "Not Recommended for New Design" by its manufacturer in the BOM.

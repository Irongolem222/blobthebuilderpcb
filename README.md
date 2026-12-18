# NFC Business Card PCB (`BLOBTHEBUILDER`)

A custom two-layer NFC business card PCB built around the `NT3H2111W0FHKH` NFC tag IC (`U1`) and an integrated `25 × 48 mm` PCB loop antenna (`AE1`). When tapped against an NFC-enabled smartphone, the card shares contact details and links without needing a battery. I routed the antenna, status LED (`D1`), `47 Ω` resistor (`R1`), and `220 nF` capacitor (`C1`) across `F.Cu` and `B.Cu` using vias so traces cross cleanly without shorting (including bridging `Net-(U1-LB)` across the board to reach pad 8 and clearing DRC with zero unrouted nets), then enclosed everything in a rounded-corner `Edge.Cuts` outline. For customization, I added the `BLOBTHEBUILDER` label, a scannable QR code on `B.Silkscreen` for devices without NFC, and a `32 × 32` pixel-art mascot converted through KiCad's Image Converter (`blob.kicad_mod`, placed on `F.Cu` so it forms a raised pattern under the solder mask).

## Bill of Materials (BOM)

| Designator | Part / Value | LCSC Part # | Qty | Notes |
| --- | --- | --- | :---: | --- |
| `U1` | `NT3H2111W0FHKH` | Assigned in `bom.csv` | 1 | NFC tag IC |
| `AE1` | `NFC_Antenna_25x48mm` | — | 1 | Integrated PCB loop antenna |
| `D1` | `LED` | `C2296` | 1 | Status indicator LED |
| `C1` | `220n` | `C21120` | 1 | Supporting capacitor |
| `R1` | `47` | `C23182` | 1 | Supporting resistor |

Full part numbers and placement data are included in `bom.csv` and `positions.csv` inside the JLCPCB export folder.

## JLCPCB Cost Estimate

- **PCB fabrication + assembly quote:** `$[REPLACE_WITH_JLCPCB_SUBTOTAL]` (for `2` assembled boards, Economic PCBA, HASL finish, before shipping)
- **Shipping:** `$[REPLACE_WITH_SHIPPING]`
- **Total:** `$[REPLACE_WITH_TOTAL]`

## Screenshots

### Schematic Editor
![Schematic view](images/schematic.png)

### PCB Editor
![PCB layout view](images/pcb.png)

### 3D Viewer
![3D board preview](images/3d-view.png)

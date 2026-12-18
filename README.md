# USB-C Heart-Shaped LED PCB

![EDA](https://img.shields.io/badge/EDA-Altium%20Designer-A5915F?style=for-the-badge&logo=altiumdesigner&logoColor=white)
![Power](https://img.shields.io/badge/Power-USB%20Type--C%205V-1565C0?style=for-the-badge)
![Hardware](https://img.shields.io/badge/Design-Custom%20Board%20Outline-C62828?style=for-the-badge)

A custom heart-shaped LED circuit board designed in **Altium Designer**, powered through a 6-pin **USB Type-C** receptacle configured for standard 5V sink negotiation via dual **5.1kΩ CC pulldown resistors**, with tactile push-button switching and an array of Red 617nm LEDs.

---

## Key Components & Circuit Overview

| Component | Part Number | Role |
| :--- | :--- | :--- |
| **USB-C Receptacle** | `10164359-00011LF` | 6-pin SMT power-only USB Type-C connector |
| **CC Pulldown Resistors** | `ERJU06J512V` (5.1kΩ) | USB-C CC1/CC2 5V UFP sink configuration |
| **Tactile Switch** | `1571527-2` | SMT SPST-NO pushbutton control |
| **LED Indicators** | `WP7113ID` | Red 617nm radial LEDs arranged on heart-shaped outline |
| **Current-Limiting Resistors** | `ERJU06J680V` (68Ω) | SMD LED current limiting |
| **Auxiliary SMD Resistor** | `ERJU06J203V` (20kΩ) | Present in `PCB1.PcbDoc` *(see Design Verification note below)* |

All required Altium Integrated Libraries (`.IntLib`) are bundled inside `hardware/libraries/` with relative project paths so the project opens self-contained without external desktop links.

---

## Repository Structure

```text
USB-C-Heart-LED-PCB/
├── hardware/
│   ├── PCB_heart.PrjPcb                # Altium project file (cleaned relative paths)
│   ├── PCB_heart.PrjPcbStructure       # Project sheet hierarchy
│   ├── Sheet1.SchDoc                   # Schematic capture
│   ├── PCB1.PcbDoc                     # Custom heart-shaped PCB layout
│   └── libraries/                      # Bundled Altium Integrated Libraries (.IntLib)
│       ├── 10164359-00011LF.IntLib
│       ├── 1571527-2.IntLib
│       ├── ERJU06J203V.IntLib
│       ├── ERJU06J512V.IntLib
│       ├── ERJU06J680V.IntLib
│       └── WP7113ID.IntLib
├── manufacturing/                      # Placeholder for Gerbers, NC Drill & BOM
├── docs/
│   └── media/                          # Placeholder for Schematic PDF, 2D layout & 3D renders
└── .gitignore
```

---

## Design Verification Note

Before sending this board to fabrication:
1. Open `hardware/PCB_heart.PrjPcb` in **Altium Designer**.
2. Run **Design → Update PCB Document** / **Validate PCB Project** to verify schematic-to-PCB synchronization (specifically check whether `ERJU06J203V` in `PCB1.PcbDoc` should remain or be synced with `Sheet1.SchDoc`).
3. Run a fresh **Design Rule Check (DRC)** and regenerate a clean **BOM** (the legacy external `.BomDoc` reference was removed during repository cleanup).

---

## Visual Gallery & Exports

> **[Placeholder — Visual & Manufacturing Assets Pending]**  
> Export the following assets from Altium Designer and add them manually:
> - `docs/media/schematic.pdf` — Schematic PDF export
> - `docs/media/pcb-3d-top.png` — 3D top render showing the heart board outline and LED placement
> - `docs/media/pcb-3d-bottom.png` — 3D bottom render
> - `docs/media/pcb-2d-layout.png` — 2D copper & silkscreen layout view
> - `manufacturing/` — Gerber files, NC Drill files, and exported CSV BOM

---

## Author

**Shameer Hasan Riar** — Mechatronics Engineering Student, UET Taxila ([GitHub](https://github.com/shameer2k6-ctrl))

# Rover Electrical

KiCad design files for the rover's power distribution board (PDB) and its
digital control section.

## Layout

```
Rover_PDB/
├── Rover_PDB.kicad_pro / .kicad_sch / .kicad_pcb   Top-level project, schematic and board
├── digital_control.kicad_sch                        Sheet: Teensy 4.1, MCP9808 temperature sensors, fan control (NMOS drivers)
├── power_conversion.kicad_sch                       Sheet: power conversion (placeholder, not yet drawn)
├── bms.kicad_sch                                    Sheet: battery management (placeholder, not yet drawn)
└── digital_control_work/                             Standalone Teensy sub-project used for working on the digital control sheet
```

The top-level schematic (`Rover_PDB.kicad_sch`) is hierarchical and links the
three sheets above.

## Opening the project

1. Install a recent KiCad (the files were saved with KiCad 10 development
   file-format versions, so use the newest release available).
2. Open `Rover_PDB/Rover_PDB.kicad_pro` in KiCad.
3. Use the schematic editor to browse the sheets and the PCB editor for the board layout.

## Digital control sheet: parts at a glance

Parts used in `digital_control.kicad_sch` (values as entered in the schematic;
several footprints are still unassigned):

| Ref | Part | Notes |
|-----|------|-------|
| U1 | Teensy 4.1 | Microcontroller |
| U2 | MCP9808 (MSOP-8) | I2C temperature sensor |
| Q1, Q2 | NMOS | Low-side fan drivers |
| M1-M3 | Fan | Fan outputs |
| J1-J3 | 4-pin connectors | Wago 734 footprint |
| R1-R3, C1-C4 | 1k / 5k1 / 10k, 100nF / 50nF / 0.2uF | Passives |

Regenerate a full BOM from the schematic editor; this table is only a quick reference.

## Notes

- `.kicad_prl` (local settings), exported BOM `.csv`/`.xml` files, netlists and
  backups are git-ignored; regenerate a BOM from the schematic editor
  (*Tools → Generate BOM*) when you need one.
- Work in progress: the power conversion and BMS sheets are still empty.

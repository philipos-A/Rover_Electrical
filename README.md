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

## Notes

- `.kicad_prl` (local settings), exported BOM `.csv`/`.xml` files, netlists and
  backups are git-ignored; regenerate a BOM from the schematic editor
  (*Tools → Generate BOM*) when you need one.
- Work in progress: the power conversion and BMS sheets are still empty.

# Multi-Rail Power Distribution Board (PDB)

## 1. Project Overview
This project presents the preliminary design documentation for a multi-rail DC power distribution board using a 48 V DC input supply.

## 2. Input Specifications
- Nominal input voltage: 48 V DC
- Maximum input voltage: 60 V DC

## 3. Output Requirements

| Rail | Output Voltage | Maximum Current | Rated Power |
|---|---:|---:|---:|
| Rail 1 | 28 V | 5 A | 140 W |
| Rail 2 | 12 V | 4 A | 48 W |
| Rail 3 | 24 V | 0.82 A | 19.68 W |
| Rail 4 | 5 V | 1 A | 5 W |
| Rail 5 | 5 V | 2.5 A | 12.5 W |
| **Total** | | | **225.18 W** |

## 4. Project Structure
- Project_1.kicad_pro — KiCad project settings
- Project_1.kicad_sch — Main schematic
- Project_1.kicad_pcb — PCB layout file
- Rail_1_28V — 28 V output documentation
- Rail_2_12V — 12 V output documentation
- Rail_3_24V — 24 V output documentation
- Rail_4_5V_1A — 5 V, 1 A output documentation
- Rail_5_5V_2A5 — Independent 5 V, 2.5 A output documentation

## 5. Design Status
The current KiCad project contains the main schematic structure and preliminary functional documentation for all five rails.

The actual converter circuits, component selection, PCB layout, ERC/DRC verification and engineering validation are pending.

## 6. Safety and Validation
The proposed board requires detailed electrical, thermal and protection-system review by a qualified electronics engineer before fabrication or operation.

## 7. Software
- KiCad EDA
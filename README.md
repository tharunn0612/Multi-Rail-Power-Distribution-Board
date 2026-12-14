# Multi-Rail 48V DC-DC Buck Power Distribution Board (PDB)

A 2-layer KiCad 10 Power Distribution Board (PDB) stepping down a shared **48 V nominal** input bus (**36 V–56 V** operating range, SMBJ58A TVS-protected) into five regulated SMD output rails.

## Output Rail Specifications & IC Selection

| Rail | Target Output | Selected IC | Package | $V_{FB}$ | $f_{sw}$ | Inductor | Output Caps |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Rail 1** | **28 V @ 5 A** (140 W) | **TI LM5146RGY** (100 V Sync Buck Ctrl + CSD19534Q5A MOSFETs) | VQFN-20 + TDSON-8 | 0.8 V | 300 kHz | 22 µH (≥ 8 A) | 3× 22 µF / 50 V |
| **Rail 2** | **12 V @ 4 A** (48 W) | **TI LM5146RGY** (100 V Sync Buck Ctrl + CSD19534Q5A MOSFETs) | VQFN-20 + TDSON-8 | 0.8 V | 300 kHz | 22 µH (≥ 7 A) | 2× 47 µF / 25 V |
| **Rail 3** | **24 V @ 0.82 A** (19.68 W) | **TI LM5164DDA** (100 V / 1 A Sync Buck) | HSOIC-8 PowerPAD | 1.2 V | 400 kHz | 68 µH (≥ 1.5 A) | 3× 22 µF / 50 V |
| **Rail 4** | **5 V @ 1 A** (5 W) | **TI LM5164DDA** (100 V / 1 A Sync Buck) | HSOIC-8 PowerPAD | 1.2 V | 500 kHz | 22 µH (≥ 1.8 A) | 1× 47 µF / 16 V |
| **Rail 5** | **5 V @ 2.5 A** (Indep. 12.5 W) | **TI TPS54360BDDA** (60 V / 3.5 A Buck + B560C Diode) | HSOIC-8 PowerPAD | 0.8 V | 500 kHz | 15 µH (≥ 4.5 A) | 2× 47 µF / 16 V |

### IC Selection Rationale
- **LM5146RGY (Rails 1 & 2):** 100 V synchronous buck controller with external 100 V NexFETs, `ILIM` current-limit resistor, `EN/UVLO` divider, `SS` soft-start, and Type-III `COMP`-to-`FB` compensation minimizes conduction losses at 5 A and 4 A.
- **LM5164DDA (Rails 3 & 4):** 100 V integrated synchronous buck converters with local `2.2 µF / 100 V` input ceramics, `EN/UVLO` dividers, and `2.2 nF` bootstrap capacitors (per TI datasheet).
- **TPS54360BDDA (Rail 5):** Dedicated independent 60 V / 3.5 A converter with `4.7 µF / 100 V` input ceramic, `EN` divider (keeping `EN < 8.4 V`), and `L_12x12mm_H8mm` power inductor. Max input bus is capped at `56 V` for safe operating margin below the `60 V` rating.

## Feedback Resistor Calculations

$$V_{OUT} = V_{FB} \left(1 + \frac{R_{FB1}}{R_{FB2}}\right) \implies R_{FB1} = R_{FB2} \left(\frac{V_{OUT}}{V_{FB}} - 1\right)$$

| Rail | Target $V_{OUT}$ | $V_{FB}$ | $R_{FB2}$ (Low-Side) | $R_{FB1}$ (High-Side, E96 1%) | Actual $V_{OUT}$ | Error |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Rail 1** | 28.0 V | 0.8 V | 10.0 kΩ (`R2`) | 340 kΩ (`R1`) | 28.00 V | 0.00% |
| **Rail 2** | 12.0 V | 0.8 V | 10.0 kΩ (`R4`) | 140 kΩ (`R3`) | 12.00 V | 0.00% |
| **Rail 3** | 24.0 V *(or 22.2 V)* | 1.2 V | 10.0 kΩ (`R6`) | 191 kΩ (`R5`) *(174 kΩ for 22.2 V)* | 24.12 V | +0.50% |
| **Rail 4** | 5.0 V | 1.2 V | 10.0 kΩ (`R8`) | 31.6 kΩ (`R7`) | 4.992 V | -0.16% |
| **Rail 5** | 5.0 V | 0.8 V | 10.0 kΩ (`R10`) | 52.3 kΩ (`R9`) | 4.984 V | -0.32% |

## Verification & KiCad Export Checklist
1. Open `Project_1.kicad_pro` in KiCad 10.
2. Run **Schematic Editor → Inspect → Electrical Rules Checker (ERC)** (0 errors).
3. Run **PCB Editor → Inspect → Design Rules Checker (DRC)** with **Schematic Parity** enabled (after pressing `B` to refill the `B.Cu` `GND` zone) (0 errors).
4. Export native schematic screenshots, PCB layout plots, and **3D Viewer (`Alt+3`)** renders into `docs/` before pushing to GitHub.

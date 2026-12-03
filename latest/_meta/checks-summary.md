## KiCad 10 ERC & DRC Report — `handspinner_pcb`

> [!CAUTION]
> **🚨 26 KiCad ERROR(S) DETECTED (8 ERC, 18 DRC)** — The pipeline continued without blocking so artifacts remain available. **Do not manufacture before reviewing!**

- **KiCad Version:** `10.0.8`
- **Gate Policy:** Non-blocking — errors are highlighted via alerts & GitHub annotations without stopping the build.

| Check | Status | Errors | Warnings | Exclusions |
| :--- | :---: | :---: | :---: | :---: |
| **ERC** (`handspinner_pcb.kicad_sch`) | 🚨 **8 ERROR(S)** | **8** | 264 | 0 |
| **DRC** (`handspinner_pcb.kicad_pcb`) | 🚨 **18 ERROR(S)** | **18** | 265 | 0 |
| ↳ PCB Rules | — | 18 | 263 | — |
| ↳ Unconnected Items | — | 0 | 0 | — |
| ↳ Schematic Parity | — | 0 | 2 | — |

<details><summary>❌ ERC Errors by Category</summary>

- `power_pin_not_driven`: **4**
- `pin_not_connected`: **3**
- `duplicate_pins`: **1**

1. **`pin_not_connected`** [/]: Pin not connected (Symbol U14 Pin 4 [INT1, Unspecified, Line] @ (21.59, 88.90 mm))
2. **`duplicate_pins`** [/]: Pin  on symbol 'U1' is connected to different nets: GND and VBUS (Symbol U1 Pin  [GND, Power output, Line] @ (33.02, 30.48 mm) — Symbol U1 Pin  [VBUS, Power input, Line] @ (33.02, 33.02 mm))
3. **`power_pin_not_driven`** [/]: Input Power pin not driven by any Output Power pins (Symbol #PWR09 Pin 1 [Power input, Line] @ (163.83, 36.83 mm))
4. **`power_pin_not_driven`** [/]: Input Power pin not driven by any Output Power pins (Symbol #PWR024 Pin 1 [Power input, Line] @ (166.37, 74.93 mm))
5. **`power_pin_not_driven`** [/]: Input Power pin not driven by any Output Power pins (Symbol #PWR05 Pin 1 [Power input, Line] @ (205.74, 39.37 mm))
6. **`pin_not_connected`** [/]: Pin not connected (Symbol U16 Pin 12 [TXD, Unspecified, Line] @ (250.19, 54.61 mm))
7. **`pin_not_connected`** [/]: Pin not connected (Symbol U16 Pin 11 [RXD, Unspecified, Line] @ (250.19, 57.15 mm))
8. **`power_pin_not_driven`** [/]: Input Power pin not driven by any Output Power pins (Symbol #PWR06 Pin 1 [Power input, Line] @ (280.67, 39.37 mm))

</details>

<details><summary>⚠️ ERC Warnings</summary>

- `lib_symbol_issues`: **122**
- `pin_to_pin`: **94**
- `footprint_link_issues`: **44**
- `four_way_junction`: **2**
- `lib_symbol_mismatch`: **2**

1. **`lib_symbol_issues`** [/]: The current configuration does not include the symbol library 'power' (Symbol #PWR056 [+3.3V] @ (16.51, 91.44 mm))
2. **`footprint_link_issues`** [/]: The current configuration does not include the footprint library 'Capacitor_SMD' (Symbol C22 [C_Small] @ (16.51, 96.52 mm))
3. **`lib_symbol_issues`** [/]: The current configuration does not include the symbol library 'Device' (Symbol C22 [C_Small] @ (16.51, 96.52 mm))
4. **`lib_symbol_issues`** [/]: The current configuration does not include the symbol library 'power' (Symbol #PWR058 [GND] @ (16.51, 99.06 mm))
5. **`lib_symbol_issues`** [/]: The current configuration does not include the symbol library 'power' (Symbol #PWR017 [GND] @ (20.32, 57.15 mm))
6. **`pin_to_pin`** [/]: Pins of type Unspecified and Power input are connected (Symbol U14 Pin 5 [VDDIO, Unspecified, Line] @ (21.59, 91.44 mm) — Symbol #PWR056 Pin 1 [Power input, Line] @ (16.51, 91.44 mm))
7. **`pin_to_pin`** [/]: Pins of type Unspecified and Unspecified are connected (Symbol U14 Pin 6 [GND, Unspecified, Line] @ (21.59, 93.98 mm) — Symbol U14 Pin 7 [GND, Unspecified, Line] @ (21.59, 96.52 mm))
8. **`pin_to_pin`** [/]: Pins of type Unspecified and Power input are connected (Symbol U14 Pin 7 [GND, Unspecified, Line] @ (21.59, 96.52 mm) — Symbol #PWR051 Pin 1 [Power input, Line] @ (21.59, 99.06 mm))
9. **`lib_symbol_issues`** [/]: The current configuration does not include the symbol library 'power' (Symbol #PWR051 [GND] @ (21.59, 99.06 mm))
10. **`lib_symbol_issues`** [/]: The current configuration does not include the symbol library 'power' (Symbol #PWR038 [VDD] @ (22.86, 143.51 mm))
11. **`pin_to_pin`** [/]: Pins of type Unspecified and Power input are connected (Symbol SW3 Pin 1 [1, Unspecified, Line] @ (22.86, 143.51 mm) — Symbol #PWR038 Pin 1 [Power input, Line] @ (22.86, 143.51 mm))
12. **`lib_symbol_issues`** [/]: The current configuration does not include the symbol library 'power' (Symbol #PWR035 [+BATT] @ (22.86, 148.59 mm))
13. **`pin_to_pin`** [/]: Pins of type Unspecified and Power input are connected (Symbol SW3 Pin 2 [2, Unspecified, Line] @ (22.86, 148.59 mm) — Symbol #PWR035 Pin 1 [Power input, Line] @ (22.86, 148.59 mm))
14. **`pin_to_pin`** [/]: Pins of type Unspecified and Unspecified are connected (Symbol SW3 Pin 6 [6, Unspecified, Line] @ (22.86, 156.21 mm) — Symbol SW3 Pin 7 [7, Unspecified, Line] @ (22.86, 158.75 mm))
15. **`pin_to_pin`** [/]: Pins of type Unspecified and Power input are connected (Symbol SW3 Pin 7 [7, Unspecified, Line] @ (22.86, 158.75 mm) — Symbol #PWR059 Pin 1 [Power input, Line] @ (22.86, 163.83 mm))

_...and 249 more (see full JSON report artifact)._

</details>

<details><summary>❌ DRC Errors by Category</summary>

- `courtyards_overlap`: **9**
- `hole_clearance`: **7**
- `clearance`: **2**

1. **`hole_clearance`**: Hole clearance violation (board setup constraints hole clearance 0.2500 mm; actual 0.2297 mm) (Track [VBUS] on F.Cu, length 0.0707 mm @ (155.77, 107.19 mm) — NPTH pad of U1 @ (155.97, 107.87 mm))
2. **`clearance`**: Clearance violation ( clearance 0.2000 mm; actual 0.1740 mm) (Pad B8 [unconnected-(U1-SBU2-PadB8)] of U1 on F.Cu @ (154.85, 106.72 mm) — Track [VBUS] on F.Cu, length 0.2489 mm @ (154.85, 107.37 mm))
3. **`hole_clearance`**: Hole clearance violation (board setup constraints hole clearance 0.2500 mm; actual 0.2036 mm) (Track [VBUS] on F.Cu, length 0.2913 mm @ (155.53, 102.60 mm) — NPTH pad of U1 @ (155.97, 102.08 mm))
4. **`clearance`**: Clearance violation ( clearance 0.2000 mm; actual 0.1740 mm) (Track [VBUS] on F.Cu, length 0.7450 mm @ (155.03, 107.19 mm) — Pad B8 [unconnected-(U1-SBU2-PadB8)] of U1 on F.Cu @ (154.85, 106.72 mm))
5. **`hole_clearance`**: Hole clearance violation (board setup constraints hole clearance 0.2500 mm; actual 0.2036 mm) (Track [VBUS] on F.Cu, length 0.6540 mm @ (154.88, 102.60 mm) — NPTH pad of U1 @ (155.97, 102.08 mm))
6. **`hole_clearance`**: Hole clearance violation (board setup constraints hole clearance 0.2500 mm; actual 0.2135 mm) (Pad A4B9 [VBUS] of U1 on F.Cu @ (154.85, 107.37 mm) — NPTH pad of U1 @ (155.97, 107.87 mm))
7. **`hole_clearance`**: Hole clearance violation (board setup constraints hole clearance 0.2500 mm; actual 0.1751 mm) (Pad B1A12 [GND] of U1 on F.Cu @ (154.85, 101.77 mm) — NPTH pad of U1 @ (155.97, 102.08 mm))
8. **`hole_clearance`**: Hole clearance violation (board setup constraints hole clearance 0.2500 mm; actual 0.2099 mm) (Pad B4A9 [VBUS] of U1 on F.Cu @ (154.85, 102.57 mm) — NPTH pad of U1 @ (155.97, 102.08 mm))
9. **`hole_clearance`**: Hole clearance violation (board setup constraints hole clearance 0.2500 mm; actual 0.1750 mm) (Pad A1B12 [GND] of U1 on F.Cu @ (154.85, 108.17 mm) — NPTH pad of U1 @ (155.97, 107.87 mm))
10. **`courtyards_overlap`**: Courtyards overlap (Footprint C13 @ (128.10, 109.90 mm) — Footprint R9 @ (128.00, 111.30 mm))
11. **`courtyards_overlap`**: Courtyards overlap (Footprint R11 @ (133.00, 95.15 mm) — Footprint R10 @ (133.00, 92.20 mm))
12. **`courtyards_overlap`**: Courtyards overlap (Footprint Q1 @ (124.58, 93.70 mm) — Footprint L1 @ (127.70, 93.70 mm))
13. **`courtyards_overlap`**: Courtyards overlap (Footprint Q1 @ (124.58, 93.70 mm) — Footprint R6 @ (124.40, 91.50 mm))
14. **`courtyards_overlap`**: Courtyards overlap (Footprint L1 @ (127.70, 93.70 mm) — Footprint C15 @ (127.80, 91.20 mm))
15. **`courtyards_overlap`**: Courtyards overlap (Footprint R15 @ (159.50, 92.50 mm) — Footprint D4 @ (160.50, 95.50 mm))
16. **`courtyards_overlap`**: Courtyards overlap (Footprint C22 @ (99.35, 106.45 mm) — Footprint C21 @ (99.35, 103.50 mm))
17. **`courtyards_overlap`**: Courtyards overlap (Footprint U6 @ (155.90, 116.10 mm) — Footprint R12 @ (159.60, 114.90 mm))
18. **`courtyards_overlap`**: Courtyards overlap (Footprint D2 @ (154.25, 94.25 mm) — Footprint C26 @ (156.75, 97.25 mm))

</details>

<details><summary>⚠️ DRC Warnings</summary>

- `silk_overlap`: **64**
- `silk_over_copper`: **63**
- `lib_footprint_issues`: **44**
- `text_height`: **32**
- `text_thickness`: **31**
- `silk_edge_clearance`: **20**
- `lib_footprint_mismatch`: **9**
- `footprint_symbol_mismatch`: **2**

1. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (74.66, 119.98 mm) — Segment of SW2 on F.Silkscreen @ (82.97, 119.50 mm))
2. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (74.66, 119.98 mm) — Segment of SW2 on F.Silkscreen @ (84.73, 120.12 mm))
3. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (69.66, 94.98 mm) — Segment of U16 on F.Silkscreen @ (69.70, 95.70 mm))
4. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (69.66, 94.98 mm) — Segment of U16 on F.Silkscreen @ (69.70, 113.71 mm))
5. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (69.66, 94.98 mm) — Segment of U16 on F.Silkscreen @ (76.14, 95.70 mm))
6. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Arc on Edge.Cuts @ (157.16, 94.98 mm) — Reference field of U5 @ (162.60, 95.00 mm))
7. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (74.66, 119.98 mm) — Segment of J2 on F.Silkscreen @ (90.00, 120.00 mm))
8. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (74.66, 119.98 mm) — Segment of J2 on F.Silkscreen @ (90.00, 111.50 mm))
9. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (74.66, 119.98 mm) — Segment of J2 on F.Silkscreen @ (105.23, 120.00 mm))
10. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (74.66, 119.98 mm) — Segment of SW3 on F.Silkscreen @ (128.70, 118.58 mm))
11. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (74.66, 119.98 mm) — Segment of SW3 on F.Silkscreen @ (130.10, 120.15 mm))
12. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (157.16, 89.98 mm) — Segment of J1 on F.Silkscreen @ (90.00, 90.00 mm))
13. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (157.16, 89.98 mm) — Segment of J1 on F.Silkscreen @ (105.23, 98.50 mm))
14. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (157.16, 89.98 mm) — Segment of J1 on F.Silkscreen @ (105.23, 90.00 mm))
15. **`silk_edge_clearance`**: Silkscreen clipped by board edge (Segment on Edge.Cuts @ (162.16, 114.98 mm) — Segment of U1 on F.Silkscreen @ (162.28, 100.47 mm))

_...and 250 more (see full JSON report artifact)._

</details>

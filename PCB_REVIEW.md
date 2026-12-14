# E-Spin PCB (`v4-alpha.2`) — Hardware Design & DFM/DFA Review

**Board:** `handspinner_pcb` (`v4-alpha.2`, commit `944817e`)  
**Stackup:** 2-layer FR-4, 1.6 mm (1.51 mm core + 2 × 1 oz Cu), **ENIG** finish, `92.50 × 30.00 mm`  
**Target Fab / PCBA:** JLCPCB PCB + SMT Assembly (cost-optimized)  
**BOM Snapshot:** 65 placements, 35 unique lines (**18 Basic / 17 Extended** = \$51.00 feeder fees; \$9.09 parts/board @ Qty 1–5)  
**KiCad Automated Checks (`kicad-cli` 10.0.8):** 8 ERC errors (264 warnings) | 18 DRC errors (17 rule violations + 1 unconnected net, 269 warnings incl. 2 schematic parity mismatches)

> **Verdict: DO NOT MANUFACTURE AS-IS.**  
> The board has **5 Critical / Showstopper issues** that will prevent booting on USB power, block firmware flashing in Download Mode, break magnetometer SET/RESET operation, overload the main power switch, and violate JLCPCB's 2-layer pad/via assembly constraints.

---

## Executive Summary & Priority Action Matrix

| Severity | Count | Key Blockers / Themes |
| :--- | :---: | :--- |
| **1. Critical / Showstoppers** | **5** | `U16` `GPIO2` strapping pulled LOW (no USB-only boot); `U16` `GPIO8` floating (blocks Download Mode); `C23` `+3.3V` pad unconnected (breaks `U2` magnetometer); `SW3` rated 300 mA / 4 V on > 800 mA / 4.2 V rail (stock: 60); `U16.3`/`U16.4` via-in-pad + `U1` NPTH clearance (`0.175 mm`) |
| **2. High Risk / Functional** | **9** | `U2` magnetometer placed 2.37 mm from ESP32 antenna & 5.3 mm from RF shield/3V3 bursts + ENIG Ni; `L1` multilayer chip inductor saturates under `U12` boost peaks; `D1` green LED (`Vf = 3.1 V`) dark on 3.3 V rail + BOM mismatch; `J1`/`J2` off-by-one silkscreen (`GPIO1`=`IO0`, `GPIO2`=`IO1`) & unprotected 5 V adjacent to 3.3 V GPIO; `WS2812B-V6` 3.3 V logic margin; `R8`/`R9` high-Z `VBUS` pull-down vulnerable to Schottky leakage; `U16` antenna over FR-4 with < 2.5 mm side clearance; `U12` boost `B.Cu` ground-plane cuts & narrow power traces; `QMI8658A` `SA0` floating |
| **3. JLCPCB Cost & DFM/DFA** | **7** | Double-sided SMT + `0.40 mm` BGA pitch both force **Standard PCBA**; 0 fiducials & 21 parts within 1–3 mm of edge (needs breakaway rails); 1 rogue `0.20 mm` drill via; `LED1–LED8` footprint marked `through_hole`; `17 Extended Parts` (\$51 fees — \$9–\$15 immediate Basic swaps); low-stock parts (`SW3`: 60, `U12`: 356); high-risk CPL rotations (`LED1–LED8` on `B.Cu`, `U2` 45° BGA, `U14`, `U6`) |
| **4. Minor / Best-Practice** | **7** | ERC/DRC cleanup (`U1` duplicate empty pins, `PWR_FLAG`, NC flags, stale `R15` PCB value `8.2k` vs `15k`, stale `F.SilkS` manual text); unstitched GND islands (noted per your stitching plan); `VBUS` cap `14.7 µF` > 10 µF USB spec; 4 caps shared across 8 LEDs; no battery NTC; `GPIO9` weak pull-up margin; `U16` UART debug pads |

---

## 0. Triage of Existing KiCad ERC & DRC Errors

### ERC Triage (8 Errors, 264 Warnings)

| Category | Count | Designator / Net | Verdict | Analysis & Fix |
| :--- | :---: | :--- | :--- | :--- |
| `duplicate_pins` | 1 | `U1` (`GT-USB-7010ASV`), empty pin `""` on `GND` & `VBUS` | **Harmless on PCB, Fix Symbol** | `assets/USB-C/GT-USB-7010ASV.kicad_sym` defines 4 unnumbered phantom pins (`number ""`) for `GND`, `VBUS`, `D+`, `D-` alongside the real numbered pins (`A1B12`, `B1A12`, `A4B9`, `B4A9`, `A6/B6`, `A7/B7`). They do not map to PCB pads, but they mask real ERC checks. Delete the 4 unnumbered pins from the symbol. |
| `pin_not_connected` | 3 | `U14.4` (`INT1`), `U16.11` (`RXD`), `U16.12` (`TXD`) | **Harmless (Missing NC Flags)** | Intentionally unused (native USB on `IO18/19` handles flashing). Add KiCad No-Connect (`X`) flags, or route `U16.11/12` to test pads for UART recovery. |
| `power_pin_not_driven` | 4 | `#PWR05` (`+3.3V`), `#PWR06` (`VDD`), `#PWR09` (`5V`), `#PWR024` (`VBUS`) | **Harmless (Symbol Pin Types)** | Custom IC symbols (`U1`, `U4`, `U12`) mark power outputs as `unspecified` instead of `power_out`. Add `PWR_FLAG` symbols on `+3.3V`, `VDD`, `5V`, `VBUS` (and fix `U4.5`/`U12.5` pin types). |
| `four_way_junction` | 2 | Schematic junctions @ `(118.11, 158.75)` & `(205.74, 151.13)` | **Warning — Clean Up** | Stagger T-junctions to avoid ambiguous schematic connections. |
| `lib_symbol_mismatch` | 2 | `Q1` (`2N7002`), `T1` (`SI2301CDS-T1-GE3`) | **Warning — Sync** | Update symbols from project library so pin mappings stay locked. |
| `pin_to_pin` / `lib_*` | 260 | `94 pin_to_pin`, `122 lib_symbol_issues`, `44 footprint_link_issues` | **Benign CI Config Noise** | Caused by `unspecified` pin types in EasyEDA-imported symbols and KiCad stock library paths not mounted in headless CI. |

### DRC Triage (17 Rule Errors + 1 Unconnected + 2 Parity Warnings)

| Category | Count | Items | Verdict | Analysis & Fix |
| :--- | :---: | :--- | :--- | :--- |
| `unconnected_items` | **1** | `C23` Pad 2 (`+3.3V`) @ `(73.47, 118.50)` | **CRITICAL BLOCKER** | `C23` (`2.2 µF` magnetometer bypass cap) is electrically open on `+3.3V`! See **C-3**. |
| `hole_clearance` (pads) | **4** | `U1` pads `A1B12`, `B1A12` (`0.175 mm`), `A4B9`, `B4A9` (`0.210–0.214 mm`) vs `U1` NPTH holes (`0.65 mm`) | **GENUINE DFM BLOCKER** | Board rule is `0.250 mm`; JLCPCB 2-layer minimum NPTH-to-copper is **`0.20 mm`**. `A1B12`/`B1A12` (`0.175 mm`) violate JLCPCB's drill breakout spec. See **C-5**. |
| `hole_clearance` (tracks) | **4** | `VBUS` `F.Cu` tracks (`0.204–0.230 mm`) vs `U1` NPTH holes | **FIX ROUTING** | Reroute `VBUS` feed outward around `U1` NPTH pegs to achieve ≥ `0.25 mm` clearance. |
| `clearance` | **1** | `VBUS` `F.Cu` track vs `U1.B8` (`SBU2`) (`0.174 mm` vs `0.200 mm` rule) | **FIX ROUTING** | Acceptable to JLCPCB (`≥ 0.10 mm`), but easily pushed back to ≥ `0.20 mm` when rerouting `VBUS` at `U1`. |
| `courtyards_overlap` | **8** | `C13/R9`, `R11/R10`, `Q1/L1`, `Q1/R6`, `L1/C15`, `R15/D4`, `U6/R12`, `D2/C26` | **TIGHT — NUDGE FOR DFA** | Measured pad-to-pad gaps are `0.50–1.40 mm` (no physical copper short), so none are hard collisions, but `C13/R9` (`0.55 mm`), `R11/R10` (`0.50 mm`), `Q1/R6` (`0.55 mm`), and `L1/C15` (`0.50 mm`) leave minimal pick-and-place/rework margin; `U6/R12` should be checked against the `HCZZ0014-2` mating plug housing. Nudge apart by `0.3–0.5 mm`. |
| `schematic_parity` | **2** | `R15` value (`15k` sch vs `8.2k` PCB); `D1` missing `JLCPCB Part #` (`C2286` sch vs `C12624` PCB) | **GENUINE BOM/DESIGN BUG** | `D1` mismatch silently injected an Extended green LED (`C12624`) that will not illuminate on 3.3 V and costs \$3 extra! See **H-3**. Update PCB from schematic (`F8`). |

---

## 1. Critical / Showstoppers (Will Not Boot, Hardware Failure, or Unmanufacturable)

### [C-1] `ESP32-C3` Strapping Pin `GPIO2` Pulled LOW by Battery Voltage Divider — Fails to Boot on USB & Marginal on Battery
- **Designators / Nets:** `U16` (Pin 16, `IO2`), `R1` (`220 kΩ`), `R4` (`330 kΩ`), `C20` (`10 nF`), Net `Net-(U16-IO2)`, `VDD`
- **Evidence:**
  - Per the **ESP32-C3 Datasheet (Section 2.4, Strapping Pins — Boot Mode Control)**, **`GPIO2` MUST be HIGH (`1`, $V_{IH} \ge 0.75 \times V_{DD3P3} = 2.475\text{ V}$)** at reset release for **both SPI Boot and Joint Download Boot**. `GPIO2` has no internal pull-up during reset.
  - **USB-only / `SW3` OFF / No Battery (Guaranteed Failure):** When USB (`VBUS = 5 V`) powers the board with `SW3` OFF or no battery attached, `T1` (`SI2301`) is OFF and `VDD = 0 V`. `R1` (`220 kΩ` to `VDD`) and `R4` (`330 kΩ` to `GND`) pull `GPIO2` directly to **`0 V` through `132 kΩ`**. The ESP32-C3 latches `GPIO2 = 0` at reset and **cannot boot or enter USB Download Mode**.
  - **Battery-Powered (Violates $V_{IH}$ Spec):** Even with `SW3` ON, the divider ratio is $330 / (220 + 330) = 0.60$:
    - At nominal LiPo ($3.7\text{ V}$): $V_{\text{GPIO2}} = 2.22\text{ V} < 2.475\text{ V}$ ($V_{IH,\min}$)
    - At low LiPo ($3.2\text{ V}$): $V_{\text{GPIO2}} = 1.92\text{ V}$ (deep in undefined/LOW region)
    - At full LiPo ($4.2\text{ V}$): $V_{\text{GPIO2}} = 2.52\text{ V}$ (only 45 mV margin)
- **Concrete Fix:**
  1. Move the battery voltage divider (`R1`, `R4`, `C20`) off `U16.16` (`IO2`) onto a **non-strapping ADC1 pin** — specifically `U16.15` (`IO3` / `ADC1_CH3`), `U16.17` (`IO1`), or `U16.18` (`IO0`).
  2. Connect a **`10 kΩ` pull-up resistor** (Basic `C25804`, already on BOM) from `U16.16` (`IO2`) to `+3.3V` (and if you still need 7 GPIOs on `J1`/`J2`, expose `IO2` only with a pull-up and document that external loads must not pull it LOW at boot).

---

### [C-2] `ESP32-C3` Strapping Pin `GPIO8` Has No Pull-Up & Connects to `QMI8658A INT2` — Breaks Download Mode
- **Designators / Nets:** `U16` (Pin 7, `IO8`), `U14` (Pin 9, `INT2`), Net `GPIO8`
- **Evidence:**
  - Per the **ESP32-C3 Datasheet (Section 2.4, Strapping Pins)**, entering **Joint Download Boot** (`SW1` holding `GPIO9 = 0` during reset) strictly requires **`GPIO8 = 1`**. Unlike `GPIO9`, `GPIO8` has **no internal pull-up** during reset.
  - Per the **QMI8658A Datasheet (Section 6, Interrupts)**, `INT2` defaults to **High-Z** after power-on reset (`CTRL1.bit4 = 0`), leaving `GPIO8` **completely floating** during cold boot. Worse, if firmware enables `INT2` in push-pull mode (`CTRL1.bit4 = 1`, idle LOW) and the user presses `BOOT` (`SW1`) + `RESET` (`SW2`) for a warm re-flash, `U14` actively drives `GPIO8 = 0`, permanently locking the chip out of Download Mode until power-cycled.
- **Concrete Fix:**
  1. Add a **`10 kΩ` pull-up resistor** (Basic `C25804`) from `GPIO8` (`U16.7`) to `+3.3V`.
  2. Either disconnect `U14.9` (`INT2`) from `GPIO8` (move `INT2` to an unused/non-strapping GPIO, or keep `U14` polled over I2C), OR add a `1 kΩ` series resistor between `U14.9` and `GPIO8` and ensure firmware only uses open-drain / active-high `INT2` (and resets `QMI8658A` before reboot).

---

### [C-3] Unconnected `+3.3V` Pad on Magnetometer Bypass Capacitor `C23` (`2.2 µF`) — Breaks `MMC5603NJ` SET/RESET
- **Designators / Nets:** `C23` (Pad 2, `(73.475, 118.500)`), `U2` (`MMC5603NJ` Pin B1 `VDD`), Net `+3.3V`
- **Evidence:**
  - **KiCad DRC (`unconnected_items`):** `Missing connection between items: Pad 2 [+3.3V] of C23 on F.Cu — Track [+3.3V] on F.Cu`. `C23` is physically placed next to `U2`, but its `+3.3V` pad is completely open-circuited.
  - Per the **MEMSIC MMC5603NJ Datasheet (Power Supply & SET/RESET Operation)**, the AMR sensor drives a **high-current 375 ns internal SET/RESET pulse** through on-chip coils to clear offset/residual magnetization and explicitly requires a **$\ge 2.2\text{ }\mu\text{F}$ low-ESR local bypass capacitor** right at `VDD` (`B1`)–`VSA` (`A1`). Without `C23` connected, the `0.12 mm` `+3.3V` trace inductance causes severe supply droop during SET/RESET, resulting in corrupted heading/offset readings or sensor brownout.
- **Concrete Fix:** Connect `C23` Pad 2 directly to `U2.B1` (`VDD`) and the `+3.3V` rail with a short, wide (`≥ 0.3 mm`) trace, and connect `C23` Pad 1 directly to `U2.A1` (`VSA`) and `GND` with a local via (after relocating `U2` per **H-1**).

---

### [C-4] Main Power Slide Switch `SW3` Severely Under-Rated (300 mA / 4 V) on > 800 mA / 4.2 V Battery Path & Critically Low Stock
- **Designators / Nets:** `SW3` (`K3-1296S-E1`, LCSC `C128955`), Nets `+BATT`, `VDD`
- **Evidence:**
  - `SW3` is wired directly in series with the entire battery discharge path (`+BATT` → `SW3.2` → `SW3.1` → `VDD`), feeding both `U12` (`MCP1640` 5V boost) and `T1`/`U4` (`3.3V` LDO → ESP32-C3 + sensors).
  - **Electrical Overload:** `K3-1296S-E1` (`C128955`) is rated for only **300 mA and 4 V DC**.
    - Fully charged 1S LiPo voltage is **4.20 V** (exceeds 4 V rating).
    - Peak load current: ESP32-C3 Wi-Fi TX burst (**345 mA** per datasheet) + `MCP1640` boost input current for 8 × `WS2812B-2020-V6` LEDs (at 3.7 V → 5.07 V, 85% efficiency, 300 mA LED load = **~485 mA** average, **800 mA** inductor peak current limit) = **~830 mA combined average / > 1.1 A peak** — nearly **3×–4× the switch's 300 mA contact rating**! Plus capacitive inrush into `C15` + `C14` + `C24` + `C2` + `C16` upon turn-on will rapidly arc and weld/oxidize the silver contacts.
  - **Supply Chain Blocker:** JLCPCB stock for `C128955` is only **60 pcs** (`bom-priced.json` already flags `insufficient_lines: 1` at Qty 100).
- **Concrete Fix (Two Options):**
  - **Option A (Best — Zero Current Through Switch):** Use a miniature high-stock slide switch (e.g., `SS-12D00G3` / `MSK-12C02`) to drive the gate of a low-$R_{DS(\text{on})}$ P-MOSFET high-side load switch (reuse **`SI2301CDS-T1-GE3` (`C10487`, Basic, 3.1 A, already on BOM!)** with a `100 kΩ` gate pull-up to `+BATT`). The switch only carries ~40 µA and can never weld or drop voltage.
  - **Option B (Direct Switch Replacement):** Replace `SW3` with an SMD slide switch rated **≥ 1 A, ≥ 12 V DC** with high JLCPCB stock (≥ 10k pcs).

---

### [C-5] Untented Via-in-Pad on `U16` (`ESP32-C3`) & Passive Pads + `U1` (`USB-C`) NPTH Clearance Violation (`0.175 mm`)
- **Designators / Nets:** `U16.3` (`GPIO4`), `U16.4` (`GPIO5`), `U16.8`, `C4.2`, `C15.2`, `C25.1`, `C26.1/2`, `J2.6`, `L1.2`; `U1` (`GT-USB-7010ASV`) Pads `A1B12`, `B1A12`, `A4B9`, `B4A9`
- **Evidence:**
  - **Full Drill-in-Pad (`0.30 mm` drill / `0.60 mm` dia):**
    - `U16.3` (`GPIO4`) @ `(79.80, 113.46)` has a via dead-on the SMD pad at `(79.30, 113.46)` (`inside = True`).
    - `U16.4` (`GPIO5`) @ `(81.30, 113.46)` has a via dead-on the SMD pad at `(80.80, 113.50)` (`inside = True`).
  - **Partial Drill-in-Pad (drill hole cuts into SMD pad copper edge, `edge_dist < 0.15 mm`):**
    - `C4.2` (`0.075 mm`), `C26.1` (`0.079 mm`), `J2.6` (`0.090 mm`), `C26.2` (`0.099 mm`), `L1.2` (`0.100 mm`), `U16.8` (`0.106 mm`), `C25.1` (`0.125 mm`), `C15.2` (`0.137 mm`).
  - **Impact:** On a 2-layer JLCPCB board without costly **POFV (epoxy-filled & copper-capped vias)**, open vias intersecting SMD pads wick solder paste down the barrel during reflow — causing **starved/open joints on the I2C lines (`U16.3/4`) and tombstoning on 0603 capacitors (`C4`, `C15`, `C25`, `C26`)**.
  - **USB-C NPTH Breakout (`U1`):** Four DRC `hole_clearance` errors show `U1` SMD pads `A1B12` (`0.1750 mm`) and `B1A12` (`0.1751 mm`) are below **JLCPCB's 2-layer minimum NPTH-to-copper clearance of `0.20 mm`** (recommended `0.25 mm`). Drill wander can clip the `GND` pads.
- **Concrete Fix:**
  1. Pull every signal/GND via out of SMD pads so there is at least **`0.20–0.25 mm` solder mask dam** between the SMD pad edge and via pad edge (short `0.20 mm` stub from pad to via).
  2. For `U1` (`GT-USB-7010ASV`), trim the inner length of SMD pads `A1B12`/`B1A12` (and `A4B9`/`B4A9`) by `0.10–0.15 mm` away from the `0.65 mm` NPTH locating pegs (verify against the `GT-USB-7010ASV` datasheet land pattern), and reroute the `VBUS` traces around the pegs to restore ≥ `0.25 mm` hole clearance and ≥ `0.20 mm` clearance to `B8` (`SBU2`).

---

## 2. High Risk / Functional Issues

### [H-1] Magnetometer (`U2` `MMC5603NJ`) Placed in Extreme RF, Current-Burst & Ferromagnetic Interference Zone
- **Designators / Nets:** `U2` (`MMC5603NJ` @ `(72.22, 116.08)`), `U16` (`ESP32-C3-WROOM-02`), `C23`, `D1`, `C1`, `C2`, `LED1`
- **Evidence:**
  - `U2` is placed in the bottom-left corner of the PCB, directly adjacent to the worst magnetic & RF aggressors on the board:
    - **`2.37 mm`** from the edge of `U16`'s 2.4 GHz PCB antenna (`Y = 113.71 mm`) — both degrading RF radiation and injecting strong RF near-field into the AMR bridge.
    - **`5.27 mm`** from `U16.1` (`3V3` supply pin) and `C1`/`C2` (`5.3–5.4 mm`) carrying **345 mA Wi-Fi TX current bursts**, plus **~4–5 mm** from `U16`'s **ferromagnetic steel RF shield can** (creates large permanent hard-iron/soft-iron heading distortion).
    - **`2.31 mm`** from `C23` (0402 MLCC with **ferromagnetic nickel barrier terminations**) and **`3.54 mm`** from `D1`.
    - **`11.47 mm`** from `LED1` and the `B.Cu` 5V LED power bus (up to 350 mA dynamic PWM current).
  - **ENIG Nickel Barrier Layer Impact:** Note that solder-masked copper planes do **not** receive ENIG plating, so only **exposed pads and untented vias** carry the electroless nickel barrier (~3–5 µm medium-P Ni, which is mildly ferromagnetic/paramagnetic). However, `U2`'s own 4 BGA pads and adjacent exposed SMD pads (`C23`, `D1`) sit within 0.4–3.5 mm of the AMR die, adding static hard-iron offset (calibratable if stable, but sensitive to magnetization after exposure to strong external magnets — e.g., magnetic USB cables or handspinner steel bearings!). Note also the **central bearing cutout** (`Ø ~22 mm` at the board center): if a **ferromagnetic steel 608 bearing** is pressed into the center hole, its magnetic distortion dominates within ~15–20 mm, whereas a **ceramic (`ZrO2`/`Si3N4`) or non-magnetic bearing** is essential for accurate magnetometer operation.
- **Concrete Fix:**
  1. Relocate `U2` (`MMC5603NJ`) away from `U16`'s antenna/shield can and away from high-current switching loops (`U12`/`L1`, `U5`, `LED1–LED8`) — e.g., to a quiet board edge pocket (such as the upper-middle/right quiet area far from `L1` and `U16`, maintaining **≥ 15 mm** from `U16` shield/antenna, **≥ 15 mm** from `L1`, and **≥ 5 mm** from high-current traces).
  2. Use a **non-magnetic ceramic/brass bearing** if magnetometer heading is needed during spinning; tent all vias within 5 mm of `U2`; use a non-magnetic MLCC (or place `C23` ≥ 3 mm away with tight differential return trace, or accept static soft-iron calibration if using standard Ni-termination MLCC).

---

### [H-2] Boost Inductor `L1` (`MLP2520S4R7MT0S1`) Is a Multilayer Chip Inductor Unsuitable for `MCP1640` 800 mA Peak Currents
- **Designators / Nets:** `L1` (`4.7 µH`, `MLP2520S4R7MT0S1`, LCSC `C91237`), `U12` (`MCP1640T-I/CHY`), Net `Net-(U12-SW)`
- **Evidence:**
  - `MCP1640` has a **typical `800 mA` peak input switch current limit** (`MCP1640` Datasheet, Electrical Characteristics & Section 5.4 Inductor Selection). Microchip specifies that inductor saturation current $I_{sat}$ must exceed peak switch current (`> 1.0–1.2 A`) without > 20–30% inductance collapse.
  - `MLP2520S4R7MT0S1` (TDK `1008` multilayer ferrite chip inductor) only specifies a **thermal rated current of `1.0 A` ($\Delta T = 40^\circ\text{C}$)** and **does not specify an $I_{sat}$ rating**. Multilayer ferrite chip inductors exhibit steep saturation roll-off well below their thermal rating (often collapsing > 50% by `400–600 mA`), causing runaway peak current spikes, severe ripple, efficiency drop, and thermal shutdown of `U12` when driving 8 × `WS2812B` LEDs.
- **Concrete Fix:** Replace `L1` with a **shielded wire-wound power inductor** (`4.7 µH`, `DCR ≤ 150 mΩ`, explicit **$I_{sat} \ge 1.2–1.5\text{ A}$**) such as an **NR3015** (`3.0 × 3.0 × 1.5 mm`, e.g., `CKCS3015-4.7uH/M` or Sunlord `SWPA3015S4R7MT`, $I_{sat} \approx 1.25–1.5\text{ A}$) or **VLS252012** (`2.5 × 2.0 mm` shielded wire-wound). Shielding also minimizes stray magnetic fields toward `U2`.

---

### [H-3] Power LED `D1` (`KT-0603G`, `C12624`) Will Barely Light / Stay Dark on `+3.3V` & Has Schematic/PCB BOM Conflict
- **Designators / Nets:** `D1` (`LED_0603`), `R7` (`10 kΩ`), Net `+3.3V`, `Net-(D1-A)`
- **Evidence:**
  - Schematic assigns `D1` `JLCPCB Part # = C2286` (Red 0603 LED, **Basic**, $V_F \approx 1.8–2.4\text{ V}$), but the PCB footprint retains `LCSC Part # = C12624` (`KT-0603G` Green 0603 LED, **Extended** — adding a \$3 feeder fee!), which the CI BOM pipeline exported into `bom-priced.json`!
  - Per `KT-0603G` (`C12624`) specs, $V_F = 3.1\text{ V}$ typical (up to $3.4\text{ V}$ max). Powered from `+3.3V` through `R7 = 10 kΩ`:
    $$I_{\text{LED}} = \frac{3.3\text{ V} - 3.1\text{ V}}{10\text{ k}\Omega} = 20\text{ }\mu\text{A} \quad (\text{or } 0\text{ }\mu\text{A if } V_F \ge 3.3\text{ V})$$
    The LED will be invisible in normal lighting or completely OFF.
  - Similarly, `D4` (`KT-0603R`, charge LED on `VBUS` through `R16 = 10 kΩ`) runs at $(5.0 - 2.0)/10\text{k} = 0.3\text{ mA}$ (very dim, though visible indoors).
- **Concrete Fix:**
  1. Synchronize `D1` to **`C2286`** (Red 0603 **Basic**, already used for `D4`, saves **\$3.00** feeder fee!), or pick a low-$V_F$ yellow-green (`~2.0 V`) Basic LED if green is desired.
  2. Change `R7` (and optionally `R16`) from `10 kΩ` to **`1 kΩ–2.2 kΩ`** (or reuse Basic `4.7 kΩ` / `5.1 kΩ` already on BOM for a subtle ~0.25–0.6 mA indicator) so `D1` draws ~0.5–1.3 mA reliably.

---

### [H-4] Exposed User Headers (`J1`, `J2`): Off-by-One Silkscreen Pin Labels, Adjacent Unprotected `5V` Rail, and Shared I2C Bus
- **Designators / Nets:** `J1` (Pins 1–6), `J2` (Pins 1–6), `U16` (`IO0`, `IO1`, `IO3`, `IO4`, `IO5`, `IO6`, `IO7`, `IO10`)
- **Evidence:**
  - **Pin Numbering Mismatch (Firmware Trap):**
    - `J1.6` is labeled **`GPIO1`** on `B.SilkS` and schematic net `GPIO1`, but connects to `U16.18` = **`ESP32-C3 GPIO0`**!
    - `J1.5` is labeled **`GPIO2`** on `B.SilkS` and schematic net `GPIO2`, but connects to `U16.17` = **`ESP32-C3 GPIO1`**!
    - Net `GPIO0_LEDs` connects to `U16.10` = **`ESP32-C3 GPIO10`** (not `GPIO0`).
  - **5V Destruction Hazard & Zero ESD / Current Limiting:**
    - `J1.3` (`5V`, unfused) is placed immediately adjacent (`2.54 mm` pitch) to `J1.4` (`GPIO3`, **3.3 V max, non-5V-tolerant** per ESP32-C3 Abs Max `VDD + 0.3 V = 3.6 V`) and `J1.2` (`+3.3V`). A single slipped multimeter probe or misaligned header shorts `5V` into `3.3V`/`GPIO3`, instantly destroying `U16`, `U14`, and `U2`.
    - None of the 7 exposed GPIOs or USB `D+/D-` (`U1` → `U16.13/14`) have ESD TVS protection or series current-limiting resistors.
  - **Unisolated Onboard I2C Bus (`J2.1/J2.2`):** `GPIO4` (`SCL`) and `GPIO5` (`SDA`) go directly to `J2.1/J2.2` without silkscreen `SCL`/`SDA` markings or isolation. External user circuits or accidental GPIO reconfiguration will lock up both the IMU (`U14`) and magnetometer (`U2`).
- **Concrete Fix:**
  1. Correct `B.SilkS` and schematic net names to match actual ESP32-C3 GPIOs (`J1.6 = IO0`, `J1.5 = IO1`, `J1.4 = IO3`, `J2.1 = IO4/SCL`, `J2.2 = IO5/SDA`, `LEDs = IO10`).
  2. Reorder `J1` pins so `5V` is separated from `3.3V` and `GPIO` by **`GND`** (e.g., `5V | GND | 3.3V | IO3 | IO1 | IO0`).
  3. Add **`100–330 Ω` series protection resistors** on exposed GPIOs (except I2C, or ≤ 100 Ω on I2C) and a low-capacitance USB ESD array (e.g., **`USBLC6-2SC6`**, `C7519` Basic/low-cost) on `U1` `D+/D-/VBUS`.

---

### [H-5] `ESP32-C3-WROOM-02` (`U16`) Antenna Over Solid FR-4 & Violated Side Keep-Out Zone
- **Designators / Nets:** `U16` (`ESP32-C3-WROOM-02-N4` @ `(82.80, 104.71)`), `U2`, `C23`, `D1`, `C1`, `C2`, `C20`, `R1`, `R4`, Net `GPIO0_LEDs`
- **Evidence:**
  - While the designer correctly cleared `F.Cu`/`B.Cu` ground pours directly underneath the PCB antenna (`X = 69.7–75.7 mm, Y = 95.7–113.7 mm`), three Espressif Hardware Design Guideline rules are violated:
    1. **No Edge Overhang / No FR-4 Cutout:** `U16` ends at `X = 69.70 mm` while the PCB edge is at `X = 69.66 mm`. The entire 2.4 GHz PCB antenna sits over `1.6 mm` FR-4 ($\varepsilon_r \approx 4.5$), detuning its resonant frequency downward and reducing radiated efficiency by ~3–6 dB.
    2. **Side Clearance < 2.5 mm (Spec: ≥ 15 mm):** Copper pours and components (`U2` at `2.37 mm`, `C23`, `D1`, `R1`, `R4`, `C20`) tightly flank both sides of the antenna along `Y < 95.7 mm` and `Y > 113.7 mm`.
    3. **Trace/Via Intrusion at Feed Edge:** `GPIO0_LEDs` (`F.Cu`/`B.Cu` + via @ `(76.30, 104.03)`) runs immediately at the antenna/shield boundary.
- **Concrete Fix:**
  1. Shift `U16` left by `~6 mm` so the PCB antenna **overhangs the left edge** of the PCB (or mill a rectangular `Edge.Cuts` slot directly beneath the antenna if mechanical outer length is fixed at `92.5 mm`).
  2. Move `U2`, `C23`, `D1`, `R7`, `C20`, `R1`, `R4` out of the left-end antenna flanks and pull `F.Cu`/`B.Cu` ground pours back at least `5–10 mm` (ideally 15 mm) from the antenna sides. Reroute `GPIO0_LEDs` on the inner (`+X`) side of `U16`.

---

### [H-6] High-Impedance `VBUS` Pull-Down (`R8 || R9 = 50 kΩ`) Vulnerable to Schottky Reverse Leakage — Risk of False Boost/LDO Cutoff
- **Designators / Nets:** `R8` (`100 kΩ`), `R9` (`100 kΩ`), `D2` (`B5819W`), `D3` (`B5819W`), `Q1` (`2N7002`), `T1` (`SI2301`), Net `VBUS`
- **Evidence:**
  - When running on battery (USB unplugged), `VBUS` is held LOW by `R8 || R9 = 50 kΩ` so `Q1` stays OFF (enabling `U12` 5V boost) and `T1` stays ON (passing `VDD` to `U4` 3.3V LDO).
  - Both `D2` (`5V → VBUS`) and `D3` (`U4.VIN → VBUS`) are `B5819W` (`1 A, 40 V`) Schottky diodes, whose reverse leakage current rises exponentially with temperature (from a few µA at 25°C to **100–500 µA at 70–85°C**).
  - At just **`30–40 µA` combined reverse leakage**, $V_{\text{VBUS}} = 40\text{ }\mu\text{A} \times 50\text{ k}\Omega = 2.0\text{ V}$, which exceeds **`Q1` (`2N7002`) $V_{GS(\text{th}),\min}$ (`1.0–1.5 V`)** — prematurely shutting down the 5V boost rail and reducing `T1`'s gate overdrive (`|V_GS|`), causing 3.3V brownouts when warm!
  - Additionally, `R8` and `R9` are electrically redundant (both simply connect `VBUS` to `GND`).
- **Concrete Fix:** Remove one resistor (`R8` or `R9`) and replace the remaining one with **`10 kΩ`** (Basic `C25804`, already on BOM). This lowers the node impedance 5× (requiring `> 100 µA` to reach even `1.0 V`) while drawing only `0.5 mA` when USB is plugged in (0 µA on battery).

---

### [H-7] `U12` (`MCP1640`) Feedback Divider Impedance (`1.5 MΩ / 470 kΩ`), `WS2812B-V6` Logic Margin, & `B.Cu` Ground Plane Splits
- **Designators / Nets:** `U12` (`MCP1640T-I/CHY`), `R11` (`1.5 MΩ`), `R10` (`470 kΩ`), `C16` (`10 µF`), `LED1`–`LED8`, Nets `Net-(U12-VFB)`, `5V`, `VDD`, `+3.3V`
- **Evidence:**
  - **Feedback Divider & WS2812B Logic Margin:**
    - `R11 = 1.5 MΩ` (Extended part `C4172`, \$3 fee!) + `R10 = 470 kΩ` sets $V_{\text{OUT}} = 1.21 \times (1 + 1500/470) = \mathbf{5.07\text{ V}}$ with a very high Thevenin impedance (`358 kΩ`), exceeding Microchip's typical recommendation (`R_BOT ≈ 100–309 kΩ`) and making `VFB` susceptible to flux contamination and switching noise.
    - Per the **`WS2812B-2020-V6` Datasheet**, $V_{IH,\min} = 0.55 \times V_{DD}$. At $V_{DD} = 5.07\text{ V}$, $V_{IH,\min} = 2.79\text{ V}$ (plus tolerance up to `5.22 V` → `2.87 V`). While `3.3 V` ESP32-C3 output typically clears `2.79 V`, margin drops sharply under 3.3V LDO dropout on a low battery (`< 3.45 V`) or ringing on the un-terminated `23.3 mm` `GPIO0_LEDs` line.
  - **Boost Switching Loop & Power Trace Widths:**
    - `B.Cu` ground plane directly underneath `U12` (`X = 124–135, Y = 90–97`) is **sliced by `VDD` (`126.5, 93.0 → 127.15, 101.6`) and `5V` (`130.6, 90.78 → 121.87, 90.58`) traces**, breaking the high-frequency return path between `C15.2` (input cap), `U12.2` (`GND`), and `C16.2` (output cap, which sits **`4.30 mm`** away from `U12.5`!).
    - Long, narrow power traces: `5V` (`109.2 mm` total, `64.7 mm` on `B.Cu` at `0.2–0.3 mm`), `VBUS` (`111.5 mm` at `0.2–0.3 mm`), `VDD` (`75.7 mm` at `0.3 mm`), `+3.3V` (`100.2 mm` with `0.12 mm` segments). A `75 mm × 0.3 mm` 1 oz trace has `~125 mΩ` resistance (`~100 mV` drop at 800 mA peak).
- **Concrete Fix:**
  1. Swap `R11` to **`1 MΩ`** (Basic **`C22935`**) and `R10` to **`330 kΩ`** (Basic **`C23137`**, already on BOM!). This sets $V_{\text{OUT}} = 1.21 \times (1 + 1000/330) = \mathbf{4.88\text{ V}}$ (improving `WS2812B-V6` $V_{IH}$ margin to `2.68 V`), lowers feedback impedance by 30%, and **saves \$3.00** in Extended fees!
  2. Add a **`220–330 Ω` series resistor** at `U16.10` (`GPIO0_LEDs`) to damp ringing and protect `LED1.DI` when `5V` is off.
  3. Move `C16` within **`≤ 1.5 mm`** of `U12.5`/`U12.2`, keep `B.Cu` directly beneath `U12`/`L1`/`C15`/`C16` as an **unbroken solid GND island**, and widen `VDD`, `5V`, `VBUS`, and `+3.3V` main trunks to **`0.5–0.8 mm`**.

---

### [H-8] `QMI8658A` (`U14`) Address Pin `SDO/SA0` Left Floating
- **Designators / Nets:** `U14` (Pin 1, `SDO/SA0`), Net `unconnected-(U14-SDO/SA0-Pad1)`
- **Evidence:**
  - Per the **QMI8658A Datasheet**, `SDO/SA0` selects the 7-bit I2C address (`0x6A` when HIGH, `0x6B` when LOW — neither collides with `MMC5603NJ` at `0x30`). While `QMI8658A` includes a weak ~200 kΩ internal pull-up during reset (defaulting to `0x6A`), leaving an address strap pin floating on a noisy Wi-Fi + boost PCB risks intermittent address mis-latching (`0x6B`) during EMI/ESD events.
- **Concrete Fix:** Tie `U14.1` (`SDO/SA0`) explicitly to `+3.3V` (for `0x6A`) or `GND` (for `0x6B`).

---

### [H-9] `U4` (`RT9080-33GJ5`) Dropout & Low-Battery Brownout Margin During Wi-Fi TX Bursts
- **Designators / Nets:** `U4` (`RT9080-33GJ5`), `T1` (`SI2301`), `C2` (`10 µF`), `C24` (`2.2 µF`), Nets `VDD`, `+3.3V`
- **Evidence:**
  - `RT9080-33GJ5` has `~320 mV` typical dropout at `600 mA` (`~185 mV` at `350 mA` ESP32-C3 TX burst), plus `T1` (`SI2301`, `~142 mΩ` → `~50 mV`), `U3` (`XB5350D0`, `45 mΩ` → `~16 mV`), and `0.3 mm` `VDD`/`+3.3V` trace drops (`~100 mV`).
  - Total drop at `350 mA` TX burst is **`~350 mV`**, meaning `+3.3V` begins drooping below `3.3 V` whenever `V_BAT < 3.65 V`, and hits ESP32-C3 minimum supply (`3.0 V`) around `V_BAT ≈ 3.35–3.40 V` (well above `XB5350D0`'s `2.9 V` UVLO, leaving ~15–20% of the 120 mAh battery unusable under Wi-Fi load).
- **Concrete Fix:** Keep `RT9080-33GJ5` (good low-$I_q$ 600 mA LDO), widen `+BATT`/`VDD`/`+3.3V` traces to `≥ 0.6 mm`, fix `SW3` (**C-4**), and increase bulk capacitance at `U16.1` (`C2`) to `22 µF` (or two `10 µF` Basic `C19702` in parallel) to ride through short 345 mA Wi-Fi TX bursts.

---

## 3. JLCPCB Cost & DFM/DFA Optimizations

### [D-1] Economic vs. Standard PCBA Eligibility — TWO Independent Disqualifiers Force Expensive Standard PCBA
- **Designators / Features:**
  1. **Double-Sided SMT Placement:** 53 components on `F.Cu` + 12 components (`LED1–LED8`, `C5`, `C7`, `C9`, `C11`) on `B.Cu`.
  2. **Sub-0.50 mm BGA Pitch:** `U2` (`MMC5603NJ`, `FLIPCHIP-4_L0.8-W0.8-R2-C2-P0.40-TL`) has **`0.40 mm` ball pitch** and **`0.20 mm` pad diameter**.
- **Evidence (JLCPCB PCBA Capabilities):**
  - **Economic PCBA** strictly requires: 2-layer (or 4/6-layer), `1.6 mm` thickness, Green solder mask, **Single-Sided SMT placement only**, `≥ 0402` passives, and **BGA pitch `≥ 0.50 mm`**.
  - Both double-sided assembly and the `0.40 mm` BGA force **Standard PCBA** (adding ~$25–$40+ in Standard setup, double-sided reflow, SPI/X-ray inspection, and mandatory edge-rail panelization fees).
  - Furthermore, `0.20 mm` BGA pads sit at the **absolute lower edge** (`0.20–0.25 mm`) of JLCPCB's ENIG BGA capability; with `pad_to_mask_clearance = 0` (`NSMD` pads), solder mask web between balls is `0.20 mm` (borderline; JLCPCB typically clips/removes thin mask bridges under `0.10 mm` after expansion).
- **Concrete Cost-Saving Path Back to Economic PCBA:**
  1. **Magnetometer Swap:** Replace `MMC5603NJ` (`0.40 mm` BGA) with a **≥ 0.50 mm pitch LGA/QFN** magnetometer such as **`QMC5883P`** (`LGA-16`, `0.50 mm` pitch, cheap & stocked on LCSC), **`LIS2MDL`** (`LGA-12`, `0.50 mm` pitch), or **`MMC5983MA`** (`LGA-16`, `0.50 mm` pitch) — this also eliminates BGA X-ray risk AND removes the strict ENIG requirement (allowing **Lead-Free HASL** if desired, saving another ~$15–$20 on bare PCB fab AND eliminating ENIG nickel near the magnetometer!).
  2. **Single-Sided SMT Option:** If the 8 back-side RGB LEDs (`LED1–LED8` + 4 caps) are essential on `B.Cu` for the handspinner POV effect, either:
     - Order **Economic Single-Sided PCBA (Top only)** from JLCPCB and hand-reflow the 8 `WS2812B-2020-V6` + 4 caps on Bottom (saves ~$30+ on prototypes), **OR**
     - Use **reverse-mount SMD LEDs** (top-assembled firing through PCB cutouts — note WS2812B reverse-mount variants like `SK6812-SIDE` / `WS2812B-2020` cutout tricks exist, though manual reflow of 12 Bottom parts is simpler for small batches).

---

### [D-2] Missing Fiducial Markers & 21 Components Too Close to Board Edge (Standard PCBA Rail Requirement)
- **Designators / Locations:** Entire PCB (`0` fiducials); 21 `F.Cu` components within `1.06–2.97 mm` of `Edge.Cuts` (closest: `C19` @ `1.06 mm`, `C15` @ `1.22 mm`, `R7` @ `1.23 mm`, `R6` @ `1.52 mm`, `D4` @ `1.66 mm`, `C24` @ `1.68 mm`, `C23` @ `1.96 mm`, `SW1/SW2/U4/D1` @ `1.98 mm`)
- **Evidence (JLCPCB PCBA Capabilities):**
  - Standard PCBA (and any board with fine-pitch BGA/LGA ≤ 0.50 mm pitch like `U2` and `U14`) requires **at least 3 asymmetric global fiducials** (`1.0 mm` copper pad + `2.0 mm` solder mask opening) on **every populated side** (`F.Cu` and `B.Cu`).
  - JLCPCB SMT conveyor rails require **≥ 5.0 mm component-free edge clearance** on two opposing parallel edges; because components sit `1.06–2.5 mm` from all four edges on a rounded-corner outline, you **must enable "Add Edge Rails" (5 mm breakaway tabs + tooling holes + fiducials)** at JLCPCB checkout (or panelize with V-cut/mouse-bite rails).
- **Concrete Fix:** Add **3 × `Fiducial_1mm_Mask2mm`** footprints on `F.Cu` and **3** on `B.Cu` (asymmetric triangle), pull `C19`, `C15`, `R7`, `R6`, `D4`, `C24` inward to ≥ `2.0 mm` from `Edge.Cuts` where possible, and select **5 mm edge rails** when ordering PCBA.

---

### [D-3] Single Rogue `0.20 mm` Drill Via on a 2-Layer Board (`GPIO8`)
- **Designators / Locations:** Via @ `(96.121, 104.493)` on net `GPIO8` (`dia = 0.45 mm`, `drill = 0.20 mm`, annular ring `0.125 mm`)
- **Evidence:**
  - All other **80 vias** on the board are standard `0.60 mm` dia / `0.30 mm` drill (`0.15 mm` annular ring, zero surcharge on JLCPCB 2-layer).
  - Using a single `0.20 mm` drill via (`0.45 mm` pad) on a 2-layer JLCPCB board can trigger a **small-via fabrication surcharge** (2-layer no-fee standard minimum drill is `0.30 mm` / `0.50–0.60 mm` dia; `0.15–0.20 mm` is standard on 4+ layers).
- **Concrete Fix:** Change the single `GPIO8` via at `(96.121, 104.493)` to **`0.60 mm` dia / `0.30 mm` drill** (nudge ~0.2 mm away from `U14` pads if needed).

---

### [D-4] `WS2812B-2020-V6` Footprint Marked `through_hole` Instead of `smd`
- **Designators / File:** `LED1`–`LED8`, `assets/RGB_LED/WS2812B-v6-2020.pretty/LED-SMD_4P-L2.2-W2.0-P1.00_WS2815C-2020-4P.kicad_mod` (Line 2: `(attr through_hole)`)
- **Evidence:** All 4 pads are `smd`, yet the footprint attribute is set to `through_hole`, which forced `cpl_smd_only: false` in `ci/config.yml` and causes KiCad/pick-and-place parsers to misclassify `LED1–LED8`.
- **Concrete Fix:** Change `(attr through_hole)` to `(attr smd)` in the footprint and update `LED1–LED8` on the PCB.

---

### [D-5] BOM Cost Optimization — 17 Extended Parts (\$51.00 Feeder Fees!) With Easy Basic Swaps
At Qty 1–5 boards, **Extended part feeder fees (\$51.00) exceed the total cost of all components (\$45.46 for 5 boards)**!

| Current Ref(s) | Current LCSC (Type) | Issue / Fee | Recommended Swap / Consolidation | Savings / Benefit |
| :--- | :--- | :--- | :--- | :--- |
| `C14, C23, C24` (`2.2 µF` 0402) | `C56151817` (**Extended**) | \$3.00 fee for a commodity MLCC | **`C23630`** (`2.2 µF 16V 0603` **Basic**) — or reuse **`C19666`** (`4.7 µF 16V 0603` **Basic**, already on BOM!) | **-\$3.00** (+ higher voltage rating 16 V → less DC bias derating!) |
| `R11` (`1.5 MΩ` 0603) | `C4172` (**Extended**) | \$3.00 fee + too high impedance for `VFB` | **`C22935`** (`1 MΩ 1% 0603` **Basic**) + swap `R10` (`470 kΩ`) → **`C23137`** (`330 kΩ` **Basic**, already on BOM!) | **-\$3.00** + lowers `5V` to `4.88 V` (better WS2812B logic margin & lower `VFB` noise) |
| `D1` (`KT-0603G` Green LED) | `C12624` (**Extended**) | \$3.00 fee + `Vf=3.1V` won't light on 3.3V! | **`C2286`** (`KT-0603R` Red 0603 **Basic**, already on BOM for `D4`!) | **-\$3.00** + fixes broken power LED + fixes DRC parity |
| `U5` (`TP4054`, SOT-23-5) | `C382138` (**Extended**) | \$3.00 fee | Consider **`C16581`** (`TP4056-ESOP8`, **Promotional Extended** — \$0 fee on Economic PCBA) if board space allows; otherwise keep `C382138` for compact SOT-23-5 | **-\$0 to -\$3.00** (tradeoff: larger ESOP-8 footprint) |
| `R8, R9` (`100 kΩ` × 2) | `C25803` (Basic) | Redundant parallel resistors, weak pull-down | Consolidate to single `10 kΩ` (**`C25804`**, Basic, already on BOM) | -1 placement + fixes Schottky leakage (**H-6**) |
| `SW3` (`K3-1296S-E1`) | `C128955` (**Extended**, Stock: **60**) | Critically low stock + under-rated 300 mA / 4 V | Swap to high-stock switch + `SI2301` (`C10487` Basic) load switch (**C-4**) | Eliminates stockout & switch failure |
| `U12` (`MCP1640T-I/CHY`) | `C44365` (**Extended**, Stock: **356**, **\$1.09**) | Low stock + high unit price (\$4.09 incl. fee @ Qty 1) | Keep if True Output Disconnect is needed for `D2` VBUS bypass; otherwise verify stock before ordering or qualify `TPS61023` / `MT3608` (note: MT3608 lacks true output disconnect, so needs a load switch or diode ORing) | Supply-chain risk mitigation |

**Immediate zero-redesign BOM savings:** Swapping just `C14/C23/C24`, `R11`, and `D1` cuts Extended parts from **17 → 14** (**-\$9.00 instant savings** per order) while simultaneously fixing **H-3** and **H-7**!

---

### [D-6] CPL Rotation & Polarity Verification Risks (`jlc-cpl.csv`)
- **Designators / File:** `ci/jlcpcb-rotations.csv`, `v4-alpha.2/files/e-spin-v4-alpha.2-jlcpcb-cpl.csv`
- **Evidence:**
  - `build_jlcpcb.py` applies `(180.0 - rot + delta_rot) % 360.0` for `B.Cu` parts (standard KiCad-to-JLCPCB mirror formula — good!).
  - However, **five polarized/asymmetric parts have NO explicit verification rule** in `ci/jlcpcb-rotations.csv`:
    1. **`LED1`–`LED8` (`B.Cu`, `WS2812B-2020-V6`, `C52917434`):** Placed on `B.Cu` at `±135°` (exported as `45°` / `315°`) using footprint `WS2815C-2020-4P` with `delta_rot = 0°`. **High risk of 90°/180° rotation error** because `WS2812B-2020-V6` Pin 1 (`DO`) corner orientation in JLCPCB's library frequently differs from `WS2815C-2020`.
    2. **`U2` (`MMC5603NJ`, `C404328`):** Rotated `45°` on `F.Cu` (`FLIPCHIP-4_L0.8-W0.8-R2-C2-P0.40-TL`), `delta_rot = 0°`. Verify ball `A1` (`VSA`) dot alignment in JLCPCB 3D viewer!
    3. **`U14` (`QMI8658A`, `C3021082`):** `LGA-14_L3.0-W2.5-P0.50-TL`, `delta_rot = 0°` (exported `90°`). Verify Pin 1 (`SDO/SA0`) alignment.
    4. **`U6` (`HCZZ0014-2`, `C7433483`):** Uses KiCad stock `JST_GH_SM02B-GHS-TB` footprint (`rot = -90°`, exported `270°`). Verify opening faces outward toward board edge AND Pin 1 (`BAT+`) / Pin 2 (`BAT-`) are not inverted 180° — **a 180° error reverses battery polarity!**
    5. **`U3`/`U4`/`U5`/`U12`:** Local overrides add `+0°` (`U3` `-BR`), `+90°` (`U4`/`U5` `-BL`), `+180°` (`U12` `SOT95P270X145-6N`) assuming JLCPCB 0° Pin 1 is Bottom-Right. Double-check all four in JLCPCB's interactive 3D PCBA preview before paying, as EasyEDA/JLCPCB SOT-23-5 parts occasionally vary between Pin 1 Bottom-Left and Bottom-Right.

---

## 4. Minor / Best-Practice Improvements

### [M-1] Unstitched Ground Plane Islands (Pointed Out per Your Stitching Note)
- **Locations (currently `0` GND vias):**
  - `F.Cu Island 7` (`4.42 mm²`, `X = 124.55–130.36, Y = 90.18–92.09`) — directly adjacent to `C15` / `L1` boost input!
  - `F.Cu Island 6` (`5.06 mm²`, `X = 154.23–158.62, Y = 98.35–100.90`) — beside `U1` (`USB-C`) & `C25`
  - `F.Cu Island 3` (`2.69 mm²`, `X = 156.17–157.55, Y = 107.49–110.74`) — beside `U1` (`USB-C`)
  - `B.Cu Island 1` (`1.60 mm²`, `X = 89.40–91.42, Y = 103.93–106.00`) — between `LED5` and `LED6`
- **Concrete Fix:** When running your via-stitching pass, place stitching vias in these islands (especially `F.Cu Island 7` near `C15`/`U12`), stitch a perimeter fence around `U16` and the board edges every ~5–8 mm (keeping out of the antenna zone!), and enable `Remove Islands: Always` in KiCad zone settings for any remaining dead copper `< 3 mm²`.

### [M-2] Stale PCB Value (`R15`) & Stale Manual Silkscreen Value Labels (`F.SilkS`)
- **Designators / Locations:**
  - `R15`: Schematic & BOM (`C22809`) are `15 kΩ` ($I_{\text{CHG}} = 66.7\text{ mA}$, ~0.56 C for 120 mAh LiPo — safe!), but PCB footprint still shows `8.2k` (DRC parity warning). Run `Update PCB from Schematic`.
  - Manual `F.SilkS` `gr_text` labels are outdated and collide with pads (`62 silk_over_copper`, `59 silk_overlap`, `21 silk_edge_clearance`): e.g., `"100n"` over `C20` (actually `10 nF`), `"100n"` over `C3` (actually `1 µF`), `"1u"` near `U4` (`2.2 µF`) and `U5` (`4.7 µF`/`10 µF`). Delete stale manual value text and use clean, non-overlapping reference designators (`≥ 0.8 mm` height, `≥ 0.15 mm` stroke).

### [M-3] `VBUS` Bulk Capacitance Slightly Exceeds USB 2.0 Spec
- **Designators / Net:** `C13` (`10 µF`) + `C25` (`4.7 µF`) = **`14.7 µF`** on `VBUS`
- **Evidence:** USB 2.0 spec limits unenumerated `VBUS` capacitance to **`≤ 10 µF`** to prevent inrush voltage droop on host USB ports.
- **Concrete Fix:** Reduce `C13` to `4.7 µF` (`C19666`, Basic, already on BOM) so `C13 + C25 = 9.4 µF ≤ 10 µF` (or `C25 = 1 µF` + `C13 = 4.7 µF`, since `TP4054` only requires `≥ 1 µF` on `VCC`).

### [M-4] Shared Decoupling on `WS2812B-2020-V6` LEDs (`LED1`–`LED8`)
- **Designators / Net:** `C5`, `C7`, `C9`, `C11` (`4 × 100 nF`) shared across `8` LEDs on `5V`
- **Evidence:** `WS2812B-2020-V6` datasheet recommends one `100 nF` decoupling cap per LED (and at least one `10 µF` bulk cap near the LED strip entry — currently `C16` is `~50 mm` away at `U12`!).
- **Concrete Fix:** Add one `10 µF` (`C19702` Basic) bulk cap near `LED1`/`LED4` on `5V` (and optionally 4 more `100 nF` `C14663` Basic — cost is \$0.005 each!).

### [M-5] `GPIO9` Boot Button Pull-Up Margin & Lack of UART Debug Test Pads
- **Designators / Nets:** `U16.8` (`IO9`), `C4` (`100 nF`), `U16.11` (`RXD`), `U16.12` (`TXD`)
- **Evidence:** `GPIO9` relies solely on ESP32-C3's internal weak pull-up (`~45 kΩ`), giving $\tau \approx 4.5\text{ ms}$ against `EN`'s $\tau = 10\text{ ms}$ (`R3 = 10 kΩ`, `C3 = 1 µF`). Worst-case tolerance (`C3` −20%, `C4` +20%, internal `R_PU` +30%) narrows the margin at boot. Also, `U16.11/12` (`UART0`) are completely unrouted — if USB-Serial/JTAG is disabled by bad firmware or USB fails, UART recovery is impossible.
- **Concrete Fix:** Add a `10 kΩ` pull-up (`C25804`) on `GPIO9` (or reduce `C4` to `10 nF` `C57112` already on BOM), and expose two tiny `1.0 mm` test pads for `RXD`/`TXD` on `F.Cu` or `B.Cu`.

### [M-6] No Battery Thermal Monitoring (NTC) on LiPo Charger
- **Designators:** `U5` (`TP4054`), `U6` (`HCZZ0014-2` 2-pin battery connector)
- **Evidence:** `TP4054` lacks a `TEMP`/NTC thermistor pin, and `U6` is a 2-pin connector. At `66.7 mA` (~0.56 C on 120 mAh), self-heating is minimal (~180 mW in `U5`), so this is acceptable for hobby/prototype indoor use, but lacks JEITA cold/hot charge cutoff (< 0°C / > 45°C) required for commercial/outdoor deployment.
- **Concrete Fix:** Document indoor-only charging (`5°C–40°C`) or upgrade to a 3-pin battery pack + NTC-capable charger (`MCP73831`/`BQ24075`/`TP4056` with `TEMP` pin) in a future commercial revision.

### [M-7] `U16` Thermal EPAD (`Pin 19`) Grounding
- **Designators:** `U16` Pin 19 (`3 × 3` array of `0.70 × 0.70 mm` pads)
- **Evidence:** Currently 4 GND vias sit *between* the `0.70 mm` EPAD grid pads (`edge_dist = 0.16–0.28 mm`, touching pad edges). Ensure EPAD vias are either cleanly centered in the gaps (`0.30 mm` drill / `0.50 mm` dia, tented on bottom) or properly tented so solder paste isn't wicked away from the RF ground reference.

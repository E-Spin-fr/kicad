---
title: 5V Rail (Boost)
order: 20
---

# 5V Rail (Boost)

The 5V rail powers the 8 × `WS2812B-2020-V6` addressable RGB LEDs. It is generated from the battery/system rail (`VDD` / `V_BAT`) by an `MCP1640T-I/CHY` synchronous boost converter (`U12`), with a `B5819W` Schottky diode (`D2`) providing a `VBUS` bypass/OR-ing path when USB is connected.

![5V Rail Boost Schematic](images/5v_rail_schematic.jpg)

## Key Components

| Designator | Part / Value | Role |
| :--- | :--- | :--- |
| `U12` | `MCP1640T-I/CHY` | Synchronous boost regulator (SOT-23-6), automatic PFM/PWM switching, True Output Disconnect |
| `L1` | `4.7 µH` | Boost inductor (`VDD` to `SW`) |
| `C15` | `4.7 µF` | Input decoupling capacitor (`VDD` to `GND`) |
| `C16` | `10 µF` | Output filter capacitor (`5V` to `GND`) |
| `R11` | `1.5 MΩ` | Upper feedback resistor (`5V` to `VFB`) |
| `R10` | `470 kΩ` | Lower feedback resistor (`VFB` to `GND`) |
| `D2` | `B5819W SL` | Schottky diode (1 A, 40 V, SOD-123) from `VBUS` to `5V` |

## Output Voltage & Feedback Divider

The `MCP1640` regulates its feedback pin (`VFB`) to `V_FB = 1.21 V` typical (`1.175 V` – `1.245 V` across tolerance):

```text
V_OUT = V_FB × (1 + R11 / R10)
      = 1.21 V × (1 + 1.5 MΩ / 470 kΩ)
      ≈ 5.07 V
```

The continuous current through the feedback resistor divider is negligible:

```text
I_div = V_OUT / (R11 + R10)
      = 5.07 V / 1.97 MΩ
      ≈ 2.6 µA
```

> **Layout note:** Because `R10` and `R11` are high-impedance (hundreds of kΩ to MΩ), keep the `VFB` node compact and clean of flux residue to prevent parasitic leakage from shifting `V_OUT`.

## Standby Power & Why `Enable_5v` Has No MCU GPIO

No MCU GPIO was dedicated to toggling the `Enable_5v` pin of `U12` because the rail's idle current draw is low enough to leave enabled without meaningfully impacting standby battery life:

| Contributor | Current (Idle / LEDs Off) | Notes |
| :--- | :--- | :--- |
| `U12` (`MCP1640` quiescent `I_q`) | `19 µA` typ (`30 µA` max) | Automatic PFM mode at light/no load |
| 8 × `WS2812B-2020-V6` LEDs (off) | `< 8 µA` (`< 1 µA` each) | Low-static-current V6 revision |
| Feedback divider (`R10` + `R11`) | `~2.6 µA` | Negligible |
| **Estimated total at battery (`VDD`)** | **`~40–60 µA` (`~50 µA` typ)** | Scales up as `V_BAT` drops due to `V_OUT / (V_IN × η)` boost ratio |

With a **120 mAh** LiPo battery, a continuous ~50 µA standby draw corresponds to:

```text
Standby runtime ≈ 120 mAh / 0.050 mA = 2,400 hours (~100 days / > 3 months)
```

If a future revision requires ultra-low sleep current, the base `MCP1640` variant supports **True Output Disconnect**, dropping shutdown current to `< 1 µA` when `EN` is pulled low.

## USB Power Path (`D2`) & Design Notes

- **USB bypass / reverse protection (`D2`):** `B5819W` (`SL` marking) blocks reverse current from the boosted `5V` rail back into `VBUS` when USB is unplugged, while allowing `VBUS` to feed the `5V` rail (minus the Schottky forward drop `V_F`, ~0.3–0.6 V depending on load) when USB is connected and `U12` is disabled or heavily loaded.
- **Schottky reverse leakage (`D2`):** At 25 °C and 5 V reverse bias, `B5819W` leakage is typically a few microamps, though it increases significantly at elevated temperatures.
- **Maximum LED brightness on battery:** `MCP1640` has an 800 mA typical peak input current limit, delivering roughly `300–350+ mA` at 5 V from a single-cell LiPo. All 8 LEDs at 100% full white (~36–48 mA each) can reach ~290–380 mA, so capping max brightness in firmware is recommended when running on battery.

### Hardware & BOM Sanity Checks

- **BOM Components:** 65 placements (35 unique lines)
- **LCSC ↔ Value Conflicts:** ⚠️ **1 conflict(s)**
- **Missing LCSC Part #:** ⚠️ **1 line(s)**
- **Broken Local Lib Paths (`sym`/`fp-lib-table`):** ⚠️ **4 missing**
- **BOM Parts Missing from CPL:** ✅ 0

<details open><summary>⚠️ LCSC ↔ Value Conflicts (check before ordering!)</summary>

- **`C15849`** assigned to different values: `C4` = `1uF` vs `C19` = `1u`

</details>

<details><summary>⚠️ BOM Lines Missing LCSC Part #</summary>

- `C14,C23,C24` — `2.2u` (`C_0402_1005Metric`)

</details>

<details><summary>⚠️ Broken Local Library Table Entries</summary>

- `sym-lib-table`: **`PMIC-LDO-XC6206P332MR-G_SOT23_`** → `${KIPRJMOD}/assets/PMIC-LDO-XC6206P332MR-G_SOT23_/PMIC-LDO-XC6206P332MR-G_SOT23_.kicad_sym` (not found)
- `sym-lib-table`: **`MCP1640T-I_CHY`** → `${KIPRJMOD}/assets/MCP1640T-I_CHY/MCP1640T-I_CHY.kicad_sym` (not found)
- `sym-lib-table`: **`MY-2032-30`** → `${KIPRJMOD}/assets/CR2032_Holder/MY-2032-30.kicad_sym` (not found)
- `sym-lib-table`: **`WS2812C`** → `${KIPRJMOD}/assets/RGB_LED/WS2812C.kicad_sym` (not found)

</details>

---
title: Overview
order: 0
---

# E-Spin PCB

## Hardware & Manufacturing Notes

- **Target Fabrication & Assembly:** JLCPCB **Standard PCBA** with **ENIG** surface finish (required for double-sided SMT and the `0.40 mm` pitch `MMC5603NJ` BGA magnetometer).
- **Main Power Switch (`SW3`):** `K3-1296S-E1` (`C128955`, datasheet rated 300 mA / 4 V) has been bench-tested up to **800 mA** continuous load without failure.
- **Header Pinout Mapping (`J1`):** On `v4-alpha.1`, `J1` pins labeled `GPIO1` and `GPIO2` on the silkscreen/schematic are wired to ESP32-C3 **`IO0`** (`U16.18`) and **`IO1`** (`U16.17`) respectively. This offset is patched in firmware using a **custom PlatformIO board definition**.

<!--
Write your own project documentation here.
This page becomes the homepage (index.html) of the GitHub Pages docs site.
Auto-generated board renders and links to iBOM / Priced BOM / Downloads are appended automatically below your text.
-->

<!-- Example sections you can fill in:
## Overview

## Pinout / Interfaces

## Power & Charging

## Flashing / Bring-up
-->

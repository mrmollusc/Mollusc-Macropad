# Mollusc-Macropad

## Overview

This macropad project is for Hackclub Fabricate, a program where you create hardware projects that are covered by grants. My macropad is an unconventional, 45mm x 110mm design which features 2 types of keys, a display a rotary, backlighting LEDs and a piece of soldermask art. Unlike many other keyed devices, the project features an ESP 32 S3 Plus chip, which does not come with default support for QMK and KMK. This deviates from the hacklub macropad tutorial and is mostly based off personal preference.

The device (will) also feature a 3d printed enclosure and acrylic panels for aesthetics.

## Schematic and PCB

Schematic is slightly outdated, missing 1 bulk capacitor for the LEDs that is not strictly necessary, but helps with full brightness

![alt text](3D_KiCAD_Front.png) 
![alt text](KiCAD_PCB.png)


## Components

All components are from AliExpress unless explicity stated

**Chip:** XIAO Seeed Studio ESP32 S Plus

**Mechanical Keys:** KTT Kang White V3 (10pcs)

**Magnetic Keys:** Kali White Horse (10pcs)

**Rotary Encoder:** EC11 + Knob 

**Keycaps:** PC Transparent (13pcs)

**LCD Screen:** 0.85" THT LCD 128x128

**Hall Sensors:** 49E Hall Effect Sensor (10pcs)

**Data Cable:** Ugreen USB A-C 50cm

**LEDs:** SK6812 MINI E (100pcs)

**Kalih Hotswap Sockets:** Kalih Cherry MX Compatible (10pcs)

**Keycaps Grabbers:** 2 in 1 Keycaps Switch Puller

**PCB:** JLCPCB PCB

**Acrylic:** Transparent Sheets (From Hardware Store)

**Casing:** 3D Printed Material (From Friends)

**Capacitors and Resistors:** 0805 100nF, 22uF, 330ohms (From Friends)

## Hardware

30/12 - TBC

## Firmware

30/12 - Arduino, TBC

## BOM

### Grant Covered

| Item | Qty | Supplier | Unit Price (USD) | Total Cost (USD) |
| :--- | :---: | :--- | :---: | :---: |
| [XIAO Seeed Studio ESP32 S Plus](https://www.aliexpress.com/item/1005011863111713.html) | 1 | AliExpress | $9.01 | $9.01 |
| [KTT Kang White V3 Mechanical Keys (10pcs)](https://www.aliexpress.com/item/1005006355385384.html) | 10 | AliExpress | $0.51 | $5.13 |
| [Kali White Horse Magnetic Keys (10pcs)](https://www.aliexpress.com/item/1005012449051130.html) | 10 | AliExpress | $0.93 | $9.34 |
| [EC11 Rotary Encoder + Knob](https://www.aliexpress.com/item/1005007540128131.html) | 1 | AliExpress | $1.87 | $1.87 |
| [iTLY Transparent Keycaps (13pcs)](https://www.aliexpress.com/item/1005013193156436.html) | 13 | AliExpress | $0.16 | $2.13 |
| [0.85 inch THT LCD 128x128 Screen](https://www.aliexpress.com/item/1005006865506658.html) | 1 | AliExpress | $3.21 | $3.21 |
| [49E Hall Effect Sensor (10pcs)](https://www.aliexpress.com/item/1005007548055619.html) | 10 | AliExpress | $0.22 | $2.19 |
| [Ugreen USB A-C Cable 50cm](https://www.aliexpress.com/item/1005006167565080.html) | 1 | AliExpress | $3.39 | $3.39 |
| [Sk6812 MINI E Reverse Mount LEDs (100pcs)](https://www.aliexpress.com/item/1005005186515165.html ) | 100 | AliExpress | $0.04 | $4.29 |
| [Kalih Hotswap PCB Socket (10pcs)](https://www.aliexpress.com/item/1005009187521124.html) | 10 | AliExpress | $0.13 | $1.30 |
| [2 in 1 Keyboard Keycaps Switch Puller](https://www.aliexpress.com/item/1005010439321575.html) | 1 | AliExpress | $2.61 | $2.61 |
| **Subtotal** | | | | **$44.47** |
| **Shipping** | | | | **$0.00** |
| **Tax** | | | | **$5.27** |
| **Total** | | | | **$49.74** |k

### Paid out of pocket

| Item | Qty | Supplier | Unit Price (USD) | Total Cost (USD) |
| :--- | :---: | :--- | :---: | :---: |
| [JLCPCB](https://jlcpcb.com/) | 1 | JLCPCB | $2.50 | $2.50 |

### Sourced Via Other Means

| Item | Qty | Supplier | Unit Price (USD) | Total Cost (USD) |
| :--- | :---: | :--- | :---: | :---: |
| 0805 100nF Capacitors | 10 | - | - | - |
| 0805 22uF Capacitor | 1 | - | - | - |
| 0805 330ohm Resistor | 1 | - | - | - |




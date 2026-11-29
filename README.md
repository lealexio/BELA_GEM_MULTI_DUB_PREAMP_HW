# Fulla Vibes V4 - Hardware & PCB Files

This repository contains both the **EasyEDA Std** source project files (schematics & PCB layouts) and the manufacturing production files (Gerber & drill `.zip` archives) for the custom PCB shield and front-panel daughterboards of the **Fulla Vibes V4** Dub sound system preamplifier.

The hardware is designed to interface with the **Bela Gem Multi** and **PocketBeagle 2** platform, handling multichannel audio routing, balanced I/O conditioning, and analog potentiometer multiplexing.

---

## 📁 Repository Contents

* **`BELA_*/` folders**: **EasyEDA Std** project directories containing the schematics and PCB source files.
* **`gerbers/`**: Ready-to-order Gerber packages (`.zip`) for PCB manufacturers (JLCPCB, PCBWay, Aisler, etc.).

| Module | EasyEDA Std Project | Gerber Package (`gerbers/`) | Description |
| :--- | :--- | :--- | :--- |
| **Main Carrier Shield** | `BELA_V4_MAINBOARD/` | `Gerber_BELA_V4_MAINBOARD_PCB_BELA_V4_MAINBOARD_2026-11-28.zip` | Plugs directly onto the Bela Gem Multi / PocketBeagle 2. Hosts audio input conditioning, balanced/unbalanced output drivers, 8x CD74HC4051 multiplexers, and the MCP23017 I/O expander. |
| **8-Potentiometer Daughterboard** | `BELA_8_KNOB/` | `Gerber_BELA_8_KNOB_PCB_BELA_8_KNOB_2026-11-28.zip` | Standard front-panel control module (EQs, dense controls) connected via JST-XH wiring. |
| **4-Potentiometer Daughterboard** | `BELA_4_KNOB/` | `Gerber_BELA_4_KNOB_R_PCB_BELA_4_KNOB_R_2026-11-28.zip` | Control module for input channels and 4-way frequency bands (Sub, Bass, Mid, Top). |
| **3-Potentiometer Daughterboard** | `BELA_3_KNOB/` | `Gerber_BELA_3_KNOB_PCB_BELA_3_KNOB_2026-11-28.zip` | Control module for 3-band tone controls and parametric sections. |
| **2-Potentiometer Daughterboard** | `BELA_2_KNOB/` | `Gerber_BELA_2_KNOB_PCB_BELA_2_KNOB_2026-11-28.zip` | Compact module for auxiliary dub sends and siren controls. |

---

## 🛠 Recommended PCB Manufacturing Specifications

For standard fabrication, upload the `.zip` archives directly to your manufacturer with the following parameters:

* **Layers:** 2 layers (top and bottom copper)
* **PCB Thickness:** 1.6 mm
* **Copper Weight:** 1 oz (35 µm)
* **Surface Finish:** Lead-Free HASL or ENIG (recommended for surface planarity)
* **Minimum Track / Spacing:** Standard DRC rules (≥ 0.25 mm track width, ≥ 0.2 mm clearance)
* **Solder Mask:** Black or Blue (recommended)

---

## BOM
[TME cart](https://www.tme.eu/fr/favourites/f82105664771d5f0275a01db5f2d6e6b194b6fc1)

| Name | Type | Subtype | Designator | Footprint | Quantity |
| :--- | :--- | :--- | :--- | :--- | :---: |
| 100nF | Capacitor | THT - Polyester - 63V min | C45, C1, C2, C3, C4, C5, C6, C7, C8, C37, C38, C39, C40 | 5mm | 13 |
| 1uF | Capacitor | THT - Polyester - 63V min | C9, C10, C11, C12, C13, C14, C15, C16, C17, C18, C19, C20, C21, C22, C23, C24, C25, C26, C27, C28 | 5mm | 20 |
| 47uF | Capacitor | THT - 63V min | C29, C30, C31, C32, C33, C34, C35, C36, C41, C42, C43, C44 | 2mm | 12 |
| 10uF | Capacitor | THT - Polyester - 63V min | C46, C47, C48 | 5mm | 1 |
| DRV134PA | Driver | - | U2, U13 | DIP8 | 2 |
| MCP23017-E/SP | Driver | - | U3 | DIP28 | 1 |
| CD74HC4051E | Driver | - | MUX0, MUX1, MUX2, MUX3, MUX4, MUX5, MUX6, MUX7 | DIP16 | 8 |
| 10kΩ | Resistor | THT - 1% | R1, R2, R7, R8, R11, R12, R13, R14, R17, R18, R25, R26, R29, R38, R44, R46, R47, R77, R78, R81, R82 | 10mm | 21 |
| 6.8kΩ | Resistor | THT - 1% | R3, R4, R5, R6, R9, R10, R15, R16, R19, R20, R75, R76, R79, R80, R83, R84 | 10mm | 16 |
| 100kΩ | Resistor | THT - 1% | R21, R23, R30, R31, R32, R33, R34, R36, R39, R40, R41, R42 | 10mm | 12 |
| 100Ω | Resistor | THT - 1% | R67, R68, R69, R70, R71, R72, R73, R74 | 10mm | 8 |
| 10Ω | Resistor | THT - 1% | R22, R24, R35, R37 | 10mm | 4 |
| 3.3kΩ | Resistor | THT - 1% | R27, R28, R43, R45 | 10mm | 4 |
| 4.7kΩ | Resistor | THT - 1% | R48, R49 | 10mm | 2 |
| 1N4148-TAP | Switching diode | THT | D1, D2, D3, D4, D5, D6, D7, D8 | 8mm | 8 |

> **Note:** For main capacitors, please use at least 63V to protect against 48V phantom power.
---

## 📄 License & Attribution

* Hardware design licensed under **MIT License** / **CERN-OHL** (or CC-BY-SA 4.0).
* Bela Gem Multi architecture and original Bela files remain under **CC-BY-SA 4.0** by Augmented Instruments Ltd.
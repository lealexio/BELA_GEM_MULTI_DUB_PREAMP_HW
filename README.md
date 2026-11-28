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

## 📄 License & Attribution

* Hardware design licensed under **MIT License** / **CERN-OHL** (or CC-BY-SA 4.0).
* Bela Gem Multi architecture and original Bela files remain under **CC-BY-SA 4.0** by Augmented Instruments Ltd.
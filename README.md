# Fulla Vibes V4 - Hardware & PCB Gerber Files

This repository contains the manufacturing production files (Gerber & drill files) for the custom PCB shield and front-panel daughterboards of the **Fulla Vibes V4** Dub sound system preamplifier.

The hardware is designed to interface with the **Bela Gem Multi** and **PocketBeagle 2** platform, handling multichannel audio routing, balanced I/O conditioning, and analog potentiometer multiplexing.

---

## 📁 Repository Contents

Each archive corresponds to a ready-to-order Gerber package for PCB manufacturers (JLCPCB, PCBWay, Aisler, etc.):

| Gerber Package | Description |
| :--- | :--- |
| `Gerber_BELA_V4_MAINBOARD_PCB_BELA_V4_MAINBOARD_2026-11-28.zip` | **Main Carrier Shield**: Plugs directly onto the Bela Gem Multi / PocketBeagle 2. Hosts audio input conditioning, balanced/unbalanced output drivers, 8x CD74HC4051 multiplexers, and the MCP23017 I/O expander. |
| `Gerber_BELA_8_KNOB_PCB_BELA_8_KNOB_2026-11-28.zip` | **8-Potentiometer Daughterboard**: Standard front-panel control module (EQs, dense controls) connected via JST-XH wiring. |
| `Gerber_BELA_4_KNOB_PCB_BELA_8_KNOB_2026-11-28.zip` | **4-Potentiometer Daughterboard**: Control module for input channels and 4-way frequency bands (Sub, Bass, Mid, Top). |
| `Gerber_BELA_3_KNOB_PCB_BELA_8_KNOB_2026-11-28.zip` | **3-Potentiometer Daughterboard**: Control module for 3-band tone controls and parametric sections. |
| `Gerber_BELA_2_KNOB_PCB_BELA_8_KNOB_2026-11-28.zip` | **2-Potentiometer Daughterboard**: Compact module for auxiliary dub sends and siren controls. |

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
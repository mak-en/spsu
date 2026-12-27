<h1 align="center">☀️ Solar Power Supply Unit</h1>

<p align="center">
  A tiny solar and battery supply with automatic day/night switching and a regulated boost output.
</p>

<p align="center">
  <img src="images/spsu.png" alt="3D render of the SPSU PCB" width="900">
</p>

## ✨ Overview

This KiCad project is based on Elektor Labs’ [Tiny Solar Supply](https://www.elektormagazine.com/labs/tiny-solar-supply). It is designed for a small solar panel and a single 1.2 V Ni-MH AA rechargeable battery, as commonly found in garden lights.

During the day, the panel charges the battery through D2 and Q1 disables the boost converter. When the panel voltage drops in darkness, charging stops and the AP3015A boosts the battery voltage to an output of approximately 3.3 V. The output is suited to low-power electronics such as microcontroller projects.

## ⚡ At a glance

| Feature | Details |
| --- | --- |
| Input energy | Small solar panel and 1.2 V Ni-MH AA battery |
| Converter | AP3015A step-up (boost) converter |
| Output | Approximately 3.3 V regulated |
| Day/night control | Q1 shuts the converter down while the panel is charging the battery |
| Manual control | SW1 on/off switch |
| Feedback | R1/R2 output-voltage divider |

The Elektor description gives the AP3015A a 1–12 V input range and up to 100 mA output capability. Actual output current depends on the battery, panel, and circuit operating conditions.

## 🔌 Circuit notes

- **D2** routes solar-panel power to the rechargeable battery.
- **Q1** senses the panel condition and controls the converter shutdown input. For manual-only operation, the reference design notes that Q1 can be omitted.
- **U1, L1, D1, and C1–C3** form the boost converter and its supporting filter network.
- **SW1** provides manual on/off control.

## 📁 Project files

| Path | Description |
| --- | --- |
| `spsu.kicad_sch` | KiCad schematic |
| `spsu.kicad_pcb` | PCB layout |
| `spsu.kicad_pro` | KiCad project settings |
| `spsu.csv` | Component/BOM export |
| `manufacturing/` | Gerber copper, mask, paste, silkscreen, board outline, and drill files |
| `images/spsu.png` | 3D board render shown above |

## 🛠️ Open the design

Open `spsu.kicad_pro` in KiCad to view the schematic and PCB. The files in `manufacturing/` are the board fabrication outputs.

## 📚 Reference

Operating principle and background: [Elektor Labs — Tiny Solar Supply](https://www.elektormagazine.com/labs/tiny-solar-supply).

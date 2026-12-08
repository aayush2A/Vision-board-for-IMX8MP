# Vision Board for i.MX 8M Plus

A round, battery-powered carrier board for the **Toradex Verdin iMX8M Plus** system-on-module, designed in KiCad. It is a vision platform: one board with a MIPI CSI camera input, a MIPI DSI display output, Gigabit Ethernet and USB, running from a single-cell Li-ion battery.

The interfaces and default configuration are based on the Toradex Dahlia V1.1 carrier board.

![Top view, angled](renders/3d_top_angled.png)

## Renders

| Top | Bottom |
|---|---|
| ![Top, flat](renders/3d_top_flat.png) | ![Bottom, flat](renders/3d_bottom_flat.png) |
| ![Top, angled](renders/3d_top_angled.png) | ![Bottom, angled](renders/3d_bottom_angled.png) |

![Connector side](renders/3d_connector_side.png)

## Features

- **Module:** Verdin 260-pin SODIMM socket for the Verdin iMX8M Plus
- **Camera:** MIPI CSI-2 (2-lane) on a Hirose FH12 24-pin FPC connector, with level translation (SN74AVC4T774, FXMA2102) and ESD protection
- **Display:** MIPI DSI on a Samtec LSS-130 high-speed connector
- **Ethernet:** Gigabit Ethernet through an RJ45 jack with integrated magnetics (LPJK7436A98NL)
- **USB:** USB-C (device and charging) and USB-A host, with AOZ1353 load switches and ESD protection
- **I/O:** 2×10 pin header with UART, I²C and 5 GPIOs, plus tactile buttons
- **Power:**
  - Single-cell Li-ion battery input (Micro-Fit 2×3 connector with NTC)
  - BQ25895 charger and power-path controller
  - TPS63020 buck-boost, TPS61022 boost and PAM2310 buck regulators

## Board

| | |
|---|---|
| Shape | Circular, Ø ≈ 113 mm |
| Layers | 6 (F.Cu, GND, SIG, SIG, PWR, B.Cu) |
| Thickness | 1.6 mm |
| Revision | A |

## Repository layout

| Path | Contents |
|---|---|
| `test.kicad_pro` | KiCad project (open this) |
| `test.kicad_sch` | Top-level schematic |
| `power`, `module`, `mipi_csi`, `mipi_dsi`, `ethernet`, `usb`, `io` `.kicad_sch` | Schematic sheets |
| `test.kicad_pcb` | PCB layout |
| `verdin_carrier.kicad_sym` | Project symbol library |
| `carrier.pretty/` | Project footprint library |
| `renders/` | 3D renders |

## Opening the design

Open `test.kicad_pro` in KiCad 10 or later. The project's symbol and footprint libraries are linked through the project's `sym-lib-table` and `fp-lib-table` files, so no extra library setup is needed.

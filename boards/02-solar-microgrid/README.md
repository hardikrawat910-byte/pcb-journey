[← Back to the PCB journey](../../README.md) · [Standalone Repo: solar-microgrid-controller →](https://github.com/hardikrawat910-byte/solar-microgrid-controller)

# Board 02: Solar Microgrid & Load Controller

![EAGLE](https://img.shields.io/badge/EAGLE-9.7-e05d44) ![MCU](https://img.shields.io/badge/MCU-Arduino%20Uno%20R3-00979d) ![Status](https://img.shields.io/badge/status-simulated%20%26%20EAGLE%20layout-brightgreen)

**Dates:** December 2026  
**Skill practised:** Multi-sensor analog interfacing (LDR, TMP36, dual potentiometers), priority load-shedding logic, custom bit-banged I²C LCD control, and EAGLE `.brd` + schematic documentation.

![Circuit Overview](docs/images/circuit_overview.png)

## What it does

An **Arduino Uno R3** solar microgrid controller that allocates power across four priority DC load tiers (`Medical` 20 W, `Communication` 15 W, `Lighting` 25 W, and `Device charging` 30 W) using a solar-first, battery-second policy. It monitors irradiance via an LDR (`NIGHT`, `MORN`, `EVEN`, `SUNNY`), ambient temperature via a `TMP36` across 6 thermal bands (`-40°C` to `124°C`), load demand, and battery State-of-Charge (SOC), driving a `0x20` MCP23008 16×2 I²C LCD and a multi-level piezo alarm.

For full simulation galleries, thermal derating tables, and serial monitor controls (`S` Storm Mode, `N` Normal Mode, `A` Auto Demo), see the dedicated project repository: **[solar-microgrid-controller](https://github.com/hardikrawat910-byte/solar-microgrid-controller)**.

## Key parts

| Part | Ref | Arduino Pin | Notes |
| --- | --- | --- | --- |
| Arduino Uno R3 | `U1` | — | Main controller |
| MCP23008 16×2 I²C LCD | `U2` | `A4` (SDA), `A5` (SCL) | Custom bit-banged I²C driver at `0x20` |
| TMP36 Temperature Sensor | `U3` | `A3` | `-40°C` to `124°C` thermal derating & cold protection |
| Photoresistor (LDR) + `10 kΩ` | `R6`, `RLDR` | `A2` | 4-tier solar irradiance sensing |
| Dual `250 kΩ` Potentiometers | `Rpot1`, `Rpot2` | `A0`, `A1` | Load demand (`20–90 W`) and Battery SOC (`0–100%`) |
| 4 Priority Load LEDs + `220 Ω` | `DMEDICAL`, `D1`–`D3`, `R1`–`R4` | `D2`–`D5` | Medical, Communication, Lighting, Device Charging |
| Piezo Buzzer | `PIEZO1` | `D6` | Advisory (`600 Hz`), Storm (`800 Hz`), Critical (`1000 Hz`) |

## Hardware & Firmware Files

```text
boards/02-solar-microgrid/
├── README.md
├── hardware/
│   ├── bom.csv                        bill of materials
│   ├── solar_microgrid.brd            EAGLE 9.7 board layout
│   └── solar_microgrid_schematic.pdf  schematic export
├── firmware/
│   └── Microgrid_and_Solar_Load_Controller.ino
└── docs/
    └── images/
        ├── circuit_overview.png
        └── circuit_wiring_legend.png
```

## Checks

- [x] Firmware verified across 9 thermal/irradiance states (`-40°C` to `124°C`, Night/Evening/Sunny)
- [x] BOM, schematic PDF, and EAGLE `.brd` layout exported
- [ ] Convert EAGLE board export to a routed 2-layer KiCad 9 PCB with ground pours and screw terminals
- [ ] Run KiCad DRC (0 errors) and export Gerbers for fabrication

## What I learned

- **Bit-banging I²C (`MCP23008`)** teaches how open-drain `SDA`/`SCL` signaling, start/stop conditions, and 4-bit HD44780 LCD nibbles actually work under the hood.
- **Explicit priority tiers and hysteresis/derating rules** prevent non-essential loads from starving critical medical/communication rails under extreme heat or cold.

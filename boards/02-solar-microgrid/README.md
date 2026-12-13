[← Back to the PCB journey](../../README.md) · [Standalone Repo: solar-microgrid-controller →](https://github.com/hardikrawat910-byte/solar-microgrid-controller)

# Board 02: Solar Microgrid & Load Controller

![Wokwi](https://img.shields.io/badge/simulator-Wokwi-6b5ce7) ![KiCad](https://img.shields.io/badge/KiCad-9.0%20(WIP)-314cb0) ![EAGLE](https://img.shields.io/badge/EAGLE-9.7%20(legacy)-e05d44) ![Status](https://img.shields.io/badge/status-Wokwi%20simulated%20%7C%20PCB%20WIP%20(no%20Gerbers)-yellow)

**Dates:** December 2026  
**Skill practised:** Multi-sensor digital/analog interfacing (`DS18B20` 1-Wire, lux-calibrated LDR, dual slide potentiometers), priority load-shedding logic, non-blocking `millis()` control, flicker-free I²C LCD (`0x27`) diff caching, and Wokwi circuit verification.

![Wokwi Circuit Overview](docs/images/wokwi-circuit-overview.png)

---

## What it does

An **Arduino Uno R3** solar microgrid controller simulated in **Wokwi** that allocates power across four priority DC load tiers (`Medical` 20 W, `Communication` 15 W, `Lighting` 25 W, and `Device charging` 30 W) using a solar-first, battery-second policy. It reads ambient irradiance in lux via a Wokwi LDR photoresistor module (`NIGHT`, `MORN`, `EVEN`, `SUNNY`), ambient temperature via a digital `DS18B20` 1-Wire sensor across 6 thermal bands (`-40°C` to `124°C`), load demand (`20–90 W`), and battery State-of-Charge (`0–100%`), driving a `0x27` I²C 16×2 LCD (`LiquidCrystal_I2C`) and a non-blocking multi-level piezo alarm.

For full thermal derating formulas, lux thresholds, and serial monitor controls (`S` Storm Mode, `N` Normal Mode, `A` Auto Demo), see the dedicated project repository: **[solar-microgrid-controller](https://github.com/hardikrawat910-byte/solar-microgrid-controller)**.

---

## Key parts

| Part | Ref | Arduino Pin | Notes |
| --- | --- | --- | --- |
| Arduino Uno R3 | `uno` | — | Main controller |
| 16×2 I²C LCD (`0x27`) | `lcd1` | `A4` (SDA), `A5` (SCL) | `LiquidCrystal_I2C` with flicker-free row diff caching |
| DS18B20 + `4.7 kΩ` pull-up | `temp1`, `r5` | `A3` | 1-Wire digital temp (`-40°C` to `124°C`) + disconnect error handling |
| Wokwi LDR Photoresistor Module | `ldr1` | `A2` (`AO`) | Converts analog voltage to lux (`NIGHT`/`MORN`/`EVEN`/`SUNNY`) |
| Dual Slide Potentiometers | `pot1`, `pot2` | `A0`, `A1` | Load demand (`20–90 W`) and Battery SOC (`0–100%`) |
| 4 Priority Load LEDs + `220 Ω` | `led1`–`led4`, `r1`–`r4` | `D6`, `D5`, `D4`, `D3` | Medical (`D6`), Communication (`D5`), Lighting (`D4`), Charging (`D3`) |
| Piezo Buzzer | `bz1` | `D8` | Non-blocking Advisory (`600 Hz`), Storm (`800 Hz`), Critical (`1000 Hz`) |

The full Wokwi parts list is in [`hardware/bom.csv`](hardware/bom.csv).

---

## Wokwi Simulation & Firmware (`simulation/`)

The complete Wokwi circuit and Arduino firmware live in [`simulation/`](simulation/) (also runnable online at [wokwi.com/projects/483016405974745089](https://wokwi.com/projects/483016405974745089)):

- **Non-Blocking `millis()` Scheduler (`sketch.ino`):** Runs the control loop every `250 ms`, serial telemetry every `1000 ms`, and non-blocking buzzer cadences (`4000 ms` advisory, `2500 ms` storm, `600 ms` critical) without stalling serial commands.
- **Flicker-Free LCD Diff Cache (`lcdShowTwoLines()`):** Buffers `lastRow0` / `lastRow1` and only writes to `0x27` when a line changes.
- **DS18B20 Disconnect Guard:** Detects `DEVICE_DISCONNECTED_C`, displays `TEMP ERR` / `T-- ` on the LCD, logs an `A3` pull-up warning on Serial, and falls back to `25.0°C` so loads stay safely controlled.
- **Dependencies (`libraries.txt`):** `LiquidCrystal I2C`, `OneWire`, `DallasTemperature`.

### Simulation States

| Normal · Night (`17°C`, `S0`) | Normal · Morning (`17°C`, `S30`) | Normal · Evening (`17°C`, `S50`) | Normal · Sunny (`17°C`, `S100`) |
| :---: | :---: | :---: | :---: |
| ![Normal Night](docs/images/states/sim-normal-night.png) | ![Normal Morning](docs/images/states/sim-normal-morning.png) | ![Normal Evening](docs/images/states/sim-normal-evening.png) | ![Normal Sunny](docs/images/states/sim-normal-sunny.png) |

<details>
<summary>View Critical Cold (`-40°C`) & Critical Heat (`124°C`) Simulation States</summary>

| Scenario | Night (`0%` Solar) | Morning (`30%` Solar) | Evening (`50%` Solar) | Sunny (`100%` Solar) |
| :--- | :---: | :---: | :---: | :---: |
| **Critical Cold (`-40°C`)** | ![Crit Cold Night](docs/images/states/sim-crit-cold-night.png) | ![Crit Cold Morning](docs/images/states/sim-crit-cold-morning.png) | ![Crit Cold Evening](docs/images/states/sim-crit-cold-evening.png) | ![Crit Cold Sunny](docs/images/states/sim-crit-cold-sunny.png) |
| **Critical Heat (`124°C`)** | ![Crit Heat Night](docs/images/states/sim-crit-heat-night.png) | *—* | ![Crit Heat Evening](docs/images/states/sim-crit-heat-evening.png) | ![Crit Heat Sunny](docs/images/states/sim-crit-heat-sunny.png) |

</details>

---

## Folder layout

```text
boards/02-solar-microgrid/
├── README.md
├── simulation/                        Wokwi project & Arduino firmware
│   ├── sketch.ino                     non-blocking microgrid controller sketch
│   ├── diagram.json                   Wokwi breadboard, DS18B20, LDR & 0x27 LCD wiring
│   ├── libraries.txt                  LiquidCrystal I2C, OneWire, DallasTemperature
│   └── wokwi-project.txt              Wokwi project URL reference
├── hardware/
│   ├── bom.csv                        Wokwi simulation bill of materials
│   ├── SOLAR_MICRO.kicad_pro          KiCad 9 project (WIP)
│   ├── SOLAR_MICRO.kicad_sch          KiCad 9 schematic (WIP, 3 ERC errors)
│   ├── SOLAR_MICRO.kicad_pcb          KiCad 9 board (WIP, unrouted, no Edge.Cuts)
│   ├── solar_microgrid.brd            legacy EAGLE 9.7 board layout export
│   └── solar_microgrid_schematic.pdf  legacy schematic export
└── docs/
    └── images/
        ├── wokwi-circuit-overview.png
        └── states/                    11 verified Wokwi simulation state captures
```

---

## Checks

- [x] Migrated circuit & firmware from Tinkercad to Wokwi (`DS18B20` + `0x27` I²C LCD + LDR lux model)
- [x] Verified across 11 Wokwi thermal/irradiance states (`-40°C`, `17°C`, `124°C` across `NIGHT`/`MORN`/`EVEN`/`SUNNY`)
- [x] Legacy BOM, schematic PDF, and EAGLE `.brd` layout archived in `hardware/`
- [ ] Complete KiCad 9 schematic (fix 3 ERC errors) and route 2-layer PCB (`Edge.Cuts` outline, `DS18B20`, `0x27` LCD header, screw terminals)
- [ ] Pass KiCad DRC (0 errors, 0 unconnected items)
- [ ] Export Gerber & Excellon drill files into `hardware/gerber/` for fabrication

---

## What I learned

- **1-Wire sensors (`DS18B20`) beat raw analog thermistors/TMP36 for noisy breadboards:** Adding a `4.7 kΩ` pull-up on `DQ` and checking `DEVICE_DISCONNECTED_C` gives clean digital readings and explicit fault detection when a wire comes loose.
- **Non-blocking `millis()` loops + LCD diff caching eliminate UI flicker and missed serial input:** Rewriting only changed LCD rows and scheduling buzzer tones via timestamps keeps the controller responsive even during critical alarms.
- **Explicit priority tiers and thermal derating rules** prevent non-essential loads (`Device charging`) from starving critical `Medical` and `Communication` rails under extreme heat or cold.

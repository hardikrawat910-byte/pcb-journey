# PCB Journey: from first board to mastery

![Boards](https://img.shields.io/badge/boards-2-ff69b4) ![KiCad](https://img.shields.io/badge/KiCad-9.0-314cb0) ![Started](https://img.shields.io/badge/started-Oct%202026-2ea043)

I'm **Hardik Rawat**, and this repo is my log of learning PCB and hardware design. Each board practises new skills and includes design files, BOMs, simulations, reviews of what went wrong, and what I learned. Each board project also has its own dedicated standalone repository.

## Boards

| # | Board | Dates | New skill practised | Status | Standalone Repo |
| :-: | --- | --- | --- | --- | :---: |
| 01 | [Pulse Monitor](boards/01-pulse-monitor/) | Oct – Dec 2026 | First full schematic → layout flow in KiCad 9: custom symbols & footprints, GND pour, 2-layer stackup, Wokwi custom I²C chip & firmware simulation | 🔧 DRC clean, simulated & Gerbers ready (awaiting fab) | [pulse-board](https://github.com/hardikrawat910-byte/pulse-board) |
| 02 | [Solar Microgrid Controller](boards/02-solar-microgrid/) | Dec 2026 | Priority load-shedding controller, Wokwi simulation (`DS18B20` 1-Wire, LDR lux sensing, `0x27` I²C LCD, non-blocking `millis()`), EAGLE export & KiCad 9 WIP | 🚧 Wokwi simulated; KiCad PCB WIP (Gerbers pending) | [solar-microgrid-controller](https://github.com/hardikrawat910-byte/solar-microgrid-controller) |

| 01 · Pulse Monitor | 02 · Solar Microgrid Controller |
| :---: | :---: |
| [![Board 01](boards/01-pulse-monitor/docs/images/render_3d.png)](boards/01-pulse-monitor/) | [![Board 02](boards/02-solar-microgrid/docs/images/wokwi-circuit-overview.png)](boards/02-solar-microgrid/) |

## Skills roadmap

The roadmap below is a rough order. Each new board should tick off at least one item.

- [x] Schematic capture, custom symbols, custom footprints
- [x] Copper pours, a 2-layer stackup, passing DRC
- [x] Firmware verification & sensor simulation (Wokwi)
- [ ] Ordering a board and assembling it (Gerbers, drill files, BOM) — Board 01 Gerbers ready in `hardware/gerber/`; ordering & assembly pending
- [ ] SMD parts (0805 to 0603) and hand soldering
- [ ] On-board power: an LDO, then a buck converter, laid out to its datasheet
- [ ] A bare microcontroller instead of a dev module (ESP32 or ATmega with its support parts)
- [ ] USB-C power and data, ESD protection
- [ ] Li-ion charging and battery protection
- [ ] Differential pairs and impedance-controlled traces
- [ ] A 4-layer board with solid ground and power planes
- [ ] Mixed-signal layout (analog sensor plus digital)

## Repo layout

```text
.
├── README.md                     this journey log
├── boards/
│   ├── 01-pulse-monitor/         Board 01 — Pulse Monitor PCB (Arduino Nano + MAX30102 + OLED)
│   │   ├── README.md             board overview, images, firmware notes, what I learned
│   │   ├── hardware/             KiCad 9 project, local libraries, and Gerbers (`hardware/gerber/`)
│   │   ├── bom/                  bill of materials
│   │   ├── docs/                 design review and images
│   │   └── simulation/           Wokwi circuit, custom MAX30102 chip, and Arduino firmware
│   └── 02-solar-microgrid/       Board 02 — Solar Microgrid & Load Controller (Arduino Uno)
│       ├── README.md             board overview, control logic, and Wokwi notes
│       ├── hardware/             KiCad 9 WIP files, legacy EAGLE .brd, schematic PDF, and BOM (Gerbers pending)
│       ├── simulation/           Wokwi circuit, libraries, and Arduino Uno sketch
│       └── docs/                 Wokwi circuit overview and 11 state screenshots
└── templates/
    └── BOARD_README_TEMPLATE.md  copy this when starting a new board
```

## Adding a new board

1. Create `boards/NN-short-name/` and put the PCB project in `hardware/`. For KiCad boards, keep custom libraries inside the project, linked with `${KIPRJMOD}`.
2. Copy `templates/BOARD_README_TEMPLATE.md` to the board folder as `README.md` and fill it in.
3. Add screenshots of the schematic, layout, 3D view, and DRC/simulation results to `docs/images/`.
4. Add a row to the **Boards** table above and update the board-count badge.

## Tools

- **KiCad 9.0** for custom schematic capture, footprints, and 2-layer PCB layout (each board opens independently via the `.kicad_pro` file in `hardware/`).
- **Wokwi** for full Arduino circuit & firmware simulation (`sketch.ino`, `diagram.json`, `libraries.txt`).
- **EAGLE** for the legacy Board 02 layout export (`solar_microgrid.brd`).

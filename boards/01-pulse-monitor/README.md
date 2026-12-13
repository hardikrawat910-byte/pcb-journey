[← Back to the PCB journey](../../README.md) · [Standalone Repo: pulse-board →](https://github.com/hardikrawat910-byte/pulse-board)

# Board 01: Pulse Monitor, my first PCB

![First PCB](https://img.shields.io/badge/milestone-my%20first%20PCB-ff69b4) ![KiCad](https://img.shields.io/badge/KiCad-9.0-314cb0) ![Layers](https://img.shields.io/badge/board-82%20x%2049%20mm-2ea043) ![Status](https://img.shields.io/badge/status-DRC%20clean%2C%20simulated%20%26%20Gerbers%20ready-brightgreen)

This is my first PCB, designed from scratch in KiCad 9 on 12–13 October 2026 and simulated with working firmware in Wokwi in December 2026. It is a carrier board that joins an **Arduino Nano**, a **MAX30102** heart-rate and SpO₂ sensor, a **0.96" SSD1306 OLED**, and three control buttons with an alarm/heartbeat LED.

Designed by **Hardik Rawat**.

![3D render](docs/images/render_3d.png)

> [!NOTE]
> **Status: routing complete (DRC 0 errors), Wokwi firmware simulation verified, and Gerber/Excellon drill files exported in [`hardware/gerber/`](hardware/gerber/); not yet fabricated.** Every net is connected and the GND pour is filled on both layers. It is a 2-layer board. Before ordering, the main thing left is to confirm that the header pin order matches the real modules. The full list and a pre-order checklist are in [docs/design-review.md](docs/design-review.md).

---

## What's on the board

| Part | Ref | Connects to | Firmware Function |
| --- | --- | --- | --- |
| Arduino Nano v3 | A1 | Main controller, powered over its USB port | Runs OLED UI, I²C polling, and LED alerts |
| MAX30102 sensor module | U1 | I²C: SDA → A4, SCL → A5; VCC → +5V | Heart rate (BPM) & SpO₂ at `0x57` |
| SSD1306 OLED module | U2 | I²C: SDA → A4, SCL → A5; VCC → +5V (shared bus) | 128×64 UI display at `0x3C` |
| Button 1 (PCB: MENU) | SW1 | D2, with R1 (10 kΩ) pull-up and C1 (100 nF) debounce cap | **Hold / Resume** (`[HOLD]`) |
| Button 2 (PCB: UP) | SW2 | D3, with R2 (10 kΩ) pull-up and C2 (100 nF) debounce cap | **Cycle Screens** (Live → Stats → Alerts) |
| Button 3 (PCB: DOWN) | SW3 | D4, with R3 (10 kΩ) pull-up and C3 (100 nF) debounce cap | **Reset Stats / Mute LED** |
| ALARM LED | D1 | D12 through R4 (1 kΩ) | Live BPM heartbeat pulse & rapid alert blink |

Both modules share one I²C bus. Their addresses don't clash: `0x57` for the MAX30102 and `0x3C` for the SSD1306. The full parts list is in [bom/BOM.csv](bom/BOM.csv).

## Schematic

![Schematic](docs/images/schematic.png)

## PCB layout

82 × 49 mm, all through-hole parts, with tracks on the top (red) and bottom (blue) copper layers.

![PCB layout](docs/images/pcb_layout.png)

| 3D render with parts | Bare board |
| :---: | :---: |
| ![3D render](docs/images/render_3d.png) | ![Bare board](docs/images/render_3d_bare.png) |

## Wokwi Simulation & Firmware (`simulation/`)

The complete firmware and virtual hardware testbench live in [`simulation/`](simulation/):

- **Custom MAX30102 Wokwi Chip (`max30102.chip.json`, `max30102.chip.c`):** Emulates an I²C sensor at address `0x57` with interactive Heart Rate (`40–180 BPM`) and SpO₂ (`80–100%`) sliders.
- **3-Screen OLED Interface (`sketch.ino`):**
  1. **Live Monitor:** Real-time BPM and SpO₂ readout with `[HOLD]` and `[ALT]` status flags.
  2. **Session Stats:** Tracks `MIN`, `MAX`, `AVG` BPM, and sample count (resettable via `D4`).
  3. **Alerts & LED:** Displays alert status, thresholds (`50–120 BPM`, `SpO₂ ≥ 92%`), and `D12` LED mute state.
- **I²C Bus Recovery (`recoverI2CBus()`):** Sends 9 `SCL` clock pulses and a manual `STOP` condition at boot with a `400 kHz` I²C bus clock so resetting the Nano mid-frame never leaves the OLED stuck or torn.

## Folder layout

```text
boards/01-pulse-monitor/
├── README.md
├── hardware/                     KiCad 9 project
│   ├── Praticenew.kicad_pro
│   ├── Praticenew.kicad_sch      schematic
│   ├── Praticenew.kicad_pcb      board layout
│   ├── sym-lib-table             project symbol library table
│   ├── fp-lib-table              project footprint library table
│   ├── gerber/                   exported Protel Gerbers, drill files & zip archive
│   │   ├── pulse-monitor-gerbers.zip
│   │   ├── Praticenew-PTH.drl / Praticenew-NPTH.drl
│   │   └── README.md             layer-to-extension fab mapping
│   └── libraries/
│       ├── New_Library.kicad_sym           custom MAX30102 + SSD1306 symbols
│       └── Library.pretty/                 custom MAX30102 + SSD1306 footprints
├── bom/BOM.csv                   bill of materials
├── docs/
│   ├── design-review.md          known issues and the pre-order checklist
│   └── images/                   schematic, layout, 3D renders, and DRC result
└── simulation/                   Wokwi project & Arduino firmware
    ├── sketch.ino                Arduino Nano firmware
    ├── diagram.json              Wokwi breadboard & wiring diagram
    ├── libraries.txt             Adafruit GFX & SSD1306 dependencies
    ├── max30102.chip.json        custom Wokwi chip definition
    ├── max30102.chip.c           custom Wokwi I²C 0x57 sensor logic
    └── wokwi-project.txt         Wokwi project configuration
```

## Opening the project

1. Install **KiCad 9.0 or newer**. The files are in KiCad 9 format and won't open in KiCad 8 or earlier.
2. Clone the repo and open `boards/01-pulse-monitor/hardware/Praticenew.kicad_pro`.
3. The custom symbols and footprints load automatically through the project's `sym-lib-table` and `fp-lib-table`. You don't need to set up any global libraries.

## Manufacturing (once the checklist is done)

1. In the PCB editor, fill the zones (**B**) and run DRC until it shows 0 errors.
2. Go to File → Fabrication Outputs → Gerbers, and export F.Cu, B.Cu, F.Mask, B.Mask, F.Silkscreen, B.Silkscreen and Edge.Cuts.
3. Click **Generate Drill Files** (Excellon, PTH and NPTH merged).
4. Zip the outputs into `hardware/gerber/` and check them in a Gerber viewer before uploading to a fab house (already exported to [`hardware/gerber/pulse-monitor-gerbers.zip`](hardware/gerber/pulse-monitor-gerbers.zip)).

Suggested order settings: 2 layers, 1.6 mm FR-4, HASL finish, 1 oz copper.

## Next steps

- [x] Finish routing and fill the GND pour
- [x] Pass DRC (0 errors, 0 unconnected)
- [x] Write firmware and simulate MAX30102 (`0x57`), OLED (`0x3C`), 3-button UI, and LED alerts in Wokwi
- [ ] Check header pin order against the real modules ([design-review.md](docs/design-review.md))
- [x] Export Gerber & Excellon drill files into [`hardware/gerber/`](hardware/gerber/)
- [ ] Order the first batch
- [ ] Assemble, test, and add photos of the real board

## What I learned

- **A copper pour isn't copper until you fill it.** Press **B** before saving, every time. An unfilled GND zone leaves every ground pin disconnected.
- **Ctrl+B unfills zones.** It's easy to press by accident.
- **Change values in the schematic, then press F8.** Values edited only on the PCB get overwritten the next time you update the PCB from the schematic.
- **Check the board stackup.** A new board defaulted to 4 copper layers, which costs several times as much to order as 2.
- **A pull-up and a current-limiting resistor are different jobs.** 10 kΩ suits the button pull-ups, while the LED needs ~220–330 Ω for full brightness on 5 V (1 kΩ is safe but dim).
- **Breadboard tactile switch orientation & I²C bus recovery matter during prototyping.** Rotating 4-pin switches across the center gap prevents permanent shorts to GND, and clocking `SCL` 9 times on boot prevents OLED lockups after mid-frame resets.
- **An asterisk in the title bar means unsaved changes.** What's on screen isn't in the file until you press Ctrl+S.

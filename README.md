# BMS Interface

**English (US)** | [Português (Brasil)](README.pt-BR.md)

A lightweight, read-only web dashboard for **Bluetooth Low Energy battery management systems (BMS)**. Open it in Chrome, pair with your BMS and watch state of charge, voltage, current, power, temperatures, individual cell voltages, cell balancing and protection flags in real time. It also works on a phone.

There is no backend, no build step and no dependency. The whole app is a single file, [`bms.html`](bms.html), that talks to the battery directly through the browser's [Web Bluetooth API](https://developer.mozilla.org/docs/Web/API/Web_Bluetooth_API).

**Live app:** <https://enzolavieri.github.io/bmsinterface/bms.html>

> **Note:** the interface text is currently in Brazilian Portuguese. This README gives the English meaning of each label. See [Ideas for contributions](#ideas-for-contributions) if you would like to help translate the UI.

## Table of contents

- [Features](#features)
- [Requirements](#requirements)
- [Usage](#usage)
- [Demo mode](#demo-mode)
- [Running locally](#running-locally)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Contributing](#contributing)
- [Troubleshooting](#troubleshooting)
- [Disclaimer](#disclaimer)
- [License](#license)

## Features

- **State of charge (SOC) ring**: colored by level (red below 20 %, amber below 40 %, green otherwise). An animated flow around the ring shows whether the battery is charging or discharging. Tap **SOC** under the percentage for a short explanation.
- **Key figures**: pack voltage, remaining / nominal capacity (Ah), current (with a ↑ / ↓ direction marker) and power in watts. The power label changes with the state (charging power, instantaneous consumption, or real-time power when idle).
- **Estimated time**: time until empty while discharging, or until full while charging, computed from the remaining capacity and a smoothed average of the current.
- **Temperatures and MOSFETs**: every NTC sensor reported by the BMS (T1, T2, …) in °C, plus the state of the charge and discharge MOSFETs (green when ON, red when OFF). A MOSFET that is OFF means the BMS is blocking that direction, for example because of a protection or a full battery.
- **Cells**: one bar per cell with its voltage, the highest cell outlined in amber and the lowest in blue, and a ⇄ marker on every cell that is being balanced. Colors adapt to the selected chemistry.
- **Pack information**: highest cell, lowest cell and delta (spread) are always visible. Expand the section to also see the average cell voltage and the cycle count. The delta turns green below 20 mV, amber below 50 mV and red above that.
- **Protections**: lists every active protection flag (over/under voltage, over/under temperature, over-current, short circuit, AFE chip error, software lock) or a green "no protection active" message.
- **Session** (expandable): energy charged and consumed in watt-hours since you connected, peak charge and discharge current, largest cell delta, highest temperature and elapsed time. The **Zerar** (*Reset*) button restarts the counters. Energy is estimated by integrating voltage × current from the readings, so it is a good indication but not a metering-grade value.
- **BMS model**: after connecting, the hardware name and version reported by the BMS (for example `JBD-SP04S034-L4S-30A-B-U-00`) appears under the device name.
- **Data integrity**: every frame received is checked against its checksum, and corrupted ones are discarded. If several in a row fail, the header shows "erro de checksum".
- **Chemistry presets**: Li-ion (3.0–4.2 V per cell) and LiFePO4 (2.5–3.65 V per cell).
- **Demo mode**: simulates a 13-cell pack so you can try the interface without hardware.
- **Responsive layout**: on narrow screens the cells become a compact list, and animations respect `prefers-reduced-motion`.
- **Read-only by design**: the app only sends read requests. It never writes settings to the BMS.

## Requirements

| What | Details |
| --- | --- |
| Browser | A Chromium-based browser with Web Bluetooth: Chrome or Edge on Android, Windows, macOS, Linux or ChromeOS. Firefox and Safari do not support Web Bluetooth, and neither does Chrome on iOS, which uses Apple's browser engine. |
| Page origin | HTTPS or `localhost`. The GitHub Pages link above satisfies this. |
| Bluetooth | A Bluetooth Low Energy adapter, turned on. On Android you may also need to allow nearby-device or location permissions for the browser. |
| BMS | A BLE BMS that exposes GATT service `0xFF00` and speaks the JBD / Xiaoxiang "Smart BMS" style protocol (see [How it works](#how-it-works)). |

> Most BLE BMS units accept only one connection at a time. Close the manufacturer's app before connecting.

## Usage

1. Open the [live app](https://enzolavieri.github.io/bmsinterface/bms.html) in Chrome or Edge, or [run it locally](#running-locally).
2. Power the BMS and make sure Bluetooth is on and no other app is connected to it.
3. Press **Conectar** (*Connect*). The browser shows a device picker listing BMS units that advertise service `0xFF00`. Pick yours and confirm.
4. The status dot turns green, the header shows the device name (and, a moment later, the BMS model), and the dashboard refreshes every 2 seconds. Press **Desconectar** (*Disconnect*) when you are done.
5. At the very bottom of the page, the small chevron (▾) reveals extra controls:
   - a **battery chemistry** selector (*Química da bateria*): `Li-ion` or `LiFePO4`. Pick the one that matches your pack, because it sets the cell bar scale and the low/high warning colors.
   - the **Demo** button (see below).

### Reading the dashboard

| Label in the UI | Meaning |
| --- | --- |
| Tensão | Total pack voltage |
| Capacidade | Remaining / nominal capacity in Ah |
| Corrente | Current in A. ↑ means charging, ↓ means discharging |
| Potência de carga / Consumo instantâneo / Potência em tempo real | Charging power / present consumption / power when idle |
| Tempo até descarregar / Tempo até carregar / Tempo estimado | Time until empty / time until full / shown when idle or not computable (`--`) |
| Temperaturas e MOSFETs | Temperature sensors, and the state of the charge (*Carga*) and discharge (*Descarga*) MOSFETs, ON or OFF |
| Informacoes → Máx / Mín / Delta / Média / Ciclos | Highest cell / lowest cell / difference between them / average cell / charge cycles |
| Células | Per-cell voltage (C1, C2, …). ⇄ lights up while a cell is balancing |
| Proteções | Active protection flags, or "Nenhuma proteção ativa" (no protection active) |
| Sessão → Carregado / Consumido | Energy charged into / drawn from the battery since the session started |
| Sessão → Pico de carga / Pico de descarga / Delta máx / Temp. máx / Duração | Peak charge current / peak discharge current / largest cell delta / highest temperature / elapsed time |

## Demo mode

No battery at hand? Open the chevron at the bottom and press **Demo**. The dashboard fills with simulated data (13 cells, 72 % SOC, two temperature sensors, cell 7 balancing). Two buttons appear on top of the dashboard, **↑ Carga** (*Charge*) and **↓ Descarga** (*Discharge*), to preview both current directions. Press **Parar demo** (*Stop demo*) to leave demo mode. The estimated time and the session counters work in demo mode too. Starting a real connection also stops the demo.

## Running locally

No installation is needed. Clone the repository and either open `bms.html` directly (enough for demo mode) or serve it over `localhost` so Web Bluetooth is guaranteed to work:

```sh
git clone https://github.com/EnzoLavieri/bmsinterface.git
cd bmsinterface
python -m http.server 8000
```

Then browse to <http://localhost:8000/bms.html>. Any other static file server works too.

## How it works

The app uses the Web Bluetooth API to connect to the GATT service `0xFF00` and exchanges frames with the BMS over two characteristics:

| Characteristic | Direction | Purpose |
| --- | --- | --- |
| `0xFF01` | BMS → browser (notifications) | Responses |
| `0xFF02` | browser → BMS (write) | Read requests |

**Request frame** (for register `reg`): `DD A5 <reg> 00 <chk_hi> <chk_lo> 77`, where the checksum is `0x10000 − reg`.

**Response frame**: `DD <reg> <status> <len> <data…> <chk_hi> <chk_lo> 77`, where status `00` means success (`80` is an error) and the checksum is `0x10000 − (status + len + sum of the data bytes)`. Responses can arrive split across several notifications, so incoming bytes are buffered and reassembled before parsing. A frame whose end marker or checksum does not match is dropped, and the parser resynchronizes on the next `DD`.

Every 2 seconds the app requests two registers, 350 ms apart. Right after connecting it also requests a third one, once:

| Register | Content |
| --- | --- |
| `0x03` | Basic info: total voltage (10 mV), current (signed, 10 mA), remaining and nominal capacity (10 mAh), cycle count, cell balancing bitmask, protection flags, SOC (%), MOSFET status, number of cells, NTC temperatures (0.1 K units) |
| `0x04` | Cell voltages (mV) |
| `0x05` | Hardware name and version, as ASCII text (requested once per connection) |

The MOSFET status byte has bit 0 for the charge MOSFET and bit 1 for the discharge MOSFET (`1` means ON). The protection flags, from bit 0 to bit 12, are: cell over-voltage, cell under-voltage, pack over-voltage, pack under-voltage, charge over-temperature, charge under-temperature, discharge over-temperature, discharge under-temperature, charge over-current, discharge over-current, short circuit, AFE chip error and software lock.

The BMS is only ever asked to *read* these three registers.

## Project structure

```
bmsinterface/
├── bms.html                    # The entire app: HTML + CSS + JavaScript
├── README.md                   # This file (English)
├── README.pt-BR.md             # Portuguese (Brazil) version
└── .github/workflows/
    └── static.yml              # Deploys the repository to GitHub Pages on every push to main
```

Inside `bms.html` the `<script>` is organised in labelled sections: **Recepção e parser** (receive buffer, checksum validation and frame parser), **Sessão** (energy, peaks and current average), **Interface** (rendering), **Bluetooth** (connection and polling) and **Modo demo** (simulated data). Battery chemistry thresholds live in the `CHEMISTRIES` constant and protection names in `PROTECTION_NAMES`.

### Deployment

Every push to `main` triggers the [GitHub Actions workflow](.github/workflows/static.yml), which publishes the repository root to GitHub Pages. The app is served at `/bms.html`. There is nothing to build.

## Contributing

Contributions are very welcome, whether it is a bug report, a fix, a new feature or a test result from your own BMS.

### Getting started

1. **Fork** the repository and clone your fork.
2. Create a branch from `main`:
   ```sh
   git checkout -b feat/short-description
   ```
3. Edit `bms.html` and test it ([run it locally](#running-locally)). Use [demo mode](#demo-mode) for UI work, and a real BMS whenever you touch the Bluetooth or parser code.
4. Commit using [Conventional Commits](https://www.conventionalcommits.org/), which is what the recent history follows: `feat:`, `fix:`, `style:`, `docs:`, `refactor:`.
5. Push your branch and open a **pull request** against `main`. Describe what changed and why. For UI changes, add a before/after screenshot, and mention which BMS and browser you tested with if relevant.

### Guidelines

- **Keep it simple**: a single file with no build tooling and no external dependencies. Please discuss in an issue before adding either.
- **Keep it read-only**: the app promises that no parameter is written to the BMS, since a wrong write can change protection limits on real batteries. Changes that send anything other than read requests need a prior discussion in an issue.
- **Test both layouts**: desktop and a narrow phone screen (use your browser's device toolbar). Landscape phones have their own rules in the CSS.
- **Stay accessible**: keep ARIA attributes, keyboard support (for example <kbd>Esc</kbd> closes the SOC balloon) and the `prefers-reduced-motion` handling working.
- **Do not break demo mode**: it is how most contributors verify UI changes without a battery.
- **One topic per pull request**, with small focused commits.

### Reporting bugs

Open an [issue](https://github.com/EnzoLavieri/bmsinterface/issues) with:

- your browser and version, and your operating system;
- your BMS brand and model (and firmware, if known);
- what you expected and what happened;
- any message from the browser console (<kbd>F12</kbd> → Console), and a screenshot if it is a visual problem.

### Ideas for contributions

These are suggestions, not a committed roadmap:

- **Translations**: the UI strings are hardcoded in Portuguese. Extracting them and adding an English version with a language switch would be a great first contribution.
- **Tested hardware list**: tell us which BMS models and devices work for you, so we can document them here.
- **Other protocols** (for example other BLE BMS families) and **auto-reconnect** after a dropped connection.
- **History**: a small chart of voltage, current or cell delta over time.
- **PWA support** so the dashboard can be installed and opened offline.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Alert saying the browser has no Web Bluetooth ("Abra no Chrome…") | Use Chrome or Edge. Firefox, Safari and Chrome on iOS are not supported. |
| The device picker is empty | Check that the BMS is powered and in range, that Bluetooth is on, and that the official app is closed. The picker only lists devices that advertise service `0xFF00`. On Android, also check the nearby-devices or location permission. |
| Status shows "Erro: …" after picking a device | The device may not expose the expected service or characteristics (`0xFF00`, `0xFF01`, `0xFF02`), or it dropped the connection. Disconnect, power-cycle the BMS if needed, and retry. |
| Connected, but values stay at `--` | The BMS may use a different protocol or answer with an error status. Open the console and share what you see in an issue. |
| The header shows "erro de checksum" | Several frames in a row arrived corrupted, which can mean a weak Bluetooth link or a BMS that computes the checksum differently. Move closer to the BMS and reconnect. If it persists, open an issue with your BMS model. |
| Cell colors look wrong | Select the right chemistry (Li-ion or LiFePO4) in the extra controls at the bottom of the page. |

## Disclaimer

This is an independent, community project. It is not affiliated with or endorsed by any BMS or battery manufacturer. The dashboard is for monitoring only. It is not a safety device and must never replace the protections of your BMS or proper battery management practices. Use it at your own risk.

## License

No license file has been added to this repository yet. Until one is added, the default copyright rules apply, so please open an issue and ask the maintainer before reusing the code.

# ArcadeMatrix — Ready-to-Use SD Card Fighter Packs (`.fgt` & `.fgt.gz`)

🇬🇧 English | 🇫🇷 [Français](README_FR.md) | 🇪🇸 [Español](README_ES.md)

Optional pre-extracted **Capcom vs. SNK 2** MUGEN fighter sprite packs (**84/84 fighters** with authentic 1P palettes & virtual-ground alignment), tailored specifically for **ESP32 / ESP32-S3** (raw `.fgt` for zero-overhead streaming) and **Raspberry Pi** (`--compress` `.fgt.gz` saving **~96% disk space** on the `DATA` partition) — **no Python setup required**.

---

## ⚡ 1. ESP32 / ESP32-S3 Packs (Uncompressed `.fgt` + `index.txt`)

| Archive | Target Matrix | Size on SD | Direct Download |
| :--- | :--- | :--- | :--- |
| **`fighters_32_esp32.zip`** | **32px-tall** (`64×32`, `128×32`) & **TATE** (`32×128`, `64×128`) — Classic ESP32 & ESP32-S3 | `120 MB` (`.fgt`) | **[⬇️ Download `fighters_32_esp32.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_32_esp32.zip)** |
| **`fighters_64_esp32.zip`** | **64px-tall HD** (`128×64`, `256×64`) — ESP32-S3 (with PSRAM) | `311 MB` (`.fgt`) | **[⬇️ Download `fighters_64_esp32.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_64_esp32.zip)** |

- **Installation**: Extract directly to the root of your `FAT32` / `exFAT` MicroSD card (`SD:/fighters_32/index.txt` or `SD:/fighters_64/index.txt`).

---

## 🍓 2. Raspberry Pi Packs (Compressed `.fgt.gz` + `index.json`)

| Archive | Target Matrix | Size on `DATA` | Direct Download |
| :--- | :--- | :--- | :--- |
| **`fighters_32_rpi.zip`** | **32px-tall** (`64×32`, `128×32`) & **TATE** (`32×128`, `64×128`) — Raspberry Pi | **`4.9 MB`** (`.fgt.gz`) | **[⬇️ Download `fighters_32_rpi.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_32_rpi.zip)** |
| **`fighters_64_rpi.zip`** | **64px-tall HD** (`128×64`, `256×64`) — Raspberry Pi | **`11.3 MB`** (`.fgt.gz`) | **[⬇️ Download `fighters_64_rpi.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_64_rpi.zip)** |

- **Installation**: Extract directly to the root of your **`DATA`** USB partition (`DATA:/fighters_32/index.json` or `DATA:/fighters_64/index.json`). Individual sprites remain compressed as `.fgt.gz` on disk and are decompressed on the fly in RAM by the Rust `FighterEngine`.

---

## 🛠️ Want to Extract Your Own MUGEN Roster?

Use `mugen_extractor/start_extractor.bat` (Windows) or `./start_extractor.sh` (macOS / Linux) bundled inside **[`ArcadeMatrix-tools.zip`](https://github.com/red77290/ArcadeMatrix/releases/latest/download/ArcadeMatrix-tools.zip)**.

*Note: Character sprite art belongs to its respective original creators and copyright holders (Capcom / SNK / MUGEN community authors) and is provided strictly as a free, non-commercial fan convenience pack.*

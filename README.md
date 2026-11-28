# ArcadeMatrix — Ready-to-Use SD Card Fighter Packs (`.fgt`)

🇬🇧 English | 🇫🇷 [Français](README_FR.md) | 🇪🇸 [Español](README_ES.md)

Optional pre-extracted MUGEN fighter sprite packs (`.fgt` RGB565 + `index.txt` & `index.json` virtual-ground manifests) ready to drop onto your **ArcadeMatrix ESP32** (`SD:/`) or **ArcadeMatrix Raspberry Pi** (`DATA:/`) MicroSD card — **no Python setup or manual extraction required**.

---

## ⬇️ Direct Downloads

| Archive | Target Matrix Height / Orientation | Compatible Hardware | Direct Download |
| :--- | :--- | :--- | :--- |
| **`fighters_32.zip`** | **32px-tall** panels (`64×32`, `128×32`) & **TATE vertical** (`32×128`, `64×128`) | Classic ESP32, ESP32-S3 & Raspberry Pi | **[⬇️ Download `fighters_32.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_32.zip)** |
| **`fighters_64.zip`** | **64px-tall HD** panels (`128×64`, `256×64`) | ESP32-S3 (with PSRAM) & Raspberry Pi | **[⬇️ Download `fighters_64.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_64.zip)** |

Each archive includes both **`index.txt`** (used by ESP32 [`FighterEngine`](https://github.com/red77290/ArcadeMatrix)) and **`index.json`** (used by Raspberry Pi [`FighterEngine`](https://github.com/red77290/ArcadeMatrix_RPI)), with uncompressed `.fgt` streams compatible with both platforms out of the box.

---

## 💾 Installation on MicroSD Card

1. Download **`fighters_32.zip`** and/or **`fighters_64.zip`** depending on your HUB75 panel size.
2. Extract the archive **directly to the root** of your card:
   - **ESP32 / ESP32-S3 (`FAT32` / `exFAT` SD Card)**: verify that `SD:/fighters_32/index.txt` (or `SD:/fighters_64/index.txt`) exists.
   - **Raspberry Pi (`DATA` exFAT USB partition)**: verify that `DATA:/fighters_32/index.json` (or `DATA:/fighters_64/index.json`) exists.
3. Reinsert the MicroSD card and enable the **Fighter** overlay in the ArcadeMatrix Web UI!

---

## 🛠️ Want to Extract Your Own MUGEN Roster?

Use `mugen_extractor/start_extractor.bat` (Windows) or `./start_extractor.sh` (macOS / Linux) bundled inside **[`ArcadeMatrix-tools.zip`](https://github.com/red77290/ArcadeMatrix/releases/latest/download/ArcadeMatrix-tools.zip)**.

*Note: Character sprite art belongs to its respective original creators and copyright holders (Capcom / SNK / MUGEN community authors) and is provided strictly as a free, non-commercial fan convenience pack.*

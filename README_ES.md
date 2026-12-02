# ArcadeMatrix — Paquetes de Luchadores Listos para Tarjeta SD (`.fgt` y `.fgt.gz`)

🇬🇧 [English](README.md) | 🇫🇷 [Français](README_FR.md) | 🇪🇸 Español

Paquetes opcionales de sprites MUGEN **Capcom vs. SNK 2** preextraídos (**84/84 luchadores** con paletas 1P auténticas y alineación de suelo virtual), adaptados específicamente para **ESP32 / ESP32-S3** (`.fgt` sin comprimir para lectura directa) y **Raspberry Pi** (`.fgt.gz` con `--compress`, ahorrando un **~96 % de espacio** en la partición `DATA`) — **sin necesidad de Python**.

---

## ⚡ 1. Paquetes ESP32 / ESP32-S3 (`.fgt` sin comprimir + `index.txt`)

| Archivo | Paneles Objetivo | Tamaño en SD | Descarga Directa |
| :--- | :--- | :--- | :--- |
| **`fighters_32_esp32.zip`** | **32px de alto** (`64×32`, `128×32`) y **TATE** (`32×128`, `64×128`) — ESP32 Estándar y ESP32-S3 | `120 MB` (`.fgt`) | **[⬇️ Descargar `fighters_32_esp32.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_32_esp32.zip)** |
| **`fighters_64_esp32.zip`** | **64px HD** (`128×64`, `256×64`) — ESP32-S3 (con PSRAM) | `311 MB` (`.fgt`) | **[⬇️ Descargar `fighters_64_esp32.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_64_esp32.zip)** |

- **Instalación**: Descomprime directamente en la raíz de tu tarjeta MicroSD `FAT32` / `exFAT` (`SD:/fighters_32/index.txt` o `SD:/fighters_64/index.txt`).

---

## 🍓 2. Paquetes Raspberry Pi (`.fgt.gz` comprimidos + `index.json`)

| Archivo | Paneles Objetivo | Tamaño en `DATA` | Descarga Directa |
| :--- | :--- | :--- | :--- |
| **`fighters_32_rpi.zip`** | **32px de alto** (`64×32`, `128×32`) y **TATE** (`32×128`, `64×128`) — Raspberry Pi | **`4,9 MB`** (`.fgt.gz`) | **[⬇️ Descargar `fighters_32_rpi.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_32_rpi.zip)** |
| **`fighters_64_rpi.zip`** | **64px HD** (`128×64`, `256×64`) — Raspberry Pi | **`11,3 MB`** (`.fgt.gz`) | **[⬇️ Descargar `fighters_64_rpi.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_64_rpi.zip)** |

- **Instalación**: Descomprime directamente en la raíz de la partición USB **`DATA`** (`DATA:/fighters_32/index.json` o `DATA:/fighters_64/index.json`). Los sprites permanecen comprimidos como `.fgt.gz` en la tarjeta SD y se descomprimen al vuelo en RAM.

---

## 🛠️ ¿Quieres Extraer Tus Propios Personajes MUGEN?

Ejecuta `mugen_extractor/start_extractor.bat` (Windows) o `./start_extractor.sh` (macOS / Linux) incluidos en **[`ArcadeMatrix-tools.zip`](https://github.com/red77290/ArcadeMatrix/releases/latest/download/ArcadeMatrix-tools.zip)**.

*Nota: Los sprites originales pertenecen a sus respectivos autores y titulares de derechos (Capcom / SNK / comunidad MUGEN) y se ofrecen de forma gratuita y sin ánimo de lucro.*

# ArcadeMatrix — Paquetes de Luchadores Listos para Tarjeta SD (`.fgt`)

🇬🇧 [English](README.md) | 🇫🇷 [Français](README_FR.md) | 🇪🇸 Español

Paquetes opcionales de sprites MUGEN preextraídos (`.fgt` RGB565 + manifiestos `index.txt` e `index.json` con suelo virtual), listos para copiar en la tarjeta MicroSD de tu **ArcadeMatrix ESP32** (`SD:/`) o **ArcadeMatrix Raspberry Pi** (`DATA:/`) — **sin necesidad de instalar Python ni extraerlos manualmente**.

---

## ⬇️ Descargas Directas

| Archivo | Altura de Panel / Orientación | Hardware Compatible | Descarga Directa |
| :--- | :--- | :--- | :--- |
| **`fighters_32.zip`** | Paneles de **32px de alto** (`64×32`, `128×32`) y **TATE vertical** (`32×128`, `64×128`) | ESP32 Estándar, ESP32-S3 y Raspberry Pi | **[⬇️ Descargar `fighters_32.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_32.zip)** |
| **`fighters_64.zip`** | Paneles **64px HD** (`128×64`, `256×64`) | ESP32-S3 (con PSRAM) y Raspberry Pi | **[⬇️ Descargar `fighters_64.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_64.zip)** |

Cada paquete incluye tanto **`index.txt`** (usado por ESP32 [`FighterEngine`](https://github.com/red77290/ArcadeMatrix)) como **`index.json`** (usado por Raspberry Pi [`FighterEngine`](https://github.com/red77290/ArcadeMatrix_RPI)), con archivos `.fgt` compatibles directamente con ambas plataformas.

---

## 💾 Instalación en la Tarjeta MicroSD

1. Descarga **`fighters_32.zip`** y/o **`fighters_64.zip`** según el tamaño de tu matriz HUB75.
2. Descomprime el archivo **directamente en la raíz** de tu tarjeta:
   - **ESP32 / ESP32-S3 (tarjeta SD `FAT32` / `exFAT`)**: comprueba que exista `SD:/fighters_32/index.txt` (o `SD:/fighters_64/index.txt`).
   - **Raspberry Pi (partición USB `DATA` exFAT)**: comprueba que exista `DATA:/fighters_32/index.json` (o `DATA:/fighters_64/index.json`).
3. Vuelve a insertar la MicroSD y activa el modo **Fighter** desde la interfaz Web de ArcadeMatrix.

---

## 🛠️ ¿Quieres Extraer Tus Propios Personajes MUGEN?

Ejecuta `mugen_extractor/start_extractor.bat` (Windows) o `./start_extractor.sh` (macOS / Linux) incluidos en **[`ArcadeMatrix-tools.zip`](https://github.com/red77290/ArcadeMatrix/releases/latest/download/ArcadeMatrix-tools.zip)**.

*Nota: Los sprites originales pertenecen a sus respectivos autores y titulares de derechos (Capcom / SNK / comunidad MUGEN) y se ofrecen de forma gratuita y sin ánimo de lucro.*

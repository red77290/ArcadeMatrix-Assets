# ArcadeMatrix — Packs de Combattants Carte SD Prêts à l'Emploi (`.fgt` & `.fgt.gz`)

🇬🇧 [English](README.md) | 🇫🇷 Français | 🇪🇸 [Español](README_ES.md)

Packs optionnels de sprites MUGEN **Capcom vs. SNK 2** pré-extraits (**84/84 combattants** avec palettes 1P authentiques et alignement de sol virtuel), déclinés spécifiquement pour **ESP32 / ESP32-S3** (`.fgt` bruts pour lecture directe sans décompression) et **Raspberry Pi** (`.fgt.gz` avec `--compress`, économisant **~96 % d'espace disque** sur la partition `DATA`) — **sans installer Python**.

---

## ⚡ 1. Packs ESP32 / ESP32-S3 (`.fgt` non compressés + `index.txt`)

| Archive | Dalles Cibles | Taille sur SD | Lien Direct |
| :--- | :--- | :--- | :--- |
| **`fighters_32_esp32.zip`** | **32px de haut** (`64×32`, `128×32`) & **TATE** (`32×128`, `64×128`) — ESP32 Standard & ESP32-S3 | `120 Mo` (`.fgt`) | **[⬇️ Télécharger `fighters_32_esp32.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_32_esp32.zip)** |
| **`fighters_64_esp32.zip`** | **64px HD** (`128×64`, `256×64`) — ESP32-S3 (avec PSRAM) | `311 Mo` (`.fgt`) | **[⬇️ Télécharger `fighters_64_esp32.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_64_esp32.zip)** |

- **Installation** : Décompressez directement à la racine de votre carte MicroSD `FAT32` / `exFAT` (`SD:/fighters_32/index.txt` ou `SD:/fighters_64/index.txt`).

---

## 🍓 2. Packs Raspberry Pi (`.fgt.gz` compressés + `index.json`)

| Archive | Dalles Cibles | Taille sur `DATA` | Lien Direct |
| :--- | :--- | :--- | :--- |
| **`fighters_32_rpi.zip`** | **32px de haut** (`64×32`, `128×32`) & **TATE** (`32×128`, `64×128`) — Raspberry Pi | **`4,9 Mo`** (`.fgt.gz`) | **[⬇️ Télécharger `fighters_32_rpi.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_32_rpi.zip)** |
| **`fighters_64_rpi.zip`** | **64px HD** (`128×64`, `256×64`) — Raspberry Pi | **`11,3 Mo`** (`.fgt.gz`) | **[⬇️ Télécharger `fighters_64_rpi.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_64_rpi.zip)** |

- **Installation** : Décompressez directement à la racine du lecteur USB **`DATA`** (`DATA:/fighters_32/index.json` ou `DATA:/fighters_64/index.json`). Les fichiers individuels restent compressés en `.fgt.gz` sur la carte SD et sont décompressés à la volée en RAM par le moteur Rust.

---

## 🛠️ Extraire Vos Propres Personnages MUGEN

Utilisez `mugen_extractor/start_extractor.bat` (Windows) ou `./start_extractor.sh` (macOS / Linux) inclus dans **[`ArcadeMatrix-tools.zip`](https://github.com/red77290/ArcadeMatrix/releases/latest/download/ArcadeMatrix-tools.zip)**.

*Note : Les sprites des personnages appartiennent à leurs auteurs et ayants droit respectifs (Capcom / SNK / créateurs de la communauté MUGEN) et sont partagés à titre purement gratuit et non commercial.*

# ArcadeMatrix — Packs de Combattants Carte SD Prêts à l'Emploi (`.fgt`)

🇬🇧 [English](README.md) | 🇫🇷 Français | 🇪🇸 [Español](README_ES.md)

Packs optionnels de sprites de combat MUGEN pré-extraits (`.fgt` RGB565 + manifestes `index.txt` & `index.json` avec alignement de sol virtuel), prêts à déposer sur la carte MicroSD de votre **ArcadeMatrix ESP32** (`SD:/`) ou **ArcadeMatrix Raspberry Pi** (`DATA:/`) — **sans installer Python ni lancer l'extracteur vous-même**.

---

## ⬇️ Téléchargements Directs

| Archive | Hauteur de Dalle / Orientation Cible | Matériel Compatible | Lien Direct |
| :--- | :--- | :--- | :--- |
| **`fighters_32.zip`** | Dalles **32px de haut** (`64×32`, `128×32`) & **TATE vertical** (`32×128`, `64×128`) | ESP32 Standard, ESP32-S3 & Raspberry Pi | **[⬇️ Télécharger `fighters_32.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_32.zip)** |
| **`fighters_64.zip`** | Dalles **64px HD** (`128×64`, `256×64`) | ESP32-S3 (avec PSRAM) & Raspberry Pi | **[⬇️ Télécharger `fighters_64.zip`](https://github.com/red77290/ArcadeMatrix-Assets/releases/latest/download/fighters_64.zip)** |

Chaque archive inclut à la fois **`index.txt`** (lu par l'ESP32 [`FighterEngine`](https://github.com/red77290/ArcadeMatrix)) et **`index.json`** (lu par le Raspberry Pi [`FighterEngine`](https://github.com/red77290/ArcadeMatrix_RPI)), avec des fichiers `.fgt` compatibles nativement avec les deux plateformes.

---

## 💾 Installation sur la Carte MicroSD

1. Téléchargez **`fighters_32.zip`** et/ou **`fighters_64.zip`** selon la taille de vos dalles HUB75.
2. Décompressez l'archive **directement à la racine** de votre carte :
   - **ESP32 / ESP32-S3 (carte SD `FAT32` / `exFAT`)** : vérifiez la présence de `SD:/fighters_32/index.txt` (ou `SD:/fighters_64/index.txt`).
   - **Raspberry Pi (partition USB `DATA` exFAT)** : vérifiez la présence de `DATA:/fighters_32/index.json` (ou `DATA:/fighters_64/index.json`).
3. Réinsérez la carte MicroSD et activez les **Combattants (Fighter)** dans l'interface Web ArcadeMatrix !

---

## 🛠️ Extraire Vos Propres Personnages MUGEN

Utilisez `mugen_extractor/start_extractor.bat` (Windows) ou `./start_extractor.sh` (macOS / Linux) inclus dans **[`ArcadeMatrix-tools.zip`](https://github.com/red77290/ArcadeMatrix/releases/latest/download/ArcadeMatrix-tools.zip)**.

*Note : Les sprites des personnages appartiennent à leurs auteurs et ayants droit respectifs (Capcom / SNK / créateurs de la communauté MUGEN) et sont partagés à titre purement gratuit et non commercial.*

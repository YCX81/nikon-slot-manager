# Nikon Slot Manager

**English** · [简体中文](README.zh-CN.md) · [Live Demo ↗](https://ycx81.github.io/nikon-slot-manager/)

---

A single-file, zero-install, cross-platform browser tool for managing extended Custom Picture Control slots (`C-10`–`C-64` / `C32`, memory card `FWEXT/scXXXXXXXX.rec`, with full backward compatibility for legacy `FENESTRA/` cards) on Nikon cameras.

No USB drivers, bridge daemons, or CLI required: launch directly via **[GitHub Pages (Live Web App) ↗](https://ycx81.github.io/nikon-slot-manager/)**, or download the single self-contained file [`Nikon-Slot-Manager.html`](./Nikon-Slot-Manager.html) to run completely offline on **macOS, Windows, or Linux** (100% local processing, nothing is ever uploaded; automatically matches your system language and supports manual switching across **8 languages**: `English / 简体中文 / 繁體中文 / 日本語 / 한국어 / Deutsch / Français / Español`).

> **Hardware Verified On**: Nikon Z8 (`z8-extended` `C 4.71+` using `FWEXT/`, as well as legacy FW C 3.11 + Fenestra `slotcard.wlm` C32 / C64 using `FENESTRA/`). I designed the UI and packaging to be model-agnostic for future Nikon camera support.

![UI Overview (English)](assets/ui-en.jpg)

## Key Features

* **Direct Memory Card Live R/W (Zero Install, Never Scans `DCIM/`)**: In Chrome or Edge (both on GitHub Pages and local `file://`), click **📂 Open Card FWEXT** and pick the **`FWEXT`** subfolder on your memory card (legacy **`FENESTRA`** cards are also detected and opened seamlessly, with the active folder name shown in the status badge; if a parent directory contains both, `FWEXT/` takes priority) to read existing slots and write changes directly to `scXXXXXXXX.rec` in real time.
* **Universal Cross-Browser Fallback**: On Safari, Firefox, or mobile devices, loads card data in read-only mode (supporting both `FWEXT/` and legacy `FENESTRA/`) and exports the new `scXXXXXXXX.rec` generation file(s) via **💾 Save to Card (.zip)** — simply copy them into `FWEXT/` (or `FENESTRA/` on legacy cards) on your card.
* **All 55 Extended Slots (`C-10`–`C-64`) on One Screen**:
  * Compact 5-column pill grid for Photo & Video banks with **Sync Both** or independent per-bank editing, plus **C64 / C32** slot capacity selector.
  * **Inline Micro-Actions**: Set boot default (`★`), double-click or click `✎` to rename (`1–19` ASCII chars), drag-and-drop cards to swap (or click `⇄` to move/copy/swap), and delete (`×`, updates the `sc*.rec` generation index cleanly).
* **39 Built-in MIT-Licensed Film Presets + Batch `.NP3` / `.cube` / `.zip` / Folder Import**:
  * Click **⚡ Fill 39 Looks** or **Fill Filtered to Empty Slots** (preserves existing slots automatically) with smooth animated staging & card-write progress feedback.
  * Batch import via **＋ Batch .NP3** (multi-file select), **📁 Import Folder** (recursively scans folders for `.NP3` / `.cube` files), or drag-and-drop multiple `.NP3` / `.cube` / `.zip` packs or an entire folder anywhere onto the slot panel (auto-sorts naturally, skips macOS `._*` junk files, and fits `.cube` LUTs to Flexible Color `0310` `.NP3` locally via [`lut-to-np3 v1.3.4`](https://github.com/YCX81/lut-to-np3) on the Nikon Standard (`SD`) baseline with calibrated 1.25× chroma compensation).
* **Standard `.NP3` Pack Export**: Click **↓ Export .NP3** to export active slots or filtered library items as standard `NIKON/CUSTOMPC/PICCON01.NP3`–`PICCON99.NP3` + `SLOT-MAP.txt`, compatible with **Nikon NX Studio** and stock Flexible Color Nikon bodies.
* **Automatic System-Language Detection & 8 Languages**: Automatically detects your browser/OS language (falling back to English for other locales, with live `languagechange` tracking and `?lang=` override) and lets you switch anytime via the top-right selector between **English, 简体中文, 繁體中文, 日本語, 한국어, Deutsch, Français, and Español**.

## Quick Start

1. Open **[https://ycx81.github.io/nikon-slot-manager/](https://ycx81.github.io/nikon-slot-manager/)** or download [`Nikon-Slot-Manager.html`](./Nikon-Slot-Manager.html) and open it in Chrome or Edge.
2. Insert your camera memory card into a card reader, click **📂 Open Card FWEXT**, and select the **`FWEXT`** subfolder inside the card *(legacy **`FENESTRA`** cards are also supported seamlessly; do not pick the drive root)*.
3. Organize your slots:
   * Keep existing custom slots and append presets: click **Fill Filtered to Empty Slots**;
   * Batch fill from `C-10`: click **⚡ Fill 39 Looks**;
   * Add your own looks: drag `.NP3` or `.cube` files directly onto any slot.
4. In Chrome / Edge live R/W mode, every edit is flushed automatically (the green header pill tracks the active `head` generation). Safely eject the card, insert it into your camera, and power on.

> **Card Folder & Dual-Slot Note (e.g., Nikon Z8)**:
> * `z8-extended` `C 4.71+` uses **`FWEXT/`** as the primary card folder while remaining backward-compatible with legacy **`FENESTRA/`** cards. Nikon Slot Manager opens either folder directly and prioritizes `FWEXT/` if both exist in a parent directory.
> * When both CFexpress (Slot A) and SD (Slot B) cards are inserted and both contain a slot folder (`FWEXT/` or `FENESTRA/`), the camera prioritizes **Slot A (CFexpress)** at boot. Make sure you edit the folder on the card your camera boots from.

## Built-in Presets (39 · All MIT-Licensed)

> All 39 built-in presets and drag-and-drop `.cube` LUT fitting use the [`lut-to-np3 v1.3.4`](https://github.com/YCX81/lut-to-np3) **Nikon Standard (`SD`) baseline** (with calibrated 1.25× BT.601 chroma compensation) for accurate in-camera contrast, shadow depth, and color saturation.

| Category | Presets |
| :--- | :--- |
| **Fujifilm Open-Source Looks (4)** | PRO Neg. Hi, ACROS+R, ACROS+Ye, ACROS+G |
| **Cinema & Print Film (5)** | Kodak Vision3 50D / 2383, Vision3 250D / 2383, Vision3 500T / 2383, CineStill 800T (5219), Fuji Eterna Vivid / 3513 |
| **GRKit Film Recipes (6)** | Kodak Aerocolor IV, Fuji Eterna 500T / 3523XD, Kodak Tri-X 400, Tri-X / Red Filter, Eastman Double-X 5222, Ilford HP5 Plus 400 |
| **Classic Film Stocks (19)** | Portra 160, Portra 400, Portra 800, Gold 200, Ektar 100, Ektachrome E100D, Kodachrome 64, Fuji Pro 160C, Pro 400H, Fuji Pro 800Z, Provia 400X, Astia 100F, Velvia 50, Acros 100, Agfa Vista 200, Agfa Precisa 100, Kodak T-Max 400, Ilford Delta 100, Ilford XP2 |
| **Rich & Glossy Film (5)** | Kodak 2393 Print, Fuji Fortia SP 50, Kodak Portra 400 VC, Agfa Ultra 100, Superia X-TRA 400 |

### Official Vendor LUTs (Download Separately)

To respect vendor licensing terms, proprietary Fujifilm and Ricoh LUT files are not bundled in this public distribution. You can download official `.cube` LUTs from the vendors and drop them directly into Nikon Slot Manager (or fine-tune and preview them first in [`LUT → NP3`](https://ycx81.github.io/lut-to-np3/)):

* **Fujifilm Official LUT Downloads**: https://www.fujifilm-x.com/global/support/download/lut/
* **Ricoh GR Image Control Reference**: https://www.ricoh-imaging.co.jp/english/products/gr-3/feature/03/

## License & Third-Party Attributions

Released under the **MIT License**. This project incorporates and complies with the following MIT-licensed projects (full license texts are also embedded inside `Nikon-Slot-Manager.html` under `#third-party-license`):

* [`lut-to-np3`](https://github.com/YCX81/lut-to-np3) — Local `.cube` → Nikon Flexible Color `.NP3` fitting engine.
* [`nikon-flexible-color-picture-control`](https://github.com/ssssota/nikon-flexible-color-picture-control) — Copyright (c) 2025 TOMIKAWA Sotaro (**MIT**).
* [`spectral_film_lut`](https://github.com/JanLohse/spectral_film_lut) — Copyright (c) Jan Lohse (**MIT**).
* [`GRKit`](https://github.com/ahonn/GRKit) — Copyright (c) ahonn (**MIT**).
* [`t3mujinpack`](https://github.com/t3mujinpack/t3mujinpack) — Copyright (c) João Almeida (**MIT**).
* [`Film-Luts`](https://github.com/YahiaAngelo/Film-Luts) — Copyright (c) Yahia Angelo (**MIT**).
* [`derby-film`](https://github.com/joinfiber/derby-film) — Copyright (c) 2026 Derby contributors (**MIT**).

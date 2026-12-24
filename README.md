# Color Harmony Grader (v1.2)

**By AF-Photography**

An interactive **Subject-First 2D Color Harmony Wheel, Original-Source Eyedropper, and Batch Color Grader** built as a companion plugin for **Adobe Lightroom Classic** (Windows) and **Adobe Bridge / Camera Raw** (Windows; macOS untested).

> This tool was built for those who want to simplify their editing, respecting and exploring the rules of color harmony. You can adjust everything manually or let the program assist you — a great way to experiment with color combinations you don't usually reach for and bring your photos to the next level.

> Instead of fighting tiny three-wheel controls or guessing complementary hues, Color Harmony Grader extracts the real colors in your photograph, lets you assign **Hero**, **Supporting**, and **Quiet** color roles directly on the image or wheel, and translates color theory directly into Lightroom & Camera Raw Color Grading / Split Toning, HSL, and Camera Calibration sliders.

---

## Download

Grab the latest ready-to-install release archive from **[Releases](https://github.com/AF-Photography/color-harmony-grader/releases/latest)** (`ColorHarmonyGrader-v1.2.zip`).

- [CHANGELOG.md](CHANGELOG.md) — Version history (`v1.0.0` → `v1.1.0` → `v1.2.0`).
- [SECURITY.md](SECURITY.md) — Offline threat model, local IPC design, and `PlayerDebugMode` notice.
- [LICENSE](LICENSE) — End-user usage and **All Rights Reserved** terms.

---

## Architecture Overview

```mermaid
flowchart LR
    subgraph LR["Adobe Lightroom Classic (Windows)"]
        LUA["Lightroom Plugin Engine<br/>(Catalog, Develop, Observer, Batch)"]
        IPC["Local %TEMP% IPC<br/>(Session-tagged files)"]
        CSUI["AdobeWheelUI_v32.exe<br/>(Floating WinForms Sidebar + Eyedropper)"]
        LUA <--> IPC
        IPC <--> CSUI
    end

    subgraph BR["Adobe Bridge / Camera Raw"]
        CEP["HTML5 CEP Panel<br/>(Interactive Wheel & Role Controls)"]
        JSX["Bridge ExtendScript Engine<br/>(Preview Transfer, XMP & Batch)"]
        CEP <--> JSX
    end
```

---

## Key Features (v1.2)

### 1. Subject-First Color Roles & Palette Scope
- **Photo-First Role Assignment:** Assign any measured or sampled color as:
  - **Hero** — focal subject color driving the harmony anchor.
  - **Supporting** — secondary colors to preserve and harmonize.
  - **Quiet** — competing background colors to soften/subdue (with adjustable **Role Amount** `0–100%`).
- **Palette Scope Toggle:**
  - **Use colors already in my photo (`photo-only`)** — grades strictly within colors measured in the scene.
  - **Add the harmony colors too (`with-accents`)** — introduces complementary/harmony split-toning accents.

### 2. Interactive 2D Color Harmony Wheel
- **8 Color Theory Rules:** `Analogous`, `Complementary`, `Split-Complementary`, `Triadic`, `Square`, `Compound`, `Shades`, and `Monochromatic`.
- **Direct Wheel Manipulation:** Drag `Base`, `Shadows`, `Midtones`, `Highlights`, or `Accent` nodes directly on the wheel with live `Hi` / `Sh` routing markers and one-click **Swap Tone Split**.
- **Per-Zone Controls:** Independent zone Strength and optional Luminance controls alongside global Grade Strength, Spread Angle, **Color Grading Wheels ON/OFF**, **HSL Pop**, **Calib. Depth**, and **Skin Lock**.

### 3. Real Photo Color Extraction & Original-Source Eyedropper
- **JPEG & Embedded RAW Preview Scanner:** Reads JPEG Huffman DC blocks directly from thumbnails or embedded RAW previews (detecting 1–6 real chromatic clusters—never fake filler colors).
- **11×11 Loupe Eyedropper (Lightroom):** Click **Pick Colour from Photo** for a click-absorbing overlay above Lightroom (preventing accidental Lightroom zoom) that reads ungraded source pixels verified by luminance alignment.
- **Zoomable In-Panel Preview:** Zoom (`+` / `−` / `Fit`) and drag-pan inside the sidebar preview using unified draw/sample coordinate transforms.

### 4. Live Two-Way Sync, Before/After & Batch Grading
- **Two-Way Slider & `Ctrl+Z` Sync:** Syncs Lightroom slider edits, `Ctrl+Z` undo/redo, photo switches, and batch operations back onto the wheel.
- **Direct Before / After (`\` or `B/A`):** Toggles color-grading sliders directly while preserving Exposure, Crop, and non-color adjustments.
- **1-Step Undoable Batch Modes:**
  - **Batch: Exact** — copies full Develop settings (including Masks, excluding Crop) to selected photos in one catalog transaction.
  - **Batch: Adapt** — keeps your Harmony Rule, Spread, Strength, and Options while adapting Hero hue to each selected photo's measured palette.
  - **Batch: Auto** — analyzes each selected photo's dominant colors and best Harmony Rule independently.
- **One-Click `.xmp` Presets:** Exports clean UTF-8 Camera Raw / Lightroom `.xmp` presets.
- **Customizable Sidebar UI:** Lightroom-scoped Z-order (anchors immediately above Lightroom without covering other apps), live `A-` / `A+` font scaling, reorderable/toggleable sections, adjustable wheel size, and per-photo UI state persistence.

---

## System Requirements

| Host | OS Support | Notes |
| :--- | :--- | :--- |
| **Adobe Lightroom Classic** (`13.0+` / SDK `6.0+`) | **Windows 10 / 11** | Uses the included `AdobeWheelUI_v32.exe` companion sidebar inside `ColorHarmonyGrader.lrplugin`. |
| **Adobe Bridge & Camera Raw** | **Windows** *(macOS untested)* | ExtendScript + HTML5 CEP extension (`AdobeBridge_Plugin`). |

---

## Installation

### 1. Adobe Lightroom Classic (Windows)
1. Download `ColorHarmonyGrader-v1.2.zip` from **[Releases](https://github.com/AF-Photography/color-harmony-grader/releases/latest)** and extract it to a permanent folder.
2. Open **Adobe Lightroom Classic** → **File** → **Plug-in Manager...**.
3. Click **Add**, select the extracted `ColorHarmonyGrader.lrplugin` folder, and click **Done**.
4. Launch anytime from **Library** (or **File**) → **Plug-in Extras** → **Open Color Harmony Grader...**.

> **Windows SmartScreen Note:** `AdobeWheelUI_v32.exe` is an unsigned `.NET Framework 4.x` executable; Windows may ask you to confirm **More info → Run anyway** on first launch.

### 2. Adobe Bridge / Camera Raw (Windows)
1. Run `Install_Bridge_Plugin.bat` from the extracted release folder.
2. The installer copies `AdobeColorWheelBridge.jsx` + `ColorHarmonyCore.js` into Bridge's `Startup Scripts` and installs the CEP panel into `%APPDATA%\Adobe\CEP\extensions\AdobeColorWheelBridge`.
3. When prompted, choose whether to enable `PlayerDebugMode = 1` (required by Adobe Bridge for unsigned CEP panels; pass `/Y` for unattended installs). See [SECURITY.md](SECURITY.md) for details.

---

## Security & Privacy

- **100% Offline & Local:** Makes zero network requests, collects no telemetry, and uses no external accounts or API keys.
- **Hardened Input & Serialization:** Bridge uses a safe recursive-descent JSON parser (zero `eval()`), ExtendScript string escaping, safe DOM element creation (no `innerHTML`), and XML-escaped `.xmp` preset exports.
- See [SECURITY.md](SECURITY.md) for the full security model and how to report issues privately.

---

## License

**Copyright © 2026 AF-Photography. All rights reserved.**
See [LICENSE](LICENSE) for full terms. End users may download and run official releases for personal or commercial photo editing, but no permission is granted to copy, redistribute, decompile, or rebrand any part of this software without written permission from AF-Photography.

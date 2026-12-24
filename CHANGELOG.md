# Changelog

All notable changes across **v1.0.0 → v1.1.0 → v1.2.0** are documented below based on the implemented codebase.

---

## [1.2.0] — Streamlined Main Panel, Live Batch Sync, Z-Order Fix & Security Hardening

### Added
- **Live Cross-Photo & Post-Batch Lightroom Slider Sync**:
  - `HarmonyGrader.lua` writes an 8th metadata line (`sliderSig` via `computeCurrentSliderSyncPayload()`) into `lr_harmony_photo.txt` on every photo switch and refreshes the sync baseline immediately after `BATCH_EXACT`, `BATCH_ADAPT`, and `BATCH_AUTO`.
  - `ApplyIncomingSyncSignature(incomingSig, onPhotoSwitch)` in `AdobeWheelUI.cs` synchronizes the wheel, output swatches, zones, and checkboxes (`HSL Pop`, `Calib. Depth`, zone luminance) to Lightroom's actual sliders.
- **Promoted Main-Panel Options & Batch Section**:
  - Placed **Color Grading Wheels: ON/OFF**, **HSL Pop**, **Calib. Depth**, **Skin Lock**, and **Batch: Exact / Adapt / Auto** directly on the main panel inside a reorderable/toggleable `"options"` section.
- **Reset Grade Auto-Restore Setting & Header Toggle Placement**:
  - Added `ShouldResetGradeReapplyAutoScene` (`prefResetRestoresAutoApply`) in Studio Settings so **Reset Grade** can restore and re-apply the original **Auto Color** grade on auto-graded photos (or zero Lightroom sliders when disabled).
  - Moved **Show B/A** toggle into the **UI** Layout Customizer (`layShowBeforeAfterRect`).
- **Watchdog & IPC Hardening + Integration Suite**:
  - Session-tagged heartbeats (`lr_harmony_session.txt`, `HOST_SHUTDOWN|<sessionId>`), atomic command ring buffering (`FormatCommandRing`), dedicated asynchronous heartbeat task, and [tests/test_watchdog_ipc_integration.ps1](tests/test_watchdog_ipc_integration.ps1).
- **Public Release Security & Portability Hardening**:
  - Replaced `eval()` JSON parsing in `AdobeColorWheelBridge.jsx` with a pure-ES3 recursive-descent `parseSafeJson` parser.
  - Added `escapeExtendScriptString` and safe DOM element creation (removing `innerHTML` concatenation) in `CEP_Extension/index.html`.
  - Added XML escaping in `writeAcrPresetFile` (`AdobeColorWheelBridge.jsx`) and `QuickSaveNamedPreset` (`AdobeWheelUI.cs`).
  - Parameterized all test paths via `$env:TEMP`, `$PSScriptRoot`, and `os.getenv`, added `build.ps1`, CI workflow, `SECURITY.md`, and unified **Color Harmony Grader (AF-Photography)** naming.

### Changed & Fixed
- **Fixed cross-photo / post-batch wheel mismatch**: Preserved session-wide `crsSignatureHistory` across photo switches (capped at 64 entries) and updated `SendBatchCommand` to cache the active grade signature and clear stale cached entries in `photoStateStore`.
- **Replaced heuristic Scene Profiles & `Advanced` drawer**: Replaced the 10-profile classifier (`ClassifySceneProfile`) and `▼ Advanced` drawer in the Lightroom sidebar with a clean `"natural"` baseline driven by measured photo colors, `Skin Lock`, and `SelectBestHarmonyRule()`, renaming **Auto Scene** to **Auto Color**.
- **Fixed Z-order stacking with non-fullscreen windows**: Anchored `SyncZOrderWithLightroom()` via `GetWindow(lrHwnd, GW_HWNDPREV)` immediately above Lightroom rather than forcing above unrelated desktop windows.

---

## [1.1.0] — Subject-First Color Roles, Shared Core & Reliability Fixes

### Added
- **Shared Color Harmony Core (`ColorHarmonyCore.cs`, `ColorEngine.lua`, `ColorHarmonyCore.js`)**:
  - Role-aware subject-first color grading (**Hero**, **Supporting**, **Quiet**) with **Color Grading Wheels** vs **HSL Only** palette scope, **Skin Lock**, **HSL Pop**, and **Calibration Depth**.
  - Pure-Lua JPEG Huffman DC-block scanner & embedded RAW JPEG preview extractor (1–6 real detected photo clusters with zero fake filler colors).
  - Interactive in-panel photo preview zoom (`+` / `−` / `Fit`) and drag-pan with unified draw/sample transform (`CalculateTransformedImageRectangle`, `TrySamplePreviewColor`).
- **Responsive Accordion Sidebar & Customization**:
  - Rebuilt `AdobeWheelUI.cs` into a collapsible Lightroom-style dark sidebar with `A-`/`A+` live font scaling, customizable section order/visibility, adjustable wheel size (`Small` / `Medium` / `Large`), per-zone Strength & Luminance controls, and per-photo UI state persistence (`photoStateStore`).
- **One-Step Undoable Batch Grading**:
  - Added `Batch: Exact` (including Mask settings in Lightroom), `Batch: Adapt`, and `Batch: Auto` executed inside single catalog write transactions.
- **Automated Test Suite**: Added Lua, C#, and Bridge/CEP test suites under `tests/`.

### Fixed
- **Apply `STALE` rejection & startup race**: Unified photo identity tokens across `HarmonyGrader.lua` and `AdobeWheelUI.cs` (`__photoSeq` + `localIdentifier`), wrote an immediate heartbeat before launching the UI, and filtered stale `QUIT` commands across restarts.
- **Slider accuracy & two-way sync**: Removed conflicting `ColorGradeShadowHue/Sat` and `ColorGradeHighlightHue/Sat` keys, smoothed `0%–9%` Strength scaling, bounded Accent saturation deltas, and added `LrDevelopController.addAdjustmentChangeObserver` (`lr_harmony_lr_sync.txt`).
- **Auto-apply safety & original-source eyedropper**: Gated automatic grading on `ColorHarmonyCore.IsSafeForAutoApply`, aligned `EyedropperOverlayForm`'s 11×11 loupe 1:1 with the crosshair pixel, and added `LoadCroppedOriginalBitmap` + `TryAlignPhotoRectByLuminance`.
- **Direct Before / After & Lightroom-only Z-order**: Replaced backslash keystroke forwarding with direct `PREVIEW_BEFORE` Lightroom slider toggling and replaced global `TopMost = true` with `SyncZOrderWithLightroom()`.

---

## [1.0.0] — Initial Release (Lightroom Classic + Bridge / ACR)

### Added
- **Lightroom Classic Live Color Wheel (`ColorHarmonyGrader.lrplugin`)**: Floating C# WinForms companion wheel bridged asynchronously to Lightroom Classic (`HarmonyGrader.lua`).
- **8 Harmony Rules & Tone Split Routing**: Analogous, Complementary, Split-Complementary, Triadic, Square, Compound, Shades, and Monochromatic rules with clickable **Swap Tone Split** and live zone swatches.
- **No-Zoom Eyedropper & XMP Preset Export**: Full-screen click-absorbing overlay to sample colors without triggering Lightroom zoom, plus one-click `.xmp` preset saving.
- **Adobe Bridge & Camera Raw Plugin (`AdobeBridge_Plugin`)**: ExtendScript startup script (`AdobeColorWheelBridge.jsx`) and interactive HTML5 CEP panel (`CEP_Extension/index.html`) with `Install_Bridge_Plugin.bat` installer.

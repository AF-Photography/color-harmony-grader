# Security Policy — Color Harmony Grader (AF-Photography)

## Execution & Privacy Model

**Color Harmony Grader** operates **100% offline and locally** on the user's workstation:

- **No network activity:** Neither the Lightroom Classic plugin (`HarmonyGrader.lua` / `AdobeWheelUI_v32.exe`) nor the Adobe Bridge extension (`AdobeColorWheelBridge.jsx` / `CEP_Extension`) makes outbound HTTP requests, runs local web servers, opens network sockets, or collects analytics/telemetry.
- **No credentials or cloud storage:** No API keys, OAuth tokens, or external accounts are used.
- **Local image data:** Thumbnails (`lr_harmony_thumb.jpg`) and preview transfers are processed strictly in memory or inside the current user's `%TEMP%` directory.

---

## Known Security Considerations & Hardening

### 1. Lightroom Local IPC (`%TEMP%`)
`HarmonyGrader.lua` and `AdobeWheelUI_v32.exe` communicate via session-tagged files in the user's `%TEMP%` directory (`lr_harmony_cmd.txt`, `lr_harmony_photo.txt`, `lr_harmony_heartbeat.txt`, `lr_harmony_session.txt`, `lr_harmony_ack.txt`, `lr_harmony_lr_sync.txt`).
- On standard single-user Windows installations, `%TEMP%` (`%LOCALAPPDATA%\Temp`) is scoped to your Windows user account.
- **Recommendation:** Do not install `ColorHarmonyGrader.lrplugin` into a shared multi-user directory where untrusted users have write access to `ipc_dir.txt`, and only run on trusted workstations (another local process running under the same user account could write to `%TEMP%\lr_harmony_cmd.txt`).

### 2. Adobe Bridge `PlayerDebugMode` Registry Setting
Because `CEP_Extension` is not signed with a paid Adobe ZXP certificate, Adobe Bridge requires `PlayerDebugMode = "1"` under `HKCU\Software\Adobe\CSXS.7..12` to load the CEP panel.
- `Install_Bridge_Plugin.bat` notifies you of this trade-off and asks for explicit `[Y/N]` confirmation before modifying the registry.
- Enabling `PlayerDebugMode` disables CEP signature verification for **all** CEP extensions installed under your Windows user profile. If you only want signed extensions, choose `N` and use Bridge's native ScriptUI panel (**Tools → Open Color Harmony Grader...**) instead.

### 3. Unsigned Windows Companion Binary (`AdobeWheelUI_v32.exe`)
Prebuilt releases include an unsigned `.NET Framework 4.x` executable compiled directly from `ColorHarmonyGrader.lrplugin/AdobeWheelUI.cs` and `ColorHarmonyGrader.lrplugin/ColorHarmonyCore.cs`.
- Windows SmartScreen may warn on first launch for unsigned binaries.
- You can inspect the complete C# source and compile `AdobeWheelUI_v32.exe` locally with `.\build.ps1`.

### 4. Bridge CEP / ExtendScript Input Handling
- `CEP_Extension/index.html` escapes all string arguments passed to `CSInterface.evalScript` via `escapeExtendScriptString` and avoids `innerHTML` interpolation.
- `AdobeColorWheelBridge.jsx` parses JSON payloads via a pure-ES3 recursive-descent parser (`parseSafeJson`) without `eval()` and XML-escapes all `.xmp` preset values via `xmlEscape`.

---

## Reporting a Vulnerability

If you discover a security issue in Color Harmony Grader, please **do not** post exploit details in public issues before coordination. Contact **AF-Photography** privately via GitHub Security Advisories (if enabled on the repository) or direct maintainer contact with:
1. Affected component (`ColorHarmonyGrader.lrplugin` or `AdobeBridge_Plugin`) and version.
2. Steps to reproduce or proof-of-concept.
3. Expected vs. actual behavior.

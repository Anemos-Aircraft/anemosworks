# Downloads

## Latest Release — v2.2.1 (Windows x64)

- **Installer, Server & Tray Binary:** [`AnemosWorks-MCP-v2.2.1-win64.exe`](https://github.com/Anemos-Aircraft/anemosworks/releases/download/v2.2.1/AnemosWorks-MCP-v2.2.1-win64.exe)
- **Checksums:** [`SHA256SUMS.txt`](https://github.com/Anemos-Aircraft/anemosworks/releases/download/v2.2.1/SHA256SUMS.txt)
- **Release Notes:** [v2.2.1 on GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/tag/v2.2.1)
- **License Portal:** [work.anemosaircraft.com](https://work.anemosaircraft.com/)

`AnemosWorks-MCP-v2.2.1-win64.exe` (`126,802,944` bytes, `SHA-256: 9101c2081cfce836142e3e45aad0d01bec2e78c9e76f2bf03a59fd2e3f29ecef`) includes the native RU/EN dark brandbook PySide6 GUI installer, system tray popover with mini timer & build-pacing settings UI, 781 MCP tools (including 300 Blender tools, full KiCad 10 Schematic/Pro Suite, and AutoCAD Power/Pro Suite), lock-safe upgrades with in-place MCP config updates, hardware-bound Ed25519 7-day lease activation, and signed OTA auto-updates.

## Installation & Activation

1. Generate your license key (using your name or nickname) at [work.anemosaircraft.com](https://work.anemosaircraft.com/).
2. Download `AnemosWorks-MCP-v2.2.1-win64.exe` from [GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/latest).
3. Double-click the executable for the bilingual RU/EN GUI wizard, or run headless CLI installation:

```powershell
.\AnemosWorks-MCP-v2.2.1-win64.exe install --full-name "First Last" --license-key 0000-0000-0000-0000 --client "All AI"
```

Optional scoped tool profile (`full`, `cad`, `autocad`, `ansys`, `kicad`, `blender`, `blender_concert`, `blender_cad`, or `standards`):

```powershell
.\AnemosWorks-MCP-v2.2.1-win64.exe install --full-name "First Last" --license-key 0000-0000-0000-0000 --client "All AI" --profile cad
```

Open the standalone RU/EN timer & build-pacing mini settings window:

```powershell
.\AnemosWorks-MCP-v2.2.1-win64.exe settings
```

[Back to the overview](../README.md)

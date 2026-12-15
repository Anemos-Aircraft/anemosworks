# Downloads

## Latest Release — v2.1.1 (Windows x64)

- **Installer, Server & Tray Binary:** [`AnemosWorks-MCP-v2.1.1-win64.exe`](https://github.com/Anemos-Aircraft/anemosworks/releases/download/v2.1.1/AnemosWorks-MCP-v2.1.1-win64.exe)
- **Checksums:** [`SHA256SUMS.txt`](https://github.com/Anemos-Aircraft/anemosworks/releases/download/v2.1.1/SHA256SUMS.txt)
- **Release Notes:** [v2.1.1 on GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/tag/v2.1.1)
- **License Portal:** [work.anemosaircraft.com](https://work.anemosaircraft.com/)

`AnemosWorks-MCP-v2.1.1-win64.exe` (`123,981,824` bytes, `SHA-256: e30795678b796e97dfb6dbda1ece2b23090cfb2aca1e1f0a7b7ccea80e266e2d`) includes the native RU/EN dark brandbook PySide6 GUI installer & system tray popover, 465 MCP tools (with full KiCad 10 Schematic/Pro Suite and AutoCAD Power/Pro Suite), hardware-bound Ed25519 7-day lease activation, and signed OTA auto-updates.

## Installation & Activation

1. Generate your license key (using your name or nickname) at [work.anemosaircraft.com](https://work.anemosaircraft.com/).
2. Download `AnemosWorks-MCP-v2.1.1-win64.exe` from [GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/latest).
3. Double-click the executable for the bilingual RU/EN GUI wizard, or run headless CLI installation:

```powershell
.\AnemosWorks-MCP-v2.1.1-win64.exe install --full-name "First Last" --license-key 0000-0000-0000-0000 --client "All AI"
```

Optional scoped tool profile (`full`, `cad`, `autocad`, `ansys`, `kicad`, or `standards`):

```powershell
.\AnemosWorks-MCP-v2.1.1-win64.exe install --full-name "First Last" --license-key 0000-0000-0000-0000 --client "All AI" --profile cad
```

[Back to the overview](../README.md)

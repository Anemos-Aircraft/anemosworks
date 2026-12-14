# Downloads

## Latest Release — v2.1.0 (Windows x64)

- **Installer, Server & Tray Binary:** [`AnemosWorks-MCP-v2.1.0-win64.exe`](https://github.com/Anemos-Aircraft/anemosworks/releases/download/v2.1.0/AnemosWorks-MCP-v2.1.0-win64.exe)
- **Checksums:** [`SHA256SUMS.txt`](https://github.com/Anemos-Aircraft/anemosworks/releases/download/v2.1.0/SHA256SUMS.txt)
- **Release Notes:** [v2.1.0 on GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/tag/v2.1.0)
- **License Portal:** [work.anemosaircraft.com](https://work.anemosaircraft.com/)

`AnemosWorks-MCP-v2.1.0-win64.exe` is compiled for Windows x64 (`SHA-256: 4ec2be793d925b7237a8f075718dc35a1ee9c37909ce20c3635bbce63d2897e4`). It enforces hardware-bound Ed25519 7-day lease activation, verifies signed OTA updates, and includes a lightweight Windows System Tray agent.

## Installation & Activation

1. Generate your license key at [work.anemosaircraft.com](https://work.anemosaircraft.com/).
2. Download `AnemosWorks-MCP-v2.1.0-win64.exe` from [GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/latest).
3. Run the installer to activate this workstation, configure detected AI clients, and launch the System Tray agent:

```powershell
.\AnemosWorks-MCP-v2.1.0-win64.exe install --full-name "First Last" --license-key 0000-0000-0000-0000 --client "All AI"
```

Optional scoped tool profile (`full`, `cad`, `autocad`, `ansys`, `kicad`, or `standards`):

```powershell
.\AnemosWorks-MCP-v2.1.0-win64.exe install --full-name "First Last" --license-key 0000-0000-0000-0000 --client "All AI" --profile cad
```

[Back to the overview](../README.md)

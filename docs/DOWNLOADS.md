# Downloads

## Latest Release — v2.0.0 (Windows x64)

- **Installer & Server Binary:** [`AnemosWorks-MCP-v2.0.0-win64.exe`](https://github.com/Anemos-Aircraft/anemosworks/releases/download/v2.0.0/AnemosWorks-MCP-v2.0.0-win64.exe)
- **Checksums:** [`SHA256SUMS.txt`](https://github.com/Anemos-Aircraft/anemosworks/releases/download/v2.0.0/SHA256SUMS.txt)
- **Release Notes:** [v2.0.0 on GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/tag/v2.0.0)
- **License Portal:** [work.anemosaircraft.com](https://work.anemosaircraft.com/)

`AnemosWorks-MCP-v2.0.0-win64.exe` is compiled for Windows x64 and enforces hardware-bound Ed25519 license activation against `work.anemosaircraft.com`.

## Installation & Activation

1. Generate your license key at [work.anemosaircraft.com](https://work.anemosaircraft.com/).
2. Download `AnemosWorks-MCP-v2.0.0-win64.exe` from [GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/latest).
3. Run the installer to bind your license and automatically register the MCP server in detected AI clients:

```powershell
.\AnemosWorks-MCP-v2.0.0-win64.exe install --full-name "First Last" --license-key 0000-0000-0000-0000 --client "All AI"
```

Optional scoped tool profile (`full`, `cad`, `autocad`, `ansys`, `kicad`, or `standards`):

```powershell
.\AnemosWorks-MCP-v2.0.0-win64.exe install --full-name "First Last" --license-key 0000-0000-0000-0000 --client "All AI" --profile cad
```

[Back to the overview](../README.md)

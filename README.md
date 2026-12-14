<p align="center">
  <img src="assets/banner.svg" alt="AnemosWorks: AI CAD, ECAD &amp; ANSYS Automation" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Anemos-Aircraft/anemosworks/releases/latest">Download v2.1.0</a> ·
  <a href="https://work.anemosaircraft.com/">Get License Key</a> ·
  <a href="docs/DOWNLOADS.md">Downloads</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="docs/VALIDATION.md">Validation</a> ·
  <a href="https://github.com/Anemos-Aircraft/anemosworks/issues">Issues</a>
</p>

AnemosWorks connects AI assistants directly to local engineering software over the Model Context Protocol (MCP): **SOLIDWORKS** (+ Visualize, CAM, Flow Simulation, Inspection, Plastics, PDM, Composer), **Autodesk Fusion**, **AutoCAD**, **KiCad**, **ANSYS**, and an offline **ISO / GOST engineering standards handbook**.

## Status

**v2.1.0 (Windows x64)** is live on [GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/tag/v2.1.0) as a native compiled installer/server binary with 7-day Ed25519 hardware-bound leases, OTA auto-updates, and a lightweight Windows System Tray agent managed via [work.anemosaircraft.com](https://work.anemosaircraft.com/).

This public repository holds documentation, validation reports, and compiled binary releases. Engine source code lives in a private repository.

## What it can do

- **SOLIDWORKS & Visualize:** parametric 2D/3D sketches, features, assemblies, sheet metal, weldments, drawings (DXF/PDF/native), feature recognition/rebuild, photorealistic raytracing & 360° turntables via SOLIDWORKS Visualize & Boost, plus CAM, Flow Simulation, Inspection FAI reports, Plastics, PDM, and Composer.
- **Autodesk Fusion:** 121 shared CAD operations plus `adsk.cam` CNC toolpaths and sheet-metal K-factor flat-pattern DXF generation.
- **AutoCAD:** 2D/3D entities, LISP & command automation, ESKD/GOST title blocks & BOM, 2D sheet nesting (material utilization %), revision DXF diff overlay, ESKD audit, DXF/PDF vectorization, and sheet-set PDF publishing.
- **KiCad ECAD:** offline `.kicad_pcb` / `.kicad_sch` parsing & creation, IPC-2221/2141 trace/impedance/clearance/via calculators, ERC/DRC, factory Gerber/Excellon/PnP/BOM/IPC-2581 packages, Altium/Eagle/PADS import, SPICE analysis, panelization, 3D PDF/STEP/DXF export, and automated bridges to CAD enclosures and ANSYS thermal/modal studies.
- **ANSYS:** persistent Mechanical, Fluent, and MAPDL/DPF sessions; aero polars, 1-way/2-way FSI, CLT Tsai-Wu/Hashin/Puck composite layups & ACP, fatigue & drop-test, UAV longitudinal stability, mesh convergence, propeller MRF, closed-loop CAD optimization, FENSAP-ICE, TurboGrid, optiSLang, Motion, and HTML/PDF reports.
- **Offline ISO / GOST Handbook:** deterministic ISO 286-1 / GOST 25347 fits, metric/BSP/Tr threads, rolling bearings, circlip/keyway/O-ring grooves, structural stock profiles, and 1D tolerance stack-up.
- **All AI Clients & Scoped Profiles:** configures Claude Desktop, Claude Code, Antigravity, Gemini CLI, ChatGPT / Codex, Cursor, and VS Code with `--profile full|cad|autocad|ansys|kicad|standards`.

## Releases & Activation

1. Obtain a `0000-0000-0000-0000` license key at [work.anemosaircraft.com](https://work.anemosaircraft.com/).
2. Download `AnemosWorks-MCP-v2.1.0-win64.exe` from [GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/latest) (verify with `SHA256SUMS.txt`).
3. Run:

```powershell
.\AnemosWorks-MCP-v2.1.0-win64.exe install --full-name "First Last" --license-key 0000-0000-0000-0000 --client "All AI"
```

See [docs/DOWNLOADS.md](docs/DOWNLOADS.md) for checksums and profile options.

## Author

**Anemos Aircraft** ([anemosaircraft.com](https://anemosaircraft.com)) — Maksim Akhmadulin ([pilotarbuza.com](https://pilotarbuza.com))  
Bugs and feature requests: [GitHub Issues](https://github.com/Anemos-Aircraft/anemosworks/issues).

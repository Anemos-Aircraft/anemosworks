<p align="center">
  <img src="assets/banner.svg" alt="AnemosWorks: AI CAD, ECAD &amp; ANSYS Automation" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Anemos-Aircraft/anemosworks/releases/latest">Download v2.2.1</a> ·
  <a href="https://work.anemosaircraft.com/">Get License Key</a> ·
  <a href="docs/DOWNLOADS.md">Downloads</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="docs/VALIDATION.md">Validation</a> ·
  <a href="https://github.com/Anemos-Aircraft/anemosworks/issues">Issues</a>
</p>

AnemosWorks connects AI assistants directly to local engineering software over the Model Context Protocol (MCP): **SOLIDWORKS** (+ Visualize, CAM, Flow Simulation, Inspection, Plastics, PDM, Composer), **Autodesk Fusion**, **AutoCAD**, **KiCad**, **ANSYS**, **Blender** (300 tools), and an offline **ISO / GOST engineering standards handbook**.

## Status

**v2.2.1 (Windows x64)** is live on [GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/tag/v2.2.1) as a native compiled RU/EN PySide6 GUI installer, Windows System Tray agent with built-in mini timer/pacing settings UI (plus standalone `settings` window), and 781-tool MCP server binary with 7-day Ed25519 hardware-bound leases, signed OTA auto-updates, and management via [work.anemosaircraft.com](https://work.anemosaircraft.com/).

This public repository holds documentation, validation reports, and compiled binary releases. Engine source code lives in a private repository.

## What it can do

- **SOLIDWORKS & Visualize:** parametric 2D/3D sketches, features, assemblies, sheet metal, weldments, drawings (DXF/PDF/native), feature recognition/rebuild, photorealistic raytracing & 360° turntables via SOLIDWORKS Visualize & Boost, plus CAM, Flow Simulation, Inspection FAI reports, Plastics, PDM, and Composer.
- **Autodesk Fusion:** 121 shared CAD operations plus `adsk.cam` CNC toolpaths and sheet-metal K-factor flat-pattern DXF generation.
- **AutoCAD (Power & Pro Suite):** 2D/3D entities, hatches, regions, PEDIT, align, solids/booleans, LISP & command automation, ESKD/GOST title blocks & BOM, Excel/CSV ГОСТ 2.106 bidirectional BOM sync, PDF vectorization (`PDFIMPORT` + `pypdfium2`), CNC nesting with common-line cutting & micro-tabs + ISO G-code, electrical SLD, P&ID diagrams, architectural AEC floor plans, multi-sheet ESKD drawing albums, revision DXF diff overlay, and offline `ezdxf` engine.
- **KiCad 10 ECAD (Schematic & Pro Suite — 45 tools):** full `.kicad_sch` schematic capture (library symbol embedding, auto-wiring, power rails, hierarchical sheets, subcircuit presets with E24 math & zero-error ERC), FreeRouting Specctra `.dsn`/`.ses` bridge, differential-pair & serpentine meander routing, factory DFM check (JLCPCB/PCBWay/Rezonit/OSHPark) + standalone Interactive HTML BOM, live IPC API bridge, IPC-2221/2141 calculators, ERC/DRC, factory Gerber/Excellon/PnP/BOM/IPC-2581 packages, Altium/Eagle/PADS import, SPICE analysis, panelization, 3D PDF/STEP/DXF export, and automated bridges to CAD enclosures and ANSYS thermal/modal studies.
- **ANSYS:** persistent Mechanical, Fluent, and MAPDL/DPF sessions; aero polars, 1-way/2-way FSI, CLT Tsai-Wu/Hashin/Puck composite layups & ACP, fatigue & drop-test, UAV longitudinal stability, mesh convergence, propeller MRF, closed-loop CAD optimization, FENSAP-ICE, TurboGrid, optiSLang, Motion, and HTML/PDF reports.
- **Blender (300 tools):** modeling, shading & PBR, animation, concert LED/VJ/DMX/SMPTE show tools, character rigging, Geometry Nodes, environments & architecture, physics simulations, VFX/compositing, Grease Pencil v3 / NPR, and Unity/UE5/Three.js/3D-print export.
- **Offline ISO / GOST Handbook:** deterministic ISO 286-1 / GOST 25347 fits, metric/BSP/Tr threads, rolling bearings, circlip/keyway/O-ring grooves, structural stock profiles, and 1D tolerance stack-up.
- **All AI Clients & Scoped Profiles:** configures Claude Desktop, Claude Code, Antigravity, Gemini CLI, ChatGPT / Codex, Cursor, and VS Code with `--profile full|cad|autocad|ansys|kicad|blender|blender_concert|blender_cad|standards`.
- **Timer & Build Pacing Settings (RU/EN):** configurable minimum build time (`0–240 min`), auto/manual step count (`6–500`), `Staged`/`Even` rhythm, checkpoint count & mode, autosave without timer, or full disable — accessible from the System Tray popover, standalone `settings` window, or GUI installer.

## Releases & Activation

1. Obtain a `0000-0000-0000-0000` license key (paired with your name or nickname) at [work.anemosaircraft.com](https://work.anemosaircraft.com/).
2. Download `AnemosWorks-MCP-v2.2.1-win64.exe` from [GitHub Releases](https://github.com/Anemos-Aircraft/anemosworks/releases/latest) (verify with `SHA256SUMS.txt`).
3. Double-click the executable to launch the bilingual RU/EN dark GUI setup wizard, or run via CLI:

```powershell
.\AnemosWorks-MCP-v2.2.1-win64.exe install --full-name "First Last" --license-key 0000-0000-0000-0000 --client "All AI"
```

Open the standalone timer & build-pacing mini settings window:

```powershell
.\AnemosWorks-MCP-v2.2.1-win64.exe settings
```

See [docs/DOWNLOADS.md](docs/DOWNLOADS.md) for checksums and profile options.

## Author

**Anemos Aircraft** ([anemosaircraft.com](https://anemosaircraft.com)) — Maksim Akhmadulin ([pilotarbuza.com](https://pilotarbuza.com))  
Bugs and feature requests: [GitHub Issues](https://github.com/Anemos-Aircraft/anemosworks/issues).

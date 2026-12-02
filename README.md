# Awesome 3D Printing Agents

A shortlist of tools, MCP servers, and reference docs for agents that work with printable models, slicers, and printers. The initial list focuses on filament printing. Capabilities are based on project documentation and have yet to be tested in this repo.

| If you need to… | Start here |
| --- | --- |
| Create a dimensioned part from code | OpenSCAD or CadQuery |
| Measure an STL or check whether it is watertight | trimesh |
| Inspect objects, units, or build items in a 3MF | lib3mf |
| Generate G-code from a known printer profile | PrusaSlicer or OrcaSlicer |
| Read printer status or job progress | Moonraker or OctoPrint API, depending on the host |
| Give an MCP client access to a printer | Match a server below to the printer and firmware |

## Model files and slicing

| Tool | Interface | Use it for |
| --- | --- | --- |
| [OpenSCAD](https://files.openscad.org/documentation/manual/OpenSCAD_User_Manual.pdf#page=41) | CLI | Render parametric `.scad` source to STL or generate a PNG preview. |
| [CadQuery](https://cadquery.readthedocs.io/en/latest/) | Python | Build parametric solids and export editable STEP files or meshes for slicing. |
| [trimesh](https://trimesh.org/) | Python | Read mesh bounds, check watertightness, and inspect connected components. Confirm the intended units when measuring STL files. |
| [lib3mf](https://github.com/3MFConsortium/lib3mf) | Library and bindings | Inspect standard 3MF model data. Use the originating slicer to interpret vendor-specific project settings or sliced plates. |
| [PrusaSlicer](https://github.com/prusa3d/PrusaSlicer) | CLI and GUI | Slice with saved presets and review the resulting toolpaths. Use the installed version’s `--help` for its command-line options. |
| [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer) | CLI and GUI | Slice with Orca printer, filament, and process presets. Check CLI options in the installed build. |
| [CuraEngine](https://github.com/Ultimaker/CuraEngine) | CLI | Generate G-code using the Cura slicing engine with a matching machine definition and settings. |

## Printer APIs and MCP servers

| Tool | Interface | Use it for |
| --- | --- | --- |
| [Moonraker](https://moonraker.readthedocs.io/en/latest/external_api/introduction/) | HTTP and JSON-RPC | Query Klipper printer objects, subscribe to status updates, and manage files and print jobs. |
| [OctoPrint](https://docs.octoprint.org/en/main/api/) | REST and push updates | Read printer and job status and manage files and jobs on an OctoPrint host. |
| [mcp-3D-printer-server](https://github.com/DMontgomery40/mcp-3D-printer-server) | MCP | Connect to several printer backends, including Bambu Lab, Moonraker, and OctoPrint. Check the setup docs for backend-specific capabilities. |
| [Kiln](https://github.com/codeofaxel/Kiln) | CLI and MCP | Evaluate an integrated workflow for model generation, slicing, and printer control. Check the supported printer list before setup. |
| [mcp-printer](https://github.com/Villocity-Labs/mcp-printer) | MCP | Connect a local MCP client to an OctoPrint or Moonraker host. |

## Resources

- [Printables](https://www.printables.com/) has downloadable models. Check each model’s license and record its source when reusing it.
- [3MF Consortium implementation](https://github.com/3MFConsortium/lib3mf) links to the format specification and the extensions implemented by the library.

## Projects to investigate

The projects below came from an initial discovery pass and have not been independently checked for current status, capabilities, license, or compatibility. They are leads for review, not recommendations or verified entries. Add the canonical project or documentation link and confirm the details before moving an item into the main lists. A ★ marks items the discovery notes considered especially relevant to a Bambu, OrcaSlicer, Bambuddy, OpenSCAD, and self-hosted workflow; it is not a quality rating.

### End-to-end agents and printer control

- ★ Kiln — integrated model design, slicing, printing, and monitoring workflow.
- ★ mcp-3D-printer-server — multi-vendor printer control, mesh handling, slicing, and Blender integration.
- ★ bambu-printer-mcp — Bambu-focused printer control and slicer integration.
- PrintMCP — model discovery, headless slicing, and printing through OctoPrint.
- OctoEverywhere MCP — remote printer integration through OctoEverywhere.
- Printable MCP — parametric CAD, previews, printability checks, and slicing.
- Eyalm321/bambu-mcp — LAN-based Bambu slicing, upload, print, and monitoring tools.
- mcp-raker — Moonraker API tools, including queues, sensors, webcams, and Spoolman.
- Villocity Labs MCP Printer — local-first OctoPrint and Klipper integration.
- Official Prusa MCP — manufacturer-supported Prusa Connect integration.

### Slicer integration and preparation

- ★ OrcaMCP — OrcaSlicer fork exposing slicer controls to MCP clients.
- Anycubic Slicer MCP — agent-controlled slicing, previews, diagnostics, and tuning.
- Melt3D Nonplanar Slicer MCP — cloud nonplanar slicing through MCP.
- ★ Bambu Print Prep MCP — local mesh cutting, scaling, and repair for Bambu Studio.
- Bambu Gateway MCP — slicing and printing through Bambu Gateway.
- ★ BambuStudio Advisor MCP — compare slicing configurations using Bambu Studio.
- ★ Slicewise — preset auditing, geometry checks, floating-part detection, and clearances.
- BambuStudio MCP — geometry inspection, project settings, and comparative slicing.
- Bambu CLI — command-line slicing, preflight, printing, and monitoring.
- SlicerX — experimental Rust CAD and slicer project with CLI and MCP interfaces.

### Parametric CAD and design agents

- ★ Text-to-CAD — agent-oriented CAD tooling with harness integrations.
- ★ CadQuery MCP — execute CadQuery, inspect and render geometry, and export CAD files.
- ★ GenCAD — headless FreeCAD integration with visual feedback.
- ★ TextoCAD — generate editable CadQuery or OpenSCAD models.
- ★ Local Text-to-CAD — offline parametric specifications translated into geometry.
- CAD Agent — generate CadQuery from drawings with visual critique and geometric checks.
- FreeCADTool — parametric FreeCAD automation with local or remote inference.
- ★ RobertCoop/openscad-mcp — OpenSCAD measurements, interference checks, and printability tools.
- ★ simple-3d-modeling-mcp — OpenSCAD and BOSL2 modeling with previews and measurements.
- alexlenk/openscad-mcp — multi-angle rendering for generated designs.
- petrijr/openscad-mcp — OpenSCAD CLI validation, rendering, and export.
- fboldo/openscad-mcp-server — iterative OpenSCAD workflow with STL and PNG output.
- OpenSCAD-MCP-Server — local OpenSCAD generation and preview tools.
- ★ build123d-mcp — build123d generation, inspection, validation, and export.
- 3dp-mcp-server — build123d-based modeling aimed at 3D printing.
- FreeCAD MCP — general FreeCAD integration for agents.
- Blender MCP — agent-driven Blender modeling and scene manipulation.
- Jarvis Onshape MCP — agent-driven Onshape modeling.
- Fusion360 Claude Ultimate — natural-language Fusion 360 control.
- ★ Nurb — agentic CAD with print-time and material-cost estimates.

### Print farm and production management

- ★ Bambuddy MCP — MCP tools for Bambuddy production management.
- ★ Print Concierge — Bambuddy workflows with human-approved print queueing.
- ★ Printshop MCP — Bambuddy and Spoolman integration for projects, stock, and queue management.
- Bambu Sentinel MCP — fleet, queue, filament, and cost management.
- smarthomeaf/bambu-mcp — self-hosted Bambu integration using Home Assistant.
- 3DPrint Doctor — printability, cost quoting, monitoring, and photo-based defect diagnosis.

### Diagnostics, calibration, and engineering

- ★ Phyx3D — pre-print simulation and engineering analysis through MCP.
- FlowSlice AI — OrcaSlicer calibration, material, profile, and troubleshooting assistant.
- 3D Printer Expert — agent skills for Klipper logs, firmware, configuration, and troubleshooting.
- AgenticAI-FDM-Printing — experimental vision-guided print diagnosis and parameter adjustment.
- ★ Obico — self-hostable failure detection and printer monitoring (supporting computer vision).
- OctoEverywhere Gadget — hosted print-failure detection (supporting computer vision).
- Gadget API — API access to OctoEverywhere failure detection (supporting computer vision).

### Agent skills and reusable workflows

- ★ Official OrcaSlicer MCP Skills — slicer tools, calibration, settings, and workflows.
- ★ print3d-designer — Hermes-compatible build123d design, checking, and slicing skill.
- ★ Bambu Studio AI — model discovery, CAD, printability, and printer monitoring workflows.
- ★ Fabula — agent skill for print-ready Bambu slicer projects.
- skill-3d-printing — OpenSCAD patterns and printing context.
- 3d-print-skill — parametric engineering workflow and printer profiles.
- autofab-skills — portable desktop FDM printing skills.
- freecad-3dprint — FreeCAD build, validation, rendering, and slicing scripts.
- Clarvis AI — conversational printing agent with modular printing services.

### Generative 3D models and services

These include diffusion and specialized generative models, not only LLM-based tools. Check model and service terms before commercial use.

- ★ Meshy MCP — hosted text/image-to-3D and mesh checking tools.
- ★ ForMesh3D — self-hosted generation models with mesh processing.
- ★ gen3dhub — CLI for running 3D generation models.
- Local Mesh — local image-to-mesh generation interface.
- Image-to-3D Studio — self-hosted generation service with multiple backends.
- 3Dify — photo-to-STL workflow with mesh repair.
- Image to STL — image-to-mesh generation and printable mesh processing.
- Hunyuan3D 2.1 — image-conditioned 3D shape generation and texturing.
- TRELLIS / TRELLIS.2 — generative 3D asset models.
- TripoSR — single-image 3D reconstruction.
- TripoSG — image-conditioned 3D shape generation.
- Stable Fast 3D — image-to-textured-mesh reconstruction.
- InstantMesh — single-image 3D mesh reconstruction.
- PrintPal MCP — hosted printing assistant with discovery, troubleshooting, and design tools.
- PrintPal CAD Agent — iterative parametric CAD generation.
- Zoo Design Studio — agent-assisted editable CAD.
- Backflip — AI-assisted reconstruction of meshes, photos, and drawings into CAD.
- MakerWorld MakerLab — Bambu AI-assisted model generators.
- Tripo AI — commercial image/text-to-3D service.
- Hyper3D Rodin — generative 3D assets with mesh export.

### Filament knowledge, benchmarks, and reproducible builds

- ★ 3dprint-oracle — MCP knowledge server for printing materials and filament.
- ★ Spoolman MCP — agent access to Spoolman filament inventory.
- ★ LLM4GCode — evaluation of LLM understanding and editing of additive manufacturing G-code.
- ★ CADGenBench — benchmark for CAD generation and editing, including an agent baseline.
- LLM-3D-Print — research implementation for LLM-based print monitoring and control.
- Text-to-CadQuery — natural-language generation of executable CadQuery scripts.
- Text2CAD-Bench — benchmark for parametric CAD generation.
- TextCAD-Bench — evaluation framework for text-to-CAD models.
- Large Language Models for Computer-Aided Design — survey of LLM applications in CAD.
- ★ Estampo — reproducible print build system with code-based CAD, CI slicing, and tracked settings.

### Related discovery lists

- Awesome Bambu Lab — Bambu ecosystem projects and integrations.
- Awesome CAD Agent — CAD agents, MCP servers, skills, and harness integrations.
- Awesome Hardware Skills — agent skills for physical hardware.
- Awesome 3D Skills — AI tooling for CAD, Blender, and 3D environments.
- HardwareMCP — directory comparing 3D printer MCP implementations.

### Conventional vision and automation

Computer vision and non-LLM automation can provide observations and actions to an agent, but should remain distinct from LLM tools. Obico, OctoEverywhere Gadget, and Gadget API are listed above for this supporting role.

## Scripts to add

- **Mesh report** — Take an STL or 3MF and emit JSON with bounds, units when known, component count, and watertightness. Report unknown units explicitly.
- **Slice locally** — Take a model and explicit printer, nozzle, filament, and process settings. Save the sliced file locally and record the slicer version and profile inputs for reproducibility.
- **Printer status** — Take an OctoPrint or Moonraker connection and report printer state, active file, and progress when available. Keep uploading and starting a job as separate operations.

For new entries, include the upstream link, interface, input and output formats, and any printer or firmware requirements. For integrations that can change printer state, list those actions alongside the status queries.

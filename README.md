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

The projects below came from an initial discovery pass and have not been independently checked for current status, capabilities, license, or compatibility. They are leads for review, not recommendations or verified entries. Add the canonical project or documentation link and confirm the details before moving an item into the main lists. A ★ marks items the discovery notes considered especially relevant to a Bambu, OrcaSlicer, Bambuddy, OpenSCAD, and self-hosted workflow; it is not a quality rating. The Interface column is inferred from names and descriptions. Kiln, mcp-3D-printer-server, and mcp-printer are already in the main tables above.

### Printer control and print farm management

| Tool | Interface | Use it for |
| --- | --- | --- |
| ★ [bambu-printer-mcp](https://github.com/DMontgomery40/bambu-printer-mcp) | MCP | Bambu-focused printer control and slicer integration. |
| [PrintMCP](https://github.com/SourceBox-LLC/PrintMCP) | MCP | Model discovery, headless slicing, and printing through OctoPrint. |
| [OctoEverywhere MCP](https://octoeverywhere.com/mcp) | MCP | Remote printer integration through OctoEverywhere. |
| [Printable MCP](https://github.com/ExaltedTrou6/printable-mcp) | MCP | Parametric CAD, previews, printability checks, and slicing. |
| [Eyalm321/bambu-mcp](https://github.com/Eyalm321/bambu-mcp) | MCP | LAN-based Bambu slicing, upload, print, and monitoring tools. |
| mcp-raker | MCP | Moonraker API tools, including queues, sensors, webcams, and Spoolman. |
| Official Prusa MCP | MCP | Manufacturer-supported Prusa Connect integration. |
| smarthomeaf/bambu-mcp | MCP | Self-hosted Bambu integration using Home Assistant. |
| ★ [Bambuddy MCP](https://github.com/MrMebelMan/bambuddy-mcp) | MCP | Bambuddy production management tools. |
| ★ [Print Concierge](https://github.com/dpdev69/print-concierge) | MCP | Bambuddy workflows with human-approved print queueing. |
| ★ Printshop MCP | MCP | Bambuddy and Spoolman integration for projects, stock, and queue management. |
| Bambu Sentinel MCP | MCP | Fleet, queue, filament, and cost management. |
| [3DPrint Doctor](https://github.com/Zensoro/3dprint-doctor) | MCP | Printability checks, cost quoting, monitoring, and photo-based defect diagnosis. |

### Slicer integration and preparation

| Tool | Interface | Use it for |
| --- | --- | --- |
| ★ [OrcaMCP](https://github.com/okets/OrcaMCP) | MCP | OrcaSlicer fork exposing slicer controls to MCP clients. |
| [Anycubic Slicer MCP](https://github.com/pri-te-sh/anycubic-slicer-mcp) | MCP | Agent-controlled slicing, previews, diagnostics, and tuning. |
| [Melt3D Nonplanar Slicer MCP](https://www.npmjs.com/package/@melt3d/nonplanar-slicer-mcp) | MCP | Cloud nonplanar slicing. |
| ★ [Bambu Print Prep MCP](https://github.com/laltaffer/bambu-print-prep-mcp) | MCP | Local mesh cutting, scaling, and repair for Bambu Studio. |
| [Bambu Gateway MCP](https://github.com/leolobato/bambu-gateway-mcp) | MCP | Slicing and printing through Bambu Gateway. |
| ★ [BambuStudio Advisor MCP](https://github.com/JohanRouyer/BambuStudio-Advisor-MCP) | MCP | Compare slicing configurations using Bambu Studio. |
| ★ Slicewise | MCP | Preset auditing, geometry checks, floating-part detection, and clearances. |
| BambuStudio MCP | MCP | Geometry inspection, project settings, and comparative slicing. |
| Bambu CLI | CLI | Command-line slicing, preflight, printing, and monitoring. |
| SlicerX | CLI and MCP | Experimental Rust CAD and slicer project. |

### Parametric CAD and design agents

| Tool | Interface | Use it for |
| --- | --- | --- |
| ★ [Text-to-CAD](https://github.com/earthtojake/text-to-cad) | Agent tooling | Agent-oriented CAD with harness integrations. |
| ★ [CadQuery MCP](https://github.com/CadQuery/cadquery-contrib/tree/master/mcp-server) | MCP | Execute CadQuery, inspect and render geometry, and export CAD files. |
| ★ [GenCAD](https://github.com/gurul/gencad) | Agent tooling | Headless FreeCAD integration with visual feedback. |
| ★ [TextoCAD](https://github.com/harisharandangi/textocad) | Agent tooling | Generate editable CadQuery or OpenSCAD models. |
| ★ [Local Text-to-CAD](https://github.com/3mindsales/text-to-cad) | Agent tooling | Translate offline parametric specifications into geometry. |
| [CAD Agent](https://github.com/philinhphan/cad-agent) | Agent tooling | Generate CadQuery from drawings with visual critique and geometric checks. |
| [FreeCADTool](https://github.com/graphene-lab/freecadtool) | Agent tooling | Parametric FreeCAD automation with local or remote inference. |
| ★ [RobertCoop/openscad-mcp](https://github.com/RobertCoop/openscad-mcp) | MCP | OpenSCAD measurements, interference checks, and printability tools. |
| ★ [simple-3d-modeling-mcp](https://github.com/khromov/simple-3d-modeling-mcp) | MCP | OpenSCAD and BOSL2 modeling with previews and measurements. |
| [alexlenk/openscad-mcp](https://github.com/alexlenk/openscad-mcp) | MCP | Multi-angle rendering for generated designs. |
| [petrijr/openscad-mcp](https://github.com/petrijr/openscad-mcp) | MCP | OpenSCAD CLI validation, rendering, and export. |
| [fboldo/openscad-mcp-server](https://github.com/fboldo/openscad-mcp-server) | MCP | Iterative OpenSCAD workflow with STL and PNG output. |
| [OpenSCAD-MCP-Server](https://github.com/jhacksman/OpenSCAD-MCP-Server) | MCP | Local OpenSCAD generation and preview tools. |
| ★ [build123d-mcp](https://github.com/pzfreo/build123d-mcp) | MCP | build123d generation, inspection, validation, and export. |
| [3dp-mcp-server](https://github.com/brs077/3dp-mcp-server) | MCP | build123d-based modeling aimed at 3D printing. |
| FreeCAD MCP | MCP | General FreeCAD integration for agents. |
| Blender MCP | MCP | Agent-driven Blender modeling and scene manipulation. |
| Jarvis Onshape MCP | MCP | Agent-driven Onshape modeling. |
| Fusion360 Claude Ultimate | MCP | Natural-language Fusion 360 control. |
| ★ [Nurb](https://github.com/Shpigford/nurb) | Agent tooling | Agentic CAD with print-time and material-cost estimates. |

### Diagnostics, calibration, and monitoring

Computer vision and non-LLM automation can provide observations and actions to an agent, but should remain distinct from LLM tools. Obico, OctoEverywhere Gadget, and Gadget API fill that supporting role.

| Tool | Interface | Use it for |
| --- | --- | --- |
| ★ [Phyx3D](https://github.com/arielmiki/phyx3d) | MCP | Pre-print simulation and engineering analysis. |
| [FlowSlice AI](https://cloud.orcaslicer.com/p/3dfa96ca82dd) | Hosted assistant | OrcaSlicer calibration, material, profile, and troubleshooting help. |
| [3D Printer Expert](https://github.com/FracktalWorks/agent-3dprinter-expert) | Agent skills | Klipper logs, firmware, configuration, and troubleshooting. |
| [AgenticAI-FDM-Printing](https://github.com/jabarkle/AgenticAI-FDM-Printing) | Research code | Experimental vision-guided print diagnosis and parameter adjustment. |
| ★ Obico | Self-hosted service | Failure detection and printer monitoring (computer vision). |
| OctoEverywhere Gadget | Hosted service | Print-failure detection (computer vision). |
| Gadget API | API | Access to OctoEverywhere failure detection (computer vision). |

### Agent skills and reusable workflows

| Tool | Interface | Use it for |
| --- | --- | --- |
| ★ [Official OrcaSlicer MCP Skills](https://github.com/OrcaSlicer/orcaslicer-mcp-skills) | Skills and MCP | Slicer tools, calibration, settings, and workflows. |
| ★ [print3d-designer](https://github.com/gjaloyan/print3d-designer) | Skill | Hermes-compatible build123d design, checking, and slicing. |
| ★ [Bambu Studio AI](https://github.com/heyixuan2/bambu-studio-ai) | Skill | Model discovery, CAD, printability, and printer monitoring workflows. |
| ★ [Fabula](https://github.com/harshvladha/fabula) | Skill | Print-ready Bambu slicer projects. |
| [skill-3d-printing](https://github.com/chriscantey/skill-3d-printing) | Skill | OpenSCAD patterns and printing context. |
| [3d-print-skill](https://github.com/parhamdb/3d-print-skill) | Skill | Parametric engineering workflow and printer profiles. |
| [autofab-skills](https://github.com/jchadwick/autofab-skills) | Skills | Portable desktop FDM printing workflows. |
| [freecad-3dprint](https://github.com/nicholaslimck/freecad-3dprint) | Scripts | FreeCAD build, validation, rendering, and slicing. |
| [Clarvis AI](https://github.com/makermate/clarvis-ai) | Agent | Conversational printing agent with modular printing services. |

### Generative 3D models and services

These include diffusion and specialized generative models, not only LLM-based tools. Check model and service terms before commercial use.

| Tool | Interface | Use it for |
| --- | --- | --- |
| ★ [Meshy MCP](https://github.com/meshy-dev/meshy-mcp-server) | MCP | Hosted text/image-to-3D and mesh checking. |
| ★ [ForMesh3D](https://github.com/Silentzx2/ForMesh3D) | Self-hosted | Generation models with mesh processing. |
| ★ [gen3dhub](https://github.com/agustinruatta/gen3dhub) | CLI | Run 3D generation models. |
| [Local Mesh](https://github.com/Jackicus/Local-Mesh) | Local app | Image-to-mesh generation interface. |
| [Image-to-3D Studio](https://github.com/dbdnjstjr32-oss/image-to-3d-studio) | Self-hosted | Generation service with multiple backends. |
| [3Dify](https://github.com/ThatButters/3Dify) | Workflow | Photo-to-STL with mesh repair. |
| [Image to STL](https://github.com/DavideDaniel/image-to-stl) | Workflow | Image-to-mesh generation and printable mesh processing. |
| [Hunyuan3D 2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) | Model | Image-conditioned 3D shape generation and texturing. |
| [TRELLIS](https://github.com/microsoft/TRELLIS) / [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) | Model | Generative 3D assets. |
| [TripoSR](https://github.com/VAST-AI-Research/TripoSR) | Model | Single-image 3D reconstruction. |
| [TripoSG](https://github.com/VAST-AI-Research/TripoSG) | Model | Image-conditioned 3D shape generation. |
| [Stable Fast 3D](https://github.com/Stability-AI/stable-fast-3d) | Model | Image-to-textured-mesh reconstruction. |
| [InstantMesh](https://github.com/TencentARC/InstantMesh) | Model | Single-image 3D mesh reconstruction. |
| PrintPal MCP | MCP | Hosted printing assistant with discovery, troubleshooting, and design tools. |
| PrintPal CAD Agent | Hosted service | Iterative parametric CAD generation. |
| Zoo Design Studio | Hosted service | Agent-assisted editable CAD. |
| Backflip | Hosted service | AI-assisted reconstruction of meshes, photos, and drawings into CAD. |
| MakerWorld MakerLab | Hosted service | Bambu AI-assisted model generators. |
| Tripo AI | Hosted service | Commercial image/text-to-3D. |
| Hyper3D Rodin | Hosted service | Generative 3D assets with mesh export. |

### Filament knowledge, benchmarks, and research

| Tool | Interface | Use it for |
| --- | --- | --- |
| ★ [3dprint-oracle](https://github.com/gregario/3dprint-oracle) | MCP | Knowledge server for printing materials and filament. |
| ★ [Spoolman MCP](https://github.com/Disane87/spoolman-mcp) | MCP | Agent access to Spoolman filament inventory. |
| ★ Estampo | Build system | Reproducible print builds with code-based CAD, CI slicing, and tracked settings. |
| ★ LLM4GCode | Benchmark | Evaluate LLM understanding and editing of additive manufacturing G-code. |
| ★ CADGenBench | Benchmark | CAD generation and editing, including an agent baseline. |
| Text2CAD-Bench | Benchmark | Parametric CAD generation. |
| TextCAD-Bench | Benchmark | Evaluate text-to-CAD models. |
| LLM-3D-Print | Research code | LLM-based print monitoring and control. |
| Text-to-CadQuery | Research code | Natural-language generation of executable CadQuery scripts. |
| Large Language Models for Computer-Aided Design | Survey | Overview of LLM applications in CAD. |

### Related discovery lists

- [Awesome Bambu Lab](https://github.com/hypery11/awesome-bambu-lab) — Bambu ecosystem projects and integrations.
- [Awesome CAD Agent](https://github.com/mlightcad/awesome-cad-agent) — CAD agents, MCP servers, skills, and harness integrations.
- [Awesome Hardware Skills](https://github.com/chopinfeng/awesome-hardware-skills) — agent skills for physical hardware.
- Awesome 3D Skills — AI tooling for CAD, Blender, and 3D environments.
- HardwareMCP — directory comparing 3D printer MCP implementations.

## Scripts to add

- **Mesh report** — Take an STL or 3MF and emit JSON with bounds, units when known, component count, and watertightness. Report unknown units explicitly.
- **Slice locally** — Take a model and explicit printer, nozzle, filament, and process settings. Save the sliced file locally and record the slicer version and profile inputs for reproducibility.
- **Printer status** — Take an OctoPrint or Moonraker connection and report printer state, active file, and progress when available. Keep uploading and starting a job as separate operations.

For new entries, include the upstream link, interface, input and output formats, and any printer or firmware requirements. For integrations that can change printer state, list those actions alongside the status queries.

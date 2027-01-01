# <img align="right" width="200" src="img/awesome-kicad.png" alt="awesome-go" title="awesome-kicad" /> Awesome Kicad

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

### Install from KiCad

Every project on this list that ships an installable add-on is published as a single KiCad repository. Add it under **Plugin and Content Manager → Manage → +**:

```
https://github.com/joanbono/awesome-kicad/releases/latest/download/repository.json
```

The repository is rebuilt automatically and only contains add-ons that install *inside* KiCad. Tools that run outside KiCad — CLI utilities, browser apps, FreeCAD workbenches, tutorials — are listed below but cannot be installed this way. See [`scripts/build_pcm_repository.py`](scripts/build_pcm_repository.py) for how it is generated.

### Contributing

Please take a quick gander at the [contribution guidelines](https://github.com/joanbono/awesome-kicad/blob/main/CONTRIBUTING.md) first. Thanks to all [contributors](https://github.com/joanbono/awesome-kicad/graphs/contributors); you rock!


### Contents

#### API

+ [`kicad-python`](https://gitlab.com/kicad/code/kicad-python): Official Python bindings for the KiCad IPC API.
+ [`kicad-rs`](https://gitlab.com/kicad/code/kicad-rs): Official Rust bindings for the KiCad IPC API.

#### Plugins

##### Panelization
+ [KiKit](https://github.com/yaqwsx/KiKit): Library and CLI tool to panelize boards, export manufacturing data and build board presentation pages.
+ [panelize-plugin](https://github.com/msvisser/panelize-plugin): Automatic KiCad panelization plugin
+ [ReplicateLayout](https://github.com/MitjaNemec/ReplicateLayout): Extension to replicate the PCB layout of one hierarchical sheet to other sheets based on hierarchical sheets in Eeschema.


##### Manufacturing BOM and Gerbers
+ [KiABOM](https://github.com/Mage-Control-Systems-Ltd/KiABOM): Simple BOM generation with online supplier data.
+ [KiCost](https://github.com/xesscorp/KiCost): Build cost spreadsheet for a KiCad project.
+ [KiBoM](https://github.com/SchrodingersGat/KiBoM): Configurable BoM generation tool for KiCad EDA
+ [JLCKicadTools](https://github.com/matthewlai/JLCKicadTools): Tool for using JLCPCB assembly service with KiCad
+ [KiZip](https://github.com/gregdavill/KiZip): KiCad Plugin to package gerbers ready for ordering
+ [KiCad JLCPCB BOM Plugin](https://github.com/wokwi/kicad-jlcpcb-bom-plugin): Export a JLCPCB Compatible BOM directly from your KiCad schematic
+ [JLC BOM](https://jlcbom.its01.com): Browser tool that checks KiCad BOM and CPL files for JLCPCB and PCBWay before upload: column mapping, rotation and offset rules, LCSC part number and designator checks, clean CSV export. Files never leave the browser.
+ [kicad-gerberzipper](https://github.com/g200kg/kicad-gerberzipper): KiCad Plot and Zip
+ [kicad-bom-seeedstudio](https://github.com/imrehg/kicad-bom-seeedstudio): KiCad BOM plugin to follow Seeed Studio's Fusion PCBA template
+ [gerber_to_order](https://github.com/asukiaaa/gerber_to_order): A KiCad plugin to create zip compressed gerber files to order for Elecrow, FusionPCB, PCBWay or JLCPCB.
+ [KiCad Better BOM](https://github.com/AlexanderNickolsky/KiCad-Better-BOM): Yet another pretty BOM generator for KiCad.
+ [Kicad JLCPCB Tools](https://github.com/Bouni/kicad-jlcpcb-tools): Plugin to generate all files necessary for JLCPCB board fabrication and assembly
+ [Copper Thief Plugin](https://github.com/mrussell42/copper_thief): [Copper Thieving](https://electronics.stackexchange.com/questions/85633/what-is-copper-thieving-and-why-use-it) Plugin.
+ [BOM2Md](https://github.com/AlexSartori/kicad-bom2md): Plugin for KiCAD to generate a Bill of Materials formatted as a Markdown table.
+ [Salitronic Gerber Analyzer](https://salitronic.com/gerber_analyzer): Free in-browser tool to view and check the Gerbers KiCad exports (also reads ODB++ and IPC-2581), with DRC, layer diff, pick-and-place, and thermal, EMI and impedance analysis.
+ [Wave Fixture AI](https://github.com/mo9652962-ai/wave-fixture-ai): Automated wave soldering pallet and selective solder fixture CAM engine with 3D clearance preview, 73 DRC manufacturing rules, and direct CNC G-code toolpaths.
+ [PCB TraceMill](https://github.com/aazriel/pcbtracemill): Mill KiCad boards at home on a hobby CNC router: reads the Gerber and drill files KiCad exports and writes G-code for Mach3, GRBL and LinuxCNC (isolation, drilling, cutout with tabs, 3D simulation, auto-levelling). Free and open source (MIT).
+ [PCBA Partner Fabrication Toolkit](https://github.com/pcbapartner/pcba-fabrication-toolkit): Exports a Gerber/drill ZIP, grouped BOM and placement CSV from the saved project, with a pre-flight report on missing fields, a missing board outline and BOM/placement differences. Runs locally, vendor-neutral.
+ [Kit PCB placement coordinate readback](https://kit.chcbz.net/tools/pcb-placement-coordinate-readback/): Free browser tool to compare two normalized placement TSVs in the same coordinate convention and flag changes in board side, X/Y, or rotation.
+ [kicad-reference-designs](https://github.com/simurqlabs/kicad-reference-designs): JLCPCB's two-layer design rules as a KiCad 10 board to import through Board Setup, checked with KiCad's DRC. CERN-OHL-P-2.0.
+ [DNP Diff](https://gist.github.com/efancyllc/7c6cf98b73e12c211f1a4a884257338d): Compare KiCad position CSV exports with and without `--exclude-dnp` against a separate assembly plan to spot unexpected omissions and retained parts. Runs offline.

##### PCB Design
+ [boulder-hardware](https://github.com/gkochievi/boulder-hardware-skills): Claude plugin with 28 skills that takes a hardware idea to a checked KiCad 10 board — interview, spec, schematic and routed PCB from 19 templates with ERC/DRC, JLCPCB Gerbers/BOM/placement, board review, firmware and bring-up tests. MIT.
+ [NCCM](https://github.com/Mage-Control-Systems-Ltd/NCCM): Net Class Clearance Matrix (NCCM) to generate custom rules for clearances between net classes through a matrix GUI.
+ [Svg2Shenzhen](https://github.com/badgeek/svg2shenzhen): (Discontinued) Inkscape extension for exporting drawings into a KiCad PCB.
+ [Gingerbread](https://github.com/wntrblm/Gingerbread): A tool for converting vector artwork to KiCAD PCB files that lives in your browser.
+ [PcbDraw](https://github.com/yaqwsx/PcbDraw): Convert your KiCAD boards into nice looking 2D drawings suitable for pinout diagrams
+ [silk reel](https://github.com/hridaya423/silkreel): Turns a `.kicad_pcb` into a short film of the board, built from its traces, parts and silkscreen. Runs in the browser or from the CLI.
+ [svg2mod](https://github.com/mtl/svg2mod): Convert Inkscape SVG drawings to KiCad footprint modules
+ [KiBuzzard](https://github.com/gregdavill/KiBuzzard): Create labels in various fonts, and with inverted backgrounds
+ [Kobee Studio](https://github.com/mrcpuddington/kobeestudio): Modern PCB graphics toolkit for KiCad with customizable labels, icons, component overlays, QR codes, barcodes, and custom SVG assets.
+ [Stretch](https://github.com/JarrettR/Stretch): Allow your PCBs to stretch!
+ [Laser Stencil Plugin](https://github.com/ma-ha/kicad-laser-stencil-plugin): KiCAD Pcbnew plugin to generat laser cutter G-Code files for solder paste stencils
+ [Stimulu KiCad Plugins](https://github.com/stimulu/stimulu-kicad-plugins): Collection of KiCad plugins to reproduce or use Stimulu board files.
+ [KiCad Templates](https://github.com/sethhillbrand/kicad_templates): Provides a number of additional Board and production house templates for KiCad EDA.
+ [FreeRouting](https://github.com/freerouting/freerouting): Advanced PCB auto-router
+ [uConfig](https://github.com/Robotips/uConfig): Datasheet pinout extractor from PDF and library Stylizer for Kicad.
+ [KiAuto](https://github.com/INTI-CMNB/KiAuto): Automation tools for KiCad, including DRC/ERC checks and CI integration.
+  [KiBot](https://github.com/INTI-CMNB/KiBot): KiCad automation utility.
+ [KiCad RF Tools](https://github.com/easyw/RF-tools-KiCAD): Footprints, wizards and round tracks, mask expander, via fencing
+ [Import-LIB-KiCad-Plugin](https://github.com/Steffen-W/Import-LIB-KiCad-Plugin): Import KiCad component libraries imported from Ultralibrarian and SnapEDA zipfiles.
+ [typeCAD](https://github.com/typecad/pcb): Programmatically create hardware designs with TypeScript. Create/reuse/import version-controlled packages between projects. 
+ [SKiDL](https://github.com/devbisme/skidl): A module that extends Python with the ability to design electronic circuits.
+ [Circuitron](https://github.com/Shaurya-Sethi/circuitron): Agentic PCB Design Accelerator — Generate, plan, and layout circuits from natural language prompts.
+ [Rectangulator](https://github.com/msolomentsev/rectangulator): A simple plug-in that automatically turns zones into perfect rectangles.
+ [Img2Silk](https://github.com/NBalciunas/kicad-img2silk): Dither images into PCB graphics using Floyd–Steinberg, Atkinson, Bayer and other algorithms, in B&W or multi-color using board layers as a palette.
+ [RFgen](https://github.com/NBalciunas/kicad-rfgen): KiCad plugin for quickly generating customizable RF footprints and antennas.
+ [Koppar](https://koppar.ai): Describe a circuit in plain English and get a KiCad schematic, a placed and routed board, a priced BOM and Gerbers; also routes your own .kicad_pcb. Web studio, MCP server, CLI and REST API.
+ [CircuitAgent](https://github.com/mo9652962-ai/circuit-agent): AI-driven hardware synthesis DSL and deterministic netlist compiler. Constrains LLMs to validated circuit blocks, emitting native KiCad 8/9/10 schematics (.kicad_sch), Specctra DSN, and live LCSC BOMs.
+ [calligraphy-kicad-plugin](https://github.com/calligraphysystems/calligraphy-kicad-plugin): KiCad 8/9/10 Action Plugin (MIT) for local pre-flight DFM audits and 1-click 2L/4L 45° octilinear autorouting verified post-zone-fill to 0 native KiCad copper DRC errors (free 2L open-hardware tier via `OPENHW`, MCP co-processor supported).
+ [kicad-splitplane](https://github.com/atuzlak/kicad-splitplane): Splits an inner power layer into exactly one continuous zone per supply net (e.g. +5V, +3V3, +1V8), computed from the nets' vias and through-hole pads, and writes the zones into the board. Reports trapped vias with a suggested new position, islands and thin necks; optionally follows the board's clearance rules and keepout areas. KiCad 9/10 plugin (in the PCM), CLI, Python library and MCP server.
+ [Cherry Blossom](https://github.com/cherryblossomhq/pcb-editor): Open-source (AGPL-3.0) schematic and PCB editor that runs in the browser. Imports KiCad projects, boards and schematics, and exports a KiCad project with its 3D models, plus Gerbers, Altium and STEP. Autorouter, copper pours, DRC and ERC; in the hosted app, Claude, ChatGPT or Cursor can design boards in it over MCP.
+ [KiCad AI Router](https://github.com/kaushikray2/kicad-ai-router): KiCad 10 plugin that plans routing strategy with an LLM and routes/finishes boards with the TraceMaker engine — via patterns, escape routing, copper pours and cleanup. GPL-3.0.
+ [Tracewright](https://github.com/Huckcity/tracewright): Fast open-source (MIT) Rust PCB autorouter for KiCad and drop-in Freerouting Specctra DSN/SES replacement, with a KiCad PCM plugin, CLI, and WebAssembly demo.
+ [PCBKit](https://pcbkit.io): Hosted workshop for coding agents (Claude, ChatGPT, Codex, over MCP) that designs a device as an ordinary KiCad project: schematic, routed board with ERC/DRC, firmware run on a model of the circuit, case and Gerbers/BOM, shown live in the browser.


##### Presentations
+ [Board2Pdf](https://github.com/dennevi/Board2Pdf): KiCad plugin to export PCB layers to a multi-page PDF using custom templates.
+ [InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom): Generate convenient BOM listing with ability to visually correlate and easily search for components and their placements on the pcb


##### Reviewing
+ [plotkicadsch](https://github.com/jnavila/plotkicadsch): Export Kicad Sch files to structured picture files
+ [KiCad-Diff](https://github.com/Gasman2014/KiCad-Diff): Plugin to perform image diffs between pcbnew layout revisions
+ [kiri](https://github.com/leoheck/kiri): A tool for reviewing Kicad's projects visually including schematics and layout using Kicad-Diff and Plotgitsch
+ [gerber2blend](https://github.com/antmicro/gerber2blend): open-source utility to generate 3D models of Printed Circuit Boards (PCBs) in Blender (`.blend` format)
+ [gerber2ems](https://github.com/antmicro/gerber2ems): Takes PCB production files as input (Gerber, drill files, stackup information) and simulates trace SI performance using openEMS
+ [kicanvas](https://github.com/theacodes/kicanvas): KiCanvas is an interactive, browser-based viewer for KiCAD schematics and boards
+ [KiCadStepUp](https://github.com/easyw/kicadStepUpMod/): KiCad StepUp is a FreeCAD Workbench to help in mechanical collaboration between KiCad EDA and FreeCAD.
+ [kicad-happy](https://github.com/aklofas/kicad-happy): AI-powered design review for KiCad — schematic analysis, PCB layout review, component sourcing, BOM management, and manufacturing prep via Claude Code skills.
+ [Coppr](https://github.com/Copprlab/coppr-kicad): Pre-fab verification plugin for KiCad 8/9/10 — verified parts, fail-closed datasheet parsing (481 checks), and Cloud or local pre-fab PCB reviews with a SHIP / FIX BEFORE FAB / DO NOT FAB verdict.
+ [RFsim](https://github.com/NBalciunas/kicad-rfsim): KiCad 10 plugin for simulating S-parameters, E/H fields and far field of an RF structure directly in the PCB editor with the openEMS FDTD solver.
+ [akcli](https://github.com/tipoLi5890/akcli): AI-native schematic design CLI for KiCad — author and edit `.kicad_sch` from JSON op-lists behind a net-diff safety gate, run ERC / design-review / BOM checks, simulate on ngspice, and source JLCPCB parts. Zero dependencies (pure-stdlib Python).
+ [BoardRepo](https://github.com/flintt-dev/boardrepo-plugin): Hosted project library and read-only review tools for KiCad schematics, BOMs, source files, DRC/ERC results, and fabrication constraints through MCP.
+ [Loft Gerber Viewer](https://lofttools.com/tools/open-tools/gerber-viewer/): Browser viewer for Gerber, drill, IPC-2581 and ODB++ outputs. Can diff two board revisions and show the board in 3D.
+ [Loft Compare PDF](https://lofttools.com/tools/pdf-tools/compare-pdf/): Diff two schematic PDF exports. Moved labels show up as moves instead of a delete plus an add.
+ [Via Aspect Ratio & Backdrill Calculator](https://tovior.com/resources/via-aspect-ratio-and-backdrill-calculator/): Browser-based estimator for PCB through-via aspect ratio, plating feasibility, stub resonance frequency, and controlled-depth backdrill planning. No login required.
+ [KiCAD-Prism](https://github.com/krishna-swaroop/KiCAD-Prism): Self-hosted web platform for reviewing KiCad projects from Git. Browse schematics, PCBs, 3D boards and BOMs in the browser, compare commits, discuss changes, and govern component libraries.
+ [ZiroEDA](https://github.com/ZiroEDA/ziro-designer): KiCad 10 ported to the browser (TypeScript, GPL-3.0). Open, edit and share real schematic and PCB projects with nothing to install; any public GitHub KiCad repo opens at `designer.ziroeda.com/gh/<owner>/<repo>`.
+ [kicad-irdrop](https://github.com/firedanceio/kicad-irdrop): DC voltage-drop (IR-drop) analysis of a power rail on the real copper: pours, tracks, pads and via barrels, measured from the regulator's sense point. Reports the worst and median drop at the load pins, vias over their IPC-2221 rating and current-density maps per layer. Runs with KiCad's Python.
+ [kisi](https://github.com/riehlies/kisi): Quick signal and power integrity checks for KiCad boards in the browser or CLI: trace impedance, TDR, crosstalk, channels, IR drop, PDN impedance and temperature. Runs locally, no installation.
+ [kicad-preflight](https://github.com/RakTikoo/kicad-preflight): Preflight checker for KiCad PCB projects, running BOM and design rule checks before ordering.
+ [PCB Fit Check](https://github.com/tenthdrills/pcb-fit-check): Browser check that a board fits its enclosure. Drop in the board STEP and the case STEP or STL; it lines them up in 3D and lists every collision with its depth in mm. Files stay in the browser.
+ [Impedora Board check](https://impedora.com/board-check/): Free browser tool that checks a `.kicad_pcb` for mistakes that pass DRC: reversed LEDs, wrong pinouts, missing USB-C resistors, far decoupling capacitors, off-target impedance. The board stays on your computer. Also an [open-source KiCad plugin](https://github.com/impedora/kicad-plugin).
+ [etchy](https://github.com/Cimos/etchy): Compares two versions of a KiCad board, schematic or Gerber set and shows what changed on each layer and net. Desktop viewer, command line and GitHub Action
+ [Embeddronics PCB Copper Weight Converter](https://embeddronics.com/tools/copper-weight-converter): Converts copper weight in oz/ft² to nominal thickness in µm, mm or mils for comparison with a KiCad board stackup.
+ [hardware-engineering-skills](https://github.com/bytarik/hardware-engineering-skills): MIT-licensed Agent Skills and 14 stdlib-only Python tools for KiCad 9/10 streaming `.kicad_pcb` audits (proximity, mounting holes, density/arcs, trace-drop), DRC/Gerber/BOM/CPL parity, JLCPCB rotation fixes, 15 physics/safety calculators, and SHA-256 release manifests.
+ [ShipAtoms PCB Trace Width Calculator](https://shipatoms.com/tools/pcb-trace-width-calculator): Estimates PCB copper trace width for a given current, copper weight and temperature rise using an IPC-2221 curve fit.


##### Converters
+ [Altium2Kicad](https://github.com/thesourcerer8/altium2kicad): Altium to KiCad converter for PCB and schematics
+ [Eagle to KiCad](https://github.com/lachlanA/eagle-to-kicad): Eagle SCH/LIB to KiCad SCH/LIB ULP conversion script


##### GUI
+ [KiCad Color Schemes](https://github.com/pointhi/kicad-color-schemes)


##### Other
+ [kicad-wakatime](https://github.com/hackclub/kicad-wakatime): WakaTime plugin for KiCAD 8.99
+ [autorouter-bench](https://github.com/Koppar-AI/autorouter-bench): Open benchmark of six autorouters, FreeRouting among them, on eight open-hardware KiCad boards, scored by kicad-cli ratsnest and DRC.
+ [open-pcb-routing-benchmark](https://github.com/calligraphysystems/open-pcb-routing-benchmark): Open-source KiCad & Specctra DSN PCB routing benchmark suite scored by `kicad-cli pcb drc --severity-all` (`0` unconnected items, `0` copper DRC violations).
+ [Kelvin](https://github.com/hridaya423/kelvin): Free open-source (GPL-3.0) PCB design suite rewritten in Rust that opens and saves standard KiCad 10 projects, puts all six editors in one wgpu window, adds a built-in native autorouter and 11 format importers, and runs `kicad-cli`-compatible commands faster (independent project, early beta).
+ [CopperCraft](https://github.com/Impedance-Works/CopperCraft): Free open-source (GPL-3.0) PCB editor written in Rust that opens KiCad 10 projects and can save edits back to them, and imports KiCad symbol and footprint libraries (independent project, open alpha).


#### Symbols
+ [Official KiCad Symbols](https://gitlab.com/kicad/libraries/kicad-symbols)
+ [Arduino Kicad Library](https://github.com/Alarm-Siren/arduino-kicad-library): KiCad Symbol & Footprint Library for Arduino Modules
+ [Volume Source Electronics Magnetics Library](https://github.com/volumesource/volumesource-kicad-library): Open-source KiCad 7/8/9 symbol and nominal SMD footprint library for 1,195 power inductors, common-mode chokes, and ferrite beads with embedded PDF datasheet URLs.
+ [SiliconLens](https://github.com/3444170875qqcom-blip/silicon-lens): Zero-upload PDF datasheet parser that generates 2.54 mm `.kicad_sym` schematic symbols and audits `.kicad_sch` schematics against datasheet electrical limits.

#### Footprints
+ [Official KiCad Footprints](https://gitlab.com/kicad/libraries/kicad-footprints)
+ [KiCad Footprint Generator](https://gitlab.com/kicad/libraries/kicad-footprint-generator): Generate custom KiCAD footprints using python


#### 3D Models
+ [Official KiCad 3D Models](https://gitlab.com/kicad/libraries/kicad-packages3D)
+ [IC Test Socket 3D STEP & DXF Library](https://github.com/uu0913199-dot/ic-test-socket-3d-step-library): 54 parametric IC test and burn-in socket reference 3D STEP (AP214) models with mounting holes, 2D AutoCAD R12 DXF keep-out layers, and dimensioned SVG PCB blueprints (BGA, FCBGA, QFN, DFN, WSON, WLCSP, SOIC, TSSOP, TO-247-4L Kelvin). MIT licensed.


#### Tutorials
+ [Keyboard PCB guide](https://github.com/ruiqimao/keyboard-pcb-guide): Guide on how to design keyboard PCBs with KiCad
+ [Hawk](https://github.com/MalphasWats/hawk): Tutorial for making an ARM dev board in KiCAD
+ [KiCad BOM and placement export exercises](https://pcbapartner.com/tools/kicad-export-compatibility/): Reproducible KiCad 10.0.6 BOM and position-file exercises with original teaching sources, native exports and recorded results.
+ [Gerber layer checks teaching pack](https://github.com/pcbapartner/gerber-layer-checks-teaching-pack): Three KiCad 10 Gerber exports of one small board (original, missing outline, bottom-copper file renamed against its X2 FileFunction) for practising Gerber review. Includes the KiCad source, expected results and reproduction scripts. MIT licensed.
+ [KiCad export compatibility teaching pack](https://github.com/pcbapartner/kicad-export-compatibility-teaching-pack): Small KiCad 10.0.6 project with unedited BOM and placement exports (mm/inch, ASCII/CSV), independent expected values and recorded import results, for checking how assemblers read native KiCad exports. MIT licensed.
+ [KiCad variants teaching pack](https://github.com/pcbapartner/kicad-variants-teaching-pack): One KiCad 10 board with two assembly variants, correct BOM, placement and IPC-2581 exports for each, and six export mistakes that send the wrong build to an assembler. Includes a checker script and a one-page checklist. MIT licensed.
+ [KiCad to Shenzhen PCBA pre-flight checklists](https://github.com/poirot1226/shenzhen-ai-hardware-checklists): Open-source KiCad Gerber, BOM, and CPL export pre-flight checklists for small-batch Shenzhen assembly, plus LCSC Basic vs. Extended part-cost and buyer-side NNN vetting checklists. MIT licensed.

#### 3rd-Party Component Integration
- [ElagER](https://github.com/Beerlesklopfer/ElageR): Self-hosted parts inventory (AGPL-3.0) that serves its stock as a KiCad HTTP library, checks BOMs against stock, keeps project revisions in Git, exports Gerbers and offers an MCP server for LLMs.
- [Kandle](https://github.com/HarveyBates/kicad-component-handler): CLI to automatically import 3rd-party components (symbols, footprints and 3D-models) into KiCad.


#### Verilog / VHDL Tools
- [KiCadVerilog](https://github.com/galacticstudios/KiCadVerilog): Generate Verilog code from a KiCad netlist.
+ [TimingLens](https://github.com/3444170875qqcom-blip/timing-lens): Local Quartus, Vivado, OpenSTA, and nextpnr static timing report analyzer, VCD waveform viewer, and SDC linter.

#### Project Collections
+ [Awesome KiCad Projects](https://github.com/way2pramil/awesome-kicad-projects): Curated list of open source hardware projects whose PCBs are designed in KiCad.

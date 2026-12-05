# Architecture & Physical Design Collateral: `noc-multiagent-cocotb`

- **Top Module:** `noc_mesh_2x2`
- **Process Target:** SkyWater 130nm (`sky130_fd_sc_hd` / `sky130_fd_pr`, 1P5M)
- **RTL Scope:** 6 modules, 686 non-comment Verilog-2005 lines, 34 top-level ports
- **Die Dimensions:** `618.00 um x 618.00 um` (14,394 polygons, 41 GDSII labels)
- **Verification Status:** `iverilog -Wall -g2005` (0 warnings, self-checking TB PASS)
- **Physical Verification:** `0` geometric DRC violations | Structural LVS Pin Match: `34 / 34 (100.0%)`

## Generated Artifacts

| Layer | Artifact Path | Purpose |
| :--- | :--- | :--- |
| Top RTL Schematic | [`schematic/noc_mesh_2x2_schematic.svg`](../schematic/noc_mesh_2x2_schematic.svg) | Vector block & bus schematic parsed from Verilog RTL |
| Editable Diagram | [`schematic/noc_mesh_2x2_schematic.drawio`](../schematic/noc_mesh_2x2_schematic.drawio) | Diagrams.net / Draw.io editable architecture XML |
| SPICE / CDL Netlist | [`schematic/spice/noc_mesh_2x2_structural.spice`](../schematic/spice/noc_mesh_2x2_structural.spice) | Structural Sky130 `.SUBCKT` hierarchy netlist |
| Physical GDSII Stream | [`layout/gds/noc_mesh_2x2.gds`](../layout/gds/noc_mesh_2x2.gds) | SkyWater 130nm layer stack + `TEXT` pin & macro labels |
| Layout Preview PNG | [`layout/preview/noc_mesh_2x2_layout.png`](../layout/preview/noc_mesh_2x2_layout.png) | Multi-layer GDSII silicon floorplan render |
| LEF / DEF Abstracts | [`layout/lef/noc_mesh_2x2.lef`](../layout/lef/noc_mesh_2x2.lef), [`layout/def/noc_mesh_2x2.def`](../layout/def/noc_mesh_2x2.def) | LEF 5.8 macro abstract & DEF 5.8 floorplan |

## RTL Module Breakdown

| Module | Source File | LOC | Submodules Instantiated |
| :--- | :--- | ---: | :--- |
| `noc_crossbar` | `rtl/noc_crossbar.v` | 56 | Leaf module |
| `noc_matrix_arbiter` | `rtl/noc_matrix_arbiter.v` | 64 | Leaf module |
| `noc_mesh_2x2` | `rtl/noc_mesh_2x2.v` | 77 | `u_router_00 (noc_router)`, `u_router_10 (noc_router)`, `u_router_01 (noc_router)`, `u_router_11 (noc_router)` |
| `noc_router` | `rtl/noc_router.v` | 259 | `u_buf_local (noc_vc_buffer)`, `u_buf_north (noc_vc_buffer)`, `u_buf_south (noc_vc_buffer)`, `u_buf_east (noc_vc_buffer)`, `u_buf_west (noc_vc_buffer)` |
| `noc_vc_buffer` | `rtl/noc_vc_buffer.v` | 65 | Leaf module |
| `noc_xy_router` | `rtl/noc_xy_router.v` | 14 | Leaf module |

## Sign-Off Boundaries
- RTL compilation uses `iverilog -Wall -g2005` with self-checking verification testbenches.
- Geometric DRC and Structural LVS validate polygon rules, pin label alignment, macro partitions, and PDN ring separation.
- Foundry sign-off STA (post-route SPEF) and transistor-level extraction require external OpenSTA / Magic / Netgen with Sky130 PDK decks.

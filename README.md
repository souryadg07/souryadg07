# Sourya Dasgupta

RTL design engineer working toward AI-accelerator hardware and architecture.

Senior R&D Engineer at CraftifAI · previously 5G O-RAN radio-unit RTL at HFCL · B.Tech Electrical Engineering, Jadavpur University

[LinkedIn](https://www.linkedin.com/in/souryadasgupta/)

## Selected work

| Project | What it shows | Result |
|---|---|---|
| [systolic-array-accelerator](https://github.com/souryadg07/systolic-array-accelerator) | 16x16 int16 systolic array, one DSP48E2 per processing element, AXI DMA integration, bare-metal board test on the Kria KV260 | 26/26 board checks, 6.34 µs per matmul, +4.07 ns WNS at 100 MHz |
| [foc-current-loop-ip](https://github.com/souryadg07/foc-current-loop-ip) | Pure-RTL pipelined field-oriented-control datapath with AXI-Stream backpressure, no vendor IP | 19-clock latency, +5.17 ns WNS at 100 MHz, 1,152 LUTs |
| [accelerator-data-movement](https://github.com/souryadg07/accelerator-data-movement) | How data movement limits a small AI accelerator: the systolic array fed by the open-source iDMA engine, with a performance model checked against board measurements | Starting December 2026 |

## Industry work (not public)

- **5G O-RAN radio unit, HFCL (2023–2025):** designed the uplink data path of an 8T8R beamformer on a Zynq UltraScale+ RFSoC and brought it up on hardware with Keysight test equipment to a correct constellation, including tracing a hung stream to a control pulse lost between the 491 and 245 MHz clock domains. Earlier: a 32K-entry beam-weight table on cascaded URAM and an eCPRI control-plane parser at 195 MHz.
- **Router board control, HFCL (2025–2026):** owned the Power & Timing and LED FPGAs (Lattice MachXO3LF) that boot the routers' Intel Atom processor; hardening them cut field stability issues by 28.9%. Then consolidated both FPGAs and a fan-controller IC into one FPGA, cutting the BOM cost by 12%.
- **Agentic AI for FPGA design, CraftifAI (2026–):** multi-agent workflows that take designs from specification and RTL to verified bitstreams and running firmware on the board.

## Toolbox

- **Design:** SystemVerilog, Verilog, VHDL; AXI4, AXI4-Lite, AXI-Stream, AXI DMA, eCPRI; clock domain crossing, static timing analysis, timing closure; scan chains and JTAG
- **Verification:** class-based SystemVerilog testbenches, UVM; Questa, XSim, Verilator
- **FPGA:** AMD Vivado and Vitis (Zynq UltraScale+, RFSoC, Kria KV260, ZCU106); Lattice Radiant and Diamond (MachXO2/MachXO3)
- **Software:** C (embedded, multi-threaded), Python, Tcl; Embedded Linux and Yocto; Qualcomm SDX65/62 modem integration
- **AI for EDA:** multi-agent systems, MCP servers, LLM-driven RTL-to-bitstream flows

## Talks and papers

- Embedded World India 2026: *From RISC-V SoC to Running Firmware: A Contract-Driven Agentic Workflow*
- IEEE CODEC 2023: *A Deep Learning Approach for Position Control of a Mobile Robot* (co-author) · [paper](https://doi.org/10.1109/CODEC60112.2023.10466131) · [code](https://github.com/srirupa19/EEG_Motor_Imagery)

## Now working on

[accelerator-data-movement](https://github.com/souryadg07/accelerator-data-movement): first, measuring where the time goes in the systolic array; then tiling larger matrices through iDMA, building a performance model, and improving the biggest cost.

## Also

[productivity-tools](https://github.com/souryadg07/productivity-tools): small toolset I built for studying and everyday work.

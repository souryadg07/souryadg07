# Sourya Dasgupta

RTL design engineer working toward AI-accelerator hardware and architecture.

Senior R&D Engineer at CraftifAI · previously 5G O-RAN radio-unit RTL at HFCL · B.Tech Electrical Engineering, Jadavpur University

## Selected work

| Project | What it shows | Result |
|---|---|---|
| [systolic-array-accelerator](https://github.com/souryadg07/systolic-array-accelerator) | 16x16 int16 systolic array, one DSP48E2 per processing element, AXI DMA integration, bare-metal board test on the Kria KV260 | 26/26 board checks, 6.34 µs per matmul, +4.07 ns WNS at 100 MHz |
| [foc-current-loop-ip](https://github.com/souryadg07/foc-current-loop-ip) | Pure-RTL pipelined field-oriented-control datapath with AXI-Stream backpressure, no vendor IP | 19-clock latency, +5.17 ns WNS at 100 MHz, 1,152 LUTs |
| [qos-dma-subsystem](https://github.com/souryadg07/qos-dma-subsystem) | DMA and shared-memory subsystem with QoS arbitration for RISC-V-controlled accelerators, RTL and UVM | In progress |

## Industry work (not public)

- **5G O-RAN radio unit (HFCL):** designed the uplink data path of an 8T8R beamformer on a Zynq UltraScale+ RFSoC and brought it up on hardware to a correct constellation; earlier, a 32K-entry beam-weight table on cascaded URAM and an eCPRI control-plane parser at 195 MHz.
- **Router board control (HFCL):** consolidated two Lattice MachXO3LF FPGAs and a fan-controller IC into one FPGA, cutting the BOM cost by 12%.
- **Agentic AI for FPGA design (CraftifAI):** multi-agent workflows that take designs from specification and RTL to verified bitstreams and running firmware.

## Talks and papers

- Embedded World India 2026: *From RISC-V SoC to Running Firmware: A Contract-Driven Agentic Workflow*
- IEEE CODEC 2023: *A Deep Learning Approach for Position Control of a Mobile Robot* (co-author)

## Now working on

A performance study of the systolic array (where the time goes, and a tiled redesign), and the QoS-aware DMA subsystem.

## Also

[productivity-tools](https://github.com/souryadg07/productivity-tools): small tools I built for studying and everyday work.

# Hi, I'm Abdalrhman Mohy 👋

**Digital IC Design & Verification Engineer.** I write synthesizable RTL, verify it with SystemVerilog/UVM, and take it through logic synthesis, formal equivalence checking, and scan insertion.

### What I work on
- **RTL design:** FSM-based controllers, multi-clock-domain designs (CDC synchronizers, Gray-coded async FIFOs, reset synchronizers), clock gating, and pipelined datapaths
- **Functional verification:** UVM environments (agent, sequencer, driver, monitor, scoreboard, coverage collector), constrained-random stimulus, golden reference models, covergroups with transition and cross bins, and SVA
- **ASIC front-end flow:** lint (SpyGlass) → synthesis and timing constraints (Design Compiler, SDC) → equivalence checking (Formality) → scan insertion and ATPG coverage estimation (DFT Compiler)
- **FPGA:** implementation and timing analysis in Vivado

---

## 🛠️ Tools & Languages

| Area | |
|------|--|
| **Languages** | Verilog, SystemVerilog, TCL |
| **Methodology** | UVM, SVA, constrained-random, coverage-driven verification |
| **Simulation** | Siemens QuestaSim / ModelSim |
| **Lint** | Synopsys SpyGlass |
| **Synthesis & STA** | Synopsys Design Compiler (multi-corner setup/hold analysis) |
| **DFT** | Synopsys DFT Compiler (mux-D scan chains, DRC, test coverage) |
| **Formal** | Synopsys Formality (RTL vs gate-level equivalence) |
| **FPGA** | AMD/Xilinx Vivado |

---

## 🚀 Projects

### 🔷 [Low-Power Multi-Clock Communication System](https://github.com/abdalrhman1125/Low-Power-Multi-Clock-Communication-System) — RTL → Synthesis → DFT
A UART-controlled system with a Register File and ALU, built across two asynchronous clock domains (50 MHz / 3.6864 MHz).
- CDC handled with a bus synchronizer, a **Gray-pointer async FIFO**, and per-domain **reset synchronizers**. The ALU clock is gated by a latch-based **clock-gating cell**
- Synthesized on **TSMC 130 nm** with 5 clocks (2 master, 3 generated). Setup and hold are met on every clock
- **Formality:** 343/343 compare points equivalent, both post-synthesis and post-DFT
- **DFT:** 3 scan chains, 347/348 flops scanned, 0 DRC violations, **99.53 % test coverage**

### 🔷 [SPI Slave — UVM Verification](https://github.com/abdalrhman1125/SPI-Slave-UVM-Verification)
A complete UVM testbench for an SPI slave FSM, checked against a Verilog golden model.
- Constrained-random sequences generate legal command framing on `MOSI` / `SS_n` (13- and 23-cycle frames)
- Covergroups use transition bins on `rx_data[9:8]` and `SS_n`, and a cross of `SS_n` × `MOSI`
- SVA covers reset values, `rx_valid` timing, and FSM transitions (compiled under `` `ifdef SIM ``)
- **1002 checks, 0 mismatches.** FSM state and transition coverage are 100 %

### 🔷 [Pipelined 8-bit Microprocessor](https://github.com/mohamedSmoussa/Advanced-Microprocessor-Project) — team project
An 8-bit, 5-stage pipelined processor (IF / ID / EX / MEM / WB) in Verilog.
- A hazard unit handles **data forwarding** (EX/MEM and MEM/WB → EX) and **load-use stalls** with pipeline flush
- Supports ZNCV flags, a stack (push/pop/call/ret), **interrupt handling** with flag save and restore, I/O ports, and 2-byte instructions
- A controller FSM manages two-byte fetch, interrupt entry, and loop decisions

### 🔷 [SPI Slave with Single-Port RAM](https://github.com/abdalrhman1125/SPI-Slave-With-Single-Port-RAM)
An SPI slave and a 256-byte single-port RAM wrapper, implemented on FPGA.
- Compares **one-hot, Gray, and binary** FSM encodings on setup and hold slack. One-hot gave the best result (6.645 ns setup slack)

### 🔷 [Synchronous FIFO Verification](https://github.com/abdalrhman1125/synchronous-fifo-verification)
A class-based SystemVerilog testbench with a queue-based reference model, covergroups, and concurrent and immediate assertions.
- Found and fixed **7 RTL bugs** (reset values, sequential underflow, `count` on simultaneous read and write)
- **100 %** statement, branch, condition, toggle, assertion, and cover-directive coverage

### 🔷 [DSP48A1 Slice — FPGA Implementation](https://github.com/abdalrhman1125/DSP48A1_FPGA_Implementation)
An RTL model of the Spartan-6 **DSP48A1** slice: an 18-bit pre-adder, an 18×18 multiplier, and a 48-bit post-adder/accumulator, with cascade ports.
- A parameterised pipeline register is available at every stage (A0/A1, B0/B1, C, D, M, P, OPMODE, CARRYIN), with SYNC or ASYNC reset
- Verified in QuestaSim and implemented in Vivado

---

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=abdalrhman1125&layout=compact&theme=github_dark&hide_border=true" alt="Top languages" height="150"/>
</p>

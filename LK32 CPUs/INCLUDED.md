# LK32 — Open-Source 32-Bit RV32IM + Zicsr Pipelined CPU

**Organization:** [LatchKey Labs](https://latchkeylabs.com)  
**Repository:** https://github.com/Eiko-Eira/LatchKey-OpenSource-CPU  
**Architecture:** 5-Stage In-Order RISC-V (`RV32IM + Zicsr`) in Synthesizable SystemVerilog

---

## Key Features
- **Full RV32I + RV32M + Zicsr ISA:** Base 32-bit integer instructions, hardware `MUL`/`MULH`/`MULHSU`/`MULHU` (1-cycle pipelined DSP multiplier), hardware `DIV`/`DIVU`/`REM`/`REMU` (32-cycle restoring divider), and 64-bit `mcycle`/`minstret` hardware counters.
- **5-Stage Pipeline (`IF -> ID -> EX -> MEM -> WB`):** Full `EX/MEM` & `MEM/WB` forwarding (including store data), `WB -> ID` regfile bypass, 1-cycle load-use interlock, and 2-cycle branch flush.
- **FPGA & MCU Hardware-Ready:**
  - **Synchronous Dual-Port BRAM** (`lk32_mem_if.sv`, 64 KB unified RAM with `wstrb[3:0]`).
  - **Machine-Mode Interrupts & Timer:** 64-bit `mtime`/`mtimecmp` timer (`0x4000_0020–0x4000_002C`), `mtvec`, `mepc`, `mcause`, `mstatus`, `mie`, and `MRET`.
  - **Real 8N1 UART PHY:** Parameterized `CLK_FREQ_HZ` / `BAUD_RATE` TX/RX controller (`lk32_uart_phy.sv`).
  - **2-FF Reset Synchronizer:** `lk32_rst_sync.sv` plus Artix-7 (`.xdc`) and iCE40 (`.pcf`) constraint templates.
- **Bare-Metal C Support:** Compiles standard C with `riscv-none-elf-gcc -march=rv32im_zicsr -mabi=ilp32 -O2`.

---

## Verified Benchmark Results (Synchronous BRAM + Pipelined Multiplier)

Compiled with `xPack riscv-none-elf-gcc 15.2.0` (`-O2`) and simulated cycle-accurately in Icarus Verilog 14.0 (`sw/run_bench.ps1`):

| Workload | Cycles (`mcycle`) | Instructions (`minstret`) | CPI | IPC |
| :--- | ---: | ---: | ---: | ---: |
| `ALU_XORSHIFT(500)` | 5,004 | 4,003 | 1.25 | 0.80 |
| `RV32M_MUL(200)` | 2,206 | 1,205 | 1.83 | 0.55 |
| `RV32M_DIV_REM(50)` | 4,008 | 557 | 7.20 | 0.14 |
| `MEM_SORT(32)` | 4,715 | 3,196 | 1.48 | 0.68 |
| `REC_FIB(14)` (`=377`) | 13,203 | 10,548 | 1.25 | 0.80 |
| **TOTAL** | **29,136** | **19,509** | **1.49** | **0.67** |

---

## Repository Structure

```text
LK32/
├── rtl/
│   ├── core/       # lk32_defs.svh, lk32_decoder.sv, lk32_hazard.sv, lk32_rst_sync.sv, lk32_core.sv, lk32_soc.sv
│   ├── alu/        # lk32_alu.sv, lk32_mdu.sv
│   ├── regfile/    # lk32_regfile.sv
│   └── mem/        # lk32_uart_phy.sv, lk32_mem_if.sv
├── sw/             # lk32.ld, crt0.S, lk32_hal.h, main.c, bench.c, bin2hex.py, build_and_run.ps1, run_bench.ps1
├── tb/             # lk32_isa_tb.sv, lk32_soc_tb.sv
└── docs/           # LK32_PRODUCT_BRIEF.md, LK32_SPEC_MAP.md, constraints_artix7.xdc, constraints_ice40.pcf
```

---

## Quick Start

### 1. Run ISA, MDU & Pipeline Hazard Testbench
```powershell
iverilog -g2012 -I rtl/core -o sim/lk32_isa.vvp `
  rtl/alu/lk32_alu.sv rtl/alu/lk32_mdu.sv rtl/regfile/lk32_regfile.sv `
  rtl/core/lk32_decoder.sv rtl/core/lk32_hazard.sv rtl/core/lk32_core.sv tb/lk32_isa_tb.sv
vvp sim/lk32_isa.vvp
```

### 2. Compile C Firmware & Run SoC Simulation (with Timer IRQ)
```powershell
.\sw\build_and_run.ps1
```

### 3. Run C Benchmark Suite
```powershell
.\sw\run_bench.ps1
```

# LK32 — 32-Bit RV32IM + Zicsr Pipelined CPU Spec Map

**Project:** LK32 (LatchKey Labs 32-Bit Soft Processor)  
**Location:** `cpu_project/LK32/`  
**Status:** 5-Stage RV32IM + Zicsr Implementation

---

## 1. Architecture & Pipeline

| Feature | Specification |
| :--- | :--- |
| **ISA** | **RV32I** (Base Integer) + **RV32M** (Hardware Multiply/Divide) + **Zicsr** (Hardware Counters) |
| **Pipeline** | **5-Stage In-Order** (`IF -> ID -> EX -> MEM -> WB`), peak **1.0 CPI** |
| **Forwarding** | Full `EX/MEM -> EX` and `MEM/WB -> EX` bypass (including store `rs2` data) + `WB -> ID` regfile bypass |
| **Hazard Control** | 1-cycle load-use interlock, 2-cycle branch/jump flush, multi-cycle MDU stall |
| **XLEN / Instruction** | `32-bit` datapath, fixed `32-bit` instructions, `32 x 32-bit` GPR (`x0 = 0`) |

---

## 2. Memory, Bus & MMIO Map

| Region | Address Range | Size | Details |
| :--- | :--- | :--- | :--- |
| **Unified RAM** | `0x0000_0000 - 0x0000_FFFF` | 64 KB | Dual-port (`IMEM` fetch + `DMEM` load/store with `wstrb[3:0]`), stack top `0x0001_0000` |
| **UART_TX** | `0x4000_0000` | 4 B | Write byte `[7:0]` -> emits `mmio_tx_valid_o` + `mmio_tx_data_o` |
| **UART_STATUS** | `0x4000_0004` | 4 B | Read bit `[0]` = `1` (TX ready) |
| **GPIO_OUT** | `0x4000_0008` | 4 B | 32-bit R/W general-purpose output register |
| **SIM_EXIT** | `0x4000_0010` | 4 B | Write non-zero -> halts simulation with `halt_code_o` |

---

## 3. Zicsr Hardware Counters & IDs

| CSR Address | Name | Description |
| :--- | :--- | :--- |
| `0xC00` / `0xB00` | `cycle` / `mcycle` | 64-bit cycle counter (low 32 bits) |
| `0xC80` / `0xB80` | `cycleh` / `mcycleh` | 64-bit cycle counter (high 32 bits) |
| `0xC02` / `0xB02` | `instret` / `minstret` | 64-bit retired instruction counter (low 32 bits) |
| `0xC82` / `0xB82` | `instreth` / `minstreth` | 64-bit retired instruction counter (high 32 bits) |
| `0xF11` | `mvendorid` | `32'h4C4B3332` (`"LK32"`) |
| `0xF12` | `marchid` | `32'h0000_0001` |

---

## 4. RTL & Software Layout
- `rtl/core/lk32_defs.svh` — Opcodes, ALU/MDU ops, CSR addresses
- `rtl/alu/lk32_alu.sv` — 32-bit ALU, barrel shifter, branch comparator
- `rtl/alu/lk32_mdu.sv` — 1-cycle 33x33 multiplier + 32-cycle restoring divider
- `rtl/regfile/lk32_regfile.sv` — 32x32-bit GPRs with WB-to-ID bypass
- `rtl/core/lk32_decoder.sv` — RV32IM + Zicsr decoder and immediate generator
- `rtl/core/lk32_hazard.sv` — Forwarding and pipeline stall/flush unit
- `rtl/core/lk32_core.sv` — Top 5-stage pipelined processor
- `rtl/mem/lk32_mem_if.sv` — 64 KB dual-port RAM + MMIO decoder
- `rtl/core/lk32_soc.sv` — SoC wrapper for simulation and FPGA top-level
- `sw/` — Linker script (`lk32.ld`), `crt0.S`, HAL, C benchmark (`main.c`), and GCC build script

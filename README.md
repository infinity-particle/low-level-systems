# low-level-systems

University coursework exploring low-level computer architecture — FPGA digital design in VHDL and x86 processor programming in assembly.

## Contents

### `vhdl/` — Digital Design (VHDL · Xilinx Vivado)

| Project | Description |
|---------|-------------|
| `Binary_Counter/` | 4-bit synchronous binary counter with reset |
| `Multiplexer/` | 4-to-1 MUX implemented two ways: using logical elements and using serial operators |
| `Testbenches/` | Behavioral simulation testbenches for counter and multiplexer verification |

### `assembly/` — Processor Architecture (x86 · C++)

| Lab | Description |
|-----|-------------|
| `MMX/` | Performance benchmark comparing scalar C, scalar x86 ASM, and MMX SIMD for integer array operations |
| `Math Coprocessor/` | Floating-point arithmetic using x87 FPU instructions via inline assembly |
| `Keyboard Controller/` | Direct I/O port programming to interface with the 8042 keyboard controller |
| `Real Time Clock/` | Reading date/time from CMOS RTC via I/O ports 0x70/0x71 |

## Tech Stack

`VHDL` · `x86 Assembly` · `C++` · `Xilinx Vivado` · `MSVC inline ASM`

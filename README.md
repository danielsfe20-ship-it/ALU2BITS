# Tiny Tapeout Verilog Project - ALU 2 Bits

[![gds](https://github.com/TU_USUARIO/TU_REPOSITORIO/actions/workflows/gds.yaml/badge.svg)](https://github.com/TU_USUARIO/TU_REPOSITORIO/actions/workflows/gds.yaml)
[![docs](https://github.com/TU_USUARIO/TU_REPOSITORIO/actions/workflows/docs.yaml/badge.svg)](https://github.com/TU_USUARIO/TU_REPOSITORIO/actions/workflows/docs.yaml)
[![test](https://github.com/TU_USUARIO/TU_REPOSITORIO/actions/workflows/test.yaml/badge.svg)](https://github.com/TU_USUARIO/TU_REPOSITORIO/actions/workflows/test.yaml)
[![fpga](https://github.com/TU_USUARIO/TU_REPOSITORIO/actions/workflows/fpga.yaml/badge.svg)](https://github.com/TU_USUARIO/TU_REPOSITORIO/actions/workflows/fpga.yaml)

## How it works

This project implements a **2-bit Arithmetic Logic Unit (ALU)** wrapped inside the standard Tiny Tapeout interface (`tt_um_alu_2bit`).

It takes two 3-bit operands (**A** and **B**) and a 2-bit operation code (**op**) to produce a 4-bit result (**Y**) along with three status flags: **Carry/Borrow (C)**, **Zero (Z)** and **Error (E)**.

The design is fully combinational.

### Pin mapping

- **Inputs** (`ui_in`):
  - `ui_in[2:0]` → Operand **A** (a2 a1 a0)
  - `ui_in[5:3]` → Operand **B** (b2 b1 b0)
  - `ui_in[7:6]` → Operation code **op** (op1 op0)

- **Outputs** (`uo_out`):
  - `uo_out[3:0]` → Result **Y** (y3 y2 y1 y0)
  - `uo_out[4]`   → Carry / Borrow flag (**C**)
  - `uo_out[5]`   → Zero flag (**Z**)
  - `uo_out[6]`   → Error flag (**E**) – active on division by zero
  - `uo_out[7]`   → Not used (tied to 0)

- Bidirectional pins (`uio`) are not used (`uio_oe = 0`, `uio_out = 0`).

### Operations and flags

| op[1:0] | Operation      | Description                                      | Flags          |
|---------|----------------|--------------------------------------------------|----------------|
| `00`    | **ADD**        | Y = A + B                                        | Z              |
| `01`    | **SUB**        | Y = A − B                                        | C (borrow), Z  |
| `10`    | **MUL**        | Y = (A × B)[3:0]                                 | C (overflow), Z|
| `11`    | **DIV**        | Y = A / B (integer quotient)                     | E, Z           |

**Flag details:**
- **C (Carry/Borrow)**: 
  - Subtraction → 1 when A < B (borrow)
  - Multiplication → 1 when the product needs more than 4 bits
- **Z (Zero)**: 1 when the result Y is zero **and** there is no carry and no error
- **E (Error)**: 1 only when dividing by zero (B = 0)

### Function select (op) specification

| op   | Binary | Operation | Result                    |
|------|--------|-----------|---------------------------|
| 0    | `00`   | ADD       | Y = A + B                 |
| 1    | `01`   | SUB       | Y = A − B                 |
| 2    | `10`   | MUL       | Y = (A × B)[3:0]          |
| 3    | `11`   | DIV       | Y = A / B  (E=1 if B=0)   |

## How to test

1. Set `ena = 1`.
2. Place the values on the input pins:
   - `ui_in[2:0]` = A (0–7)
   - `ui_in[5:3]` = B (0–7)
   - `ui_in[7:6]` = Operation code
3. Read the result on `uo_out[3:0]` and the flags on `uo_out[6:4]`.

**Example tests:**

| A | B | op  | Expected Y | C | Z | E | Description           |
|---|---|-----|------------|---|---|---|-----------------------|
| 3 | 2 | 00  | 5          | 0 | 0 | 0 | 3 + 2 = 5             |
| 5 | 2 | 01  | 3          | 0 | 0 | 0 | 5 − 2 = 3             |
| 2 | 5 | 01  | 13         | 1 | 0 | 0 | 2 − 5 (borrow)        |
| 3 | 3 | 10  | 9          | 0 | 0 | 0 | 3 × 3 = 9             |
| 5 | 5 | 10  | 9          | 1 | 0 | 0 | 5 × 5 = 25 → overflow |
| 6 | 2 | 11  | 3          | 0 | 0 | 0 | 6 / 2 = 3             |
| 4 | 0 | 11  | 0          | 0 | 0 | 1 | Division by zero      |

## External hardware

No specialized external hardware is required. The design is fully self-contained.

Optional recommendations:
- DIP switches or a microcontroller to drive the 8 input bits (`ui_in`)
- LEDs to display the 4-bit result and the 3 status flags (C, Z, E)

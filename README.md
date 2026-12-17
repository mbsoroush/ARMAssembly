# ⚙️ ARM Assembly Programming

A collection of eight introductory **ARM assembly programs** for the LPC2148 microcontroller (ARM7TDMI-S core), written for Keil µVision. Each program is a short, self-contained example of a core low-level concept: carry-aware arithmetic, bit manipulation, loops over data tables, subroutines, and number-system conversion.

![ARM Assembly](https://img.shields.io/badge/Language-ARM%20Assembly-543978?style=flat-square)
![ARM7](https://img.shields.io/badge/Architecture-ARM7TDMI--S-0091BD?style=flat-square)
![LPC2148](https://img.shields.io/badge/Microcontroller-LPC2148-03234B?style=flat-square)
![Keil](https://img.shields.io/badge/IDE-Keil%20µVision-00A98F?style=flat-square)

## 🧩 Programs

| File | What it does | Key instructions | Result |
|------|--------------|------------------|--------|
| `Addition.s` | Adds a list of 32-bit numbers into a **64-bit** sum, propagating the carry between words. | `ADDS`, `ADC`, `LDR` (post-indexed) | `0x1_FC47E6B8` |
| `Even&Odd.s` | Counts how many numbers in a list are even and how many are odd by testing bit 0. | `LSRS`, `BCC`, `STMIA` | 3 even, 1 odd |
| `Bitwise.s` | Evaluates `NOT((X << 1) OR (Y AND NOT Z))` using only bitwise operations. | `LSL`, `BIC`, `ORR`, `MVN` | `0xFF0EF7A5` |
| `DecimaltoHex.s` | Takes a 4-digit decimal number written as hex digits (`0x9876`) and converts it to its binary value. | `AND`, `LSR`, `MLA` | `0x2694` |
| `HextoDecimal.s` | Converts a hex value (`0xFFF`) to decimal digits, stored as packed BCD bytes. | `CMP`, `SUB`, `STRB` | `0x4095` (4095) |
| `Factorial.s` | Computes 10! with a subroutine and conditional instructions. | `BL`, `BX`, `MULGT`, `SUBGT` | `0x375F00` (3,628,800) |
| `LargestNumber.s` | Finds the largest unsigned value in a list. | `CMP`, `BHI` | `0xFFFFFFFF` |
| `ExpressionEvaluation.s` | Computes a dot product of two 10-element arrays with a 64-bit accumulator. | `UMLAL` | 220 |

The values above come from the sample data in each file. Change the `DCD` / `EQU` values to test other inputs.

## 🧠 Concepts Covered

- ARM assembly structure: `AREA`, `ENTRY`, `DCD`, `DCB`, `EQU`, `END`
- Load/store architecture and post-indexed addressing for walking through arrays
- Condition flags and conditional execution (`BNE`, `BHI`, `BCC`, `MULGT`)
- Multi-word (64-bit) arithmetic with carry (`ADDS` / `ADC`) and long multiply-accumulate (`UMLAL`)
- Barrel shifter usage, bit masking, and bit clearing
- Subroutines with `BL` and `BX LR`
- Decimal, hexadecimal, and BCD representation

## 🛠️ Tools

- **Language:** ARM assembly (ARM state)
- **Microcontroller:** LPC2148
- **Core:** ARM7TDMI-S
- **IDE / simulator:** Keil µVision

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/mbsoroush/ARMAssembly.git
   ```
2. In Keil µVision, create a new project and select the **NXP LPC2148** device.
3. If Keil offers to copy the startup code, choose **No**. Each program defines its own `ENTRY` point.
4. Add one `.s` file to the project. Use one program per project, since each has its own `ENTRY`.
5. Build the project, then start a debug session (the built-in simulator is enough).
6. Run the program and check the results:
   - **Registers window:** shows the working registers (`R0` to `R9`).
   - **Memory window:** open it at the `RESULT` label (or `X` / `Z` in some files) to see the stored output.

Each program ends in an infinite loop (`HERE B HERE`). When you reach it, the computation is finished.

## 📁 Repository Structure

```
ARMAssembly/
├── Addition.s
├── Bitwise.s
├── DecimaltoHex.s
├── Even&Odd.s
├── ExpressionEvaluation.s
├── Factorial.s
├── HextoDecimal.s
├── LargestNumber.s
└── README.md
```

## ⚖️ License

This project is licensed under the GNU Affero General Public License v3.0 (AGPL-3.0). See the [LICENSE](LICENSE) file for details.

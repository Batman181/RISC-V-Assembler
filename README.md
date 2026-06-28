# RISC-V Assembler

This is a group project we built for CS206 Foundations of Computer Systems. It is a RISC-V assembler written in Python that reads a RISC-V assembly file and converts every instruction in it into its 32-bit machine code equivalent in hexadecimal format. The output also shows the original instruction alongside the machine code and a breakdown of all the binary fields so you can clearly see how each instruction was encoded.

---

## Table of Contents

- [What This Project Does](#what-this-project-does)
- [What is RISC-V](#what-is-risc-v)
- [Project Structure](#project-structure)
- [How the Assembler Works Inside](#how-the-assembler-works-inside)
  - [Pass One - Building the Symbol Table](#pass-one---building-the-symbol-table)
  - [Pass Two - Generating Machine Code](#pass-two---generating-machine-code)
- [Supported Instructions](#supported-instructions)
- [Supported Data Directives](#supported-data-directives)
- [How to Run](#how-to-run)
- [Input Format](#input-format)
- [Output Format](#output-format)
- [Example](#example)
- [Test Cases](#test-cases)
- [Team](#team)
- [License](#license)

---

## What This Project Does

When you write code in assembly language, it is still human readable text like `addi x1 x0 10`. But a real processor does not understand text at all. It only understands binary, which we usually write in hexadecimal form like `0x00A00093`. The job of an assembler is to translate that human readable assembly into the actual numbers the processor can execute. That is exactly what this project does.

You write your RISC-V assembly code in a file called `input.asm`, run the assembler, and it produces `output.mc` containing the machine code for every instruction along with the memory address where each instruction would live in the processor.

The assembler also handles the `.data` section of your program where you can define variables — bytes, half words, words, double words, and strings. These get placed in data memory starting from address `0x10000000`, and the assembler figures out how many bytes each one takes and lays them out correctly in memory.

---

## What is RISC-V

RISC-V (pronounced "risk five") is an open source instruction set architecture. An instruction set architecture, or ISA, is basically the rulebook that defines what operations a processor can do and how those operations are encoded in binary. RISC-V follows the RISC philosophy which stands for Reduced Instruction Set Computer. The idea is to have a small, clean set of simple instructions rather than a large complex set. This makes processors easier to design and programs easier to reason about at the hardware level.

Every RISC-V instruction is exactly 32 bits wide. Those 32 bits are split into different fields — opcode, funct3, funct7, register numbers, and immediate values — and the exact layout of those fields depends on the instruction format (R, I, S, SB, U, or UJ). Our assembler knows the layout for every instruction format and correctly packs all the fields into the right bit positions.

---

## Project Structure

```
RISC-V-Assembler/
│
├── assembler.py          # The main assembler — all the logic lives here
├── test_cases/           # Sample .asm input files and their expected .mc outputs
├── .gitignore
├── LICENSE
└── README.md
```

The whole assembler is in one Python file. It is organized into clearly separated functions — one for reading the file, one for the first pass (label scanning), separate functions for parsing each instruction format, and one for writing the output.

---

## How the Assembler Works Inside

The assembler processes your `.asm` file in two passes. This two-pass design is a standard technique used in real assemblers and is necessary because of labels. If a branch instruction near the top of your file jumps to a label that is defined later in the file, the assembler needs to know that label's address before it can encode the branch. The two-pass approach solves this.

### Pass One - Building the Symbol Table

In the first pass the assembler reads through every line of your file without generating any output. Its only job is to find all the labels and figure out what address each one corresponds to. It does this by counting up the addresses of instructions in the `.text` section (each instruction is 4 bytes, so addresses go 0x0, 0x4, 0x8, and so on) and the bytes used by data in the `.data` section (starting from `0x10000000`). Every time it sees a label like `loop:` or `end:`, it records the label name and its current address in a dictionary called the symbol table.

By the end of pass one, the symbol table has every label and its exact memory address. Branch instructions and jump instructions need these addresses to calculate the offset they need to jump by.

### Pass Two - Generating Machine Code

In the second pass the assembler reads through the file again, this time actually encoding each instruction. For each instruction it looks up which format it belongs to (R, I, S, SB, U, or UJ), calls the corresponding parsing function, and that function packs all the bit fields together into a 32-bit binary string. The binary string is then converted to an 8-digit hexadecimal number.

The output for each instruction includes the memory address, the hex machine code, the original assembly line as a comment, and a breakdown showing the value of each field like opcode, funct3, funct7, rd, rs1, rs2, and immediate. This makes it very easy to verify that the encoding is correct.

For data directives in the `.data` section, the assembler converts each value to its hex representation and assigns it the correct byte address in data memory.

---

## Supported Instructions

RISC-V has six instruction formats and our assembler handles all of them.

**R Format** — register to register operations

These take two source registers (rs1 and rs2) and write the result to a destination register (rd). The encoding has fields for opcode, funct3, funct7, and three register numbers.

```
add, sub, and, or, xor, sll, srl, sra, slt
mul, div, rem
addw, subw, mulw, divw, remw
```

**I Format (Arithmetic)** — register plus immediate

These use one source register and a 12-bit signed constant embedded in the instruction itself. Useful for adding a fixed number, masking bits, and so on.

```
addi, addiw, andi, ori
```

**I Format (Load)** — loading from memory

These load a value from memory into a register. The memory address is calculated as a base register plus a signed offset. The offset and base register can be written either as `imm(reg)` or separately.

```
lb, lh, lw, ld
```

**I Format (Jump Register)**

```
jalr
```

**S Format** — store to memory

These save a register value into memory. The address is base register plus offset, and the offset bits are split across two parts of the instruction (this is a quirk of the RISC-V encoding).

```
sb, sh, sw, sd
```

**SB Format** — conditional branches

These jump to a label if a condition between two registers is true. The jump target is encoded as a signed byte offset from the current instruction's address. The assembler looks up the label in the symbol table and computes the offset automatically.

```
beq, bne, blt, bge
```

**U Format** — upper immediate

These load a 20-bit value into the upper 20 bits of a register, used for loading large constants or building addresses.

```
lui, auipc
```

**UJ Format** — unconditional jump

Jumps to a label with a 20-bit offset from the current instruction. Like branches, the assembler resolves the label address from the symbol table.

```
jal
```

The assembler supports both numeric register names like `x0, x1, x2 ... x31` and the ABI alias names like `zero, ra, sp, gp, a0, a1, s0, t0` and so on. Both styles work interchangeably.

---

## Supported Data Directives

In the `.data` section you can define variables that get laid out in data memory. The assembler supports the following directives:

| Directive | What it stores | Size per value |
|---|---|---|
| .byte | A 1-byte integer | 1 byte |
| .half | A 2-byte (16-bit) integer | 2 bytes |
| .word | A 4-byte (32-bit) integer | 4 bytes |
| .dword | An 8-byte (64-bit) integer | 8 bytes |
| .asciz | A null-terminated ASCII string | 1 byte per character + 1 null byte |

You can pass multiple comma-separated values to `.byte`, `.half`, `.word`, and `.dword` and each one gets its own address. Values can be written in decimal or hex (like `0xA2`). Negative numbers are handled correctly using two's complement.

The `.globl` directive is recognized and silently ignored (it is used by linkers, not assemblers).

---

## How to Run

You just need Python 3 installed. No external libraries needed.

Step 1 — Clone the repo:

```bash
git clone https://github.com/Batman181/RISC-V-Assembler.git
cd RISC-V-Assembler
```

Step 2 — Create your assembly file named `input.asm` in the same folder. (You can also use one of the files from `test_cases/` to try it out.)

Step 3 — Run the assembler:

```bash
python assembler.py
```

Step 4 — The output will be saved as `output.mc` in the same folder.

To check if Python is installed:

```bash
python --version
```

or

```bash
python3 --version
```

If you are on Linux or Mac and `python` does not work, try `python3 assembler.py` instead.

---

## Input Format

Your `.asm` file should follow these rules:

- Each instruction goes on its own line
- Comments start with `#` and can go at the end of a line or on their own line
- Labels end with `:` and can be on their own line or at the start of an instruction line
- The `.text` section (instructions) comes first, the `.data` section (variables) can come after
- Load and store instructions can write the offset and base register either as `offset(base)` or as two separate arguments

Example of what a valid input file looks like:

```asm
.text
addi x1 x0 10         # x1 = 10
addi x2 x1 20         # x2 = x1 + 20
sw x2 0(x1)           # store x2 at address x1 + 0
loop:
    beq x1 x2 end     # if x1 == x2, jump to end
    addi x1 x1 1
    jal x0 loop
end:
    add x3 x1 x2
.data
count : .word 5
msg   : .asciz "hello"
```

---

## Output Format

Each line in `output.mc` for the `.text` section looks like this:

```
0x0 0x00A00093, addi x1 x0 10 # 0010011-000-NULL-00001-00000-NULL-000000001010
```

Breaking that down:
- `0x0` is the memory address of this instruction
- `0x00A00093` is the 32-bit machine code in hexadecimal
- `addi x1 x0 10` is the original instruction repeated as a comment
- After `#` is the binary field breakdown showing opcode, funct3, funct7, rd, rs1, rs2, and immediate — `NULL` means that field does not exist for this instruction format

For the `.data` section, each byte gets its own line:

```
0x10000000 0x05
0x10000001 0x00
0x10000002 0x00
0x10000003 0x00
0x10000004 0x68    <- 'h' in ASCII
0x10000005 0x65    <- 'e' in ASCII
```

---

## Example

Input (`input.asm`):

```asm
.text
addi x1 x0 10
addi x2 x1 20
sw x2 0(x1)
.data
a : .byte 1,2,3
b : .word 0xA2,45
c : .asciz "Hi"
```

Output (`output.mc`):

```
.text
0x0 0x00A00093, addi x1 x0 10 # 0010011-000-NULL-00001-00000-NULL-000000001010
0x4 0x01408113, addi x2 x1 20 # 0010011-000-NULL-00010-00001-NULL-000000010100
0x8 0x0020A023, sw x2 0(x1) # 0100011-010-NULL-NULL-00001-00010-000000000000
.data
0x10000000 0x01
0x10000001 0x02
0x10000002 0x03
0x10000003 0x000000a2
0x10000007 0x0000002d
0x1000000b 0x48
0x1000000c 0x69
0x1000000d 0x00
```

---

## Test Cases

The `test_cases/` folder contains sample `.asm` input files you can use to test the assembler. These were the test cases we used during development to verify that each instruction type was being encoded correctly. You can copy any of them to the main folder as `input.asm` and run the assembler to see the output.

---

## Team

This project was made as a group assignment for CS206 Foundations of Computer Systems.

| Name | GitHub |
|---|---|
| Kush Mistry | [@Batman181](https://github.com/Batman181) |
| Rishi Datt Gupta | [@rishidatt2006-gif](https://github.com/rishidatt2006-gif) |

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

Built for CS206 Foundations of Computer Systems using Python.

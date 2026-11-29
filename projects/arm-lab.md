# ARMv7 and RISC-V arithmetic lab

A group project from **PCS3732 — Laboratório de Processadores** at Universidade de São Paulo. We implemented the same five-operation calculator in two instruction sets, making it possible to compare register use, branches, and arithmetic loops directly.

The code belongs in our [shared course repository](https://github.com/isabelagregio/PCS3732-laboratorio-processadores), maintained by [Isabela Pereira Gregio](https://github.com/isabelagregio). This page documents the calculator and links to the original team work rather than duplicating its source.

- [ARMv7 calculator](https://github.com/isabelagregio/PCS3732-laboratorio-processadores/blob/main/aula_8/CPULator_armv7.asm)
- [RISC-V calculator](https://github.com/isabelagregio/PCS3732-laboratorio-processadores/blob/main/aula_8/CPULator_riscv.asm)

## Register interface

Each file is a standalone program starting at `_start`. The first instructions set the operands, operation code, and error flag. These are custom register assignments for the exercise, rather than a function-call ABI.

| Purpose | ARMv7 | RISC-V |
| --- | --- | --- |
| Operand A | `r0` | `x10` (`a0`) |
| Operand B | `r1` | `x11` (`a1`) |
| Operation code | `r2` | `x12` (`a2`) |
| Result | `r3` | `x13` (`a3`) |
| Error flag: 0 = OK, 1 = error | `r10` | `x20` (`s4`) |
| Remainder after valid division | `r4` | `x6` (`t1`) |

The routines also use scratch registers: `r4`–`r5` on ARMv7 and `x5`–`x8` on RISC-V. They do not preserve registers as reusable library functions would.

| Code | Operation | Implementation | Example result |
| --- | --- | --- | --- |
| `0` | A + B | One addition instruction | 10 + 3 → 13 |
| `1` | A − B | One subtraction instruction | 10 − 3 → 7 |
| `2` | A × B | Shift-and-add loop | 10 × 3 → 30 |
| `3` | Integer A ÷ B | Repeated subtraction | 10 ÷ 3 → 3, remainder 1 |
| `4` | A! | Descending loop using `MUL` / `mul`; B is ignored | 5! → 120 |

Division by zero and unknown operation codes set the result to **0** and the error flag to **1**. Successful operations leave the initialized error flag at **0**. Completion branches to the infinite loop named `fim`, so the result remains available in the registers.

## Try it in CPUlator

1. Open the official [ARMv7 simulator](https://cpulator.01xz.net/?sys=arm) or [RISC-V RV32 simulator](https://cpulator.01xz.net/?sys=rv32), matching the source file above.
2. Copy that complete source into the editor. Edit the initial operand and operation-code instructions to choose a calculation. Both files initially select A = 10, B = 3, code = 0.
3. Select **Compile and Load (F5)**. In the Disassembly view, find `fim` and set a breakpoint on its branch instruction by clicking the breakpoint gutter.
4. Continue execution to that breakpoint, then inspect the result and error registers in the Registers panel. Use decimal display for the examples here.
5. For another case, edit the initial values and compile again. Merely changing an input register before starting will be undone by the initialization instructions.

CPUlator's [official documentation](https://cpulator.01xz.net/doc/) explains the editor, register view, and breakpoints. The RISC-V factorial uses `mul`, so it needs the integer multiplication **M extension**, rather than a base RV32I-only environment.

## A short walkthrough

For multiplication with A = 10 and B = 3, the loop starts with an accumulator of 0 and working operands 10 and 3. The low bit of 3 is set, so it adds 10. It then shifts the working operands to 20 and 1, adds 20, and shifts again. The multiplier becomes 0 and the result is 30.

The two versions express the same decisions differently: ARMv7 uses a conditional `ADDNE`, while RISC-V uses a branch to skip the addition. Division offers another visible trace: with 10 and 3, the partial remainder follows 10 → 7 → 4 → 1 while the quotient increases to 3.

## Suggested checks and limits

These are expected results from reading the source, for trying in the simulator:

| A | B | Code | Expected result | Error | Additional check |
| --- | --- | --- | --- | --- | --- |
| 10 | 3 | 0 | 13 | 0 | Default program |
| 10 | 3 | 1 | 7 | 0 | Subtraction |
| 10 | 3 | 2 | 30 | 0 | Shift-and-add |
| 10 | 3 | 3 | 3 | 0 | Remainder register = 1 |
| 5 | 0 | 4 | 120 | 0 | B is ignored |
| 0 | 0 | 4 | 1 | 0 | 0! |
| 10 | 0 | 3 | 0 | 1 | Division by zero |
| 10 | 3 | 5 | 0 | 1 | Invalid operation code |

Use small, non-negative inputs and a positive divisor for the arithmetic-loop examples. The programs have no signed-input validation or overflow reporting. In particular, the factorial loop also returns 1 for negative inputs, and repeated-subtraction division is not a general signed-division implementation. Results use 32-bit registers; factorial overflows that range beyond 12!. Large quotients make the division loop slow.

The calculator has no terminal input or printed output; its interface is the register state. The source and simulator setup were reviewed for this guide. The checks above have not been executed in CPUlator.

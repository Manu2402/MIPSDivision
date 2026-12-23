# MIPSDivision

*A from-scratch signed integer division in MIPS32 Assembly — built with a hardware exception handler instead of the built-in `div` instruction.*

![MIPS32](https://img.shields.io/badge/ISA-MIPS32-blue) ![Assembly](https://img.shields.io/badge/Language-Assembly-lightgrey) ![License](https://img.shields.io/badge/License-MIT-green)

## 🔎 overview/

MIPSDivision is a MIPS32 assembly program that computes the quotient and remainder of two signed integers entered by the user — without using the CPU's built-in division pseudo-instruction. Instead, it implements division from scratch via repeated subtraction, and handles the divide-by-zero case through a real exception handler wired into the `.ktext` exception vector.

- **Why:** It was built as an academic assignment, but the actual goal was self-imposed: understand how a CPU actually reacts to an illegal operation at the hardware level, rather than trusting a pseudo-instruction to fail gracefully.
- **What I learned:**
  - How to program close to the hardware on architecture that's *older and stricter* than anything used day-to-day, where every register has a manual contract (ABI) instead of a compiler enforcing one.
  - How MIPS exception handling actually works: trapping into `.ktext`, inspecting the Cause/EPC registers, and rewriting the return address to redirect execution.
  - How to think in terms of instruction-level control flow tricks (delay slots, branch-and-fallthrough) that higher-level languages normally hide.
- **My role:** Built solo in two days.
- **Status:** Complete, self-contained, single-file program.

## 🕹️ functional/

### Quick start

**Requirements**

- A MIPS simulator capable of running syscalls and exception handlers, such as [MARS](https://dpetersanderson.github.io/) or QtSpim.

**Setup**

1. Download and open MARS (or QtSpim).
2. Load `MIPSDivision.asm`.
3. Assemble and run.

No prebuilt binary — run directly from source in a MIPS simulator.

### Usage

The program is entirely console-driven:
1. On launch, it prints a welcome message.
2. It asks for the **first number**.
3. It asks for the **second number**.
4. If the second number is `0`, an exception is thrown, an error message is printed, and the program loops back to ask for the second number again — no crash, no restart needed.
5. Otherwise, it prints the **quotient** and the **remainder** of the division, then exits cleanly (`exit code 0`).

### Configuration

No runtime configuration — the program only takes the two integers as interactive input.

### Tech stack

- **Language:** MIPS32 Assembly
- **Runtime/target:** MIPS32 simulator (no real hardware needed)

## ⚙️ technical/

### Architecture

Single `.text` program with three logical blocks:
- **`main`**: entry point — handles I/O (prompts, reads, prints results), and orchestrates calls to `division` and `evaluate`.
- **`division`**: computes the unsigned magnitude of quotient and remainder via repeated subtraction, after normalizing both operands to positive.
- **`evaluate`**: re-applies the correct sign to quotient/remainder based on the original signs of the two operands, following standard signed-division sign rules.

A dedicated **exception handler** lives in `.ktext` at `0x80000180`, the standard MIPS32 exception vector address.

**ABI (register contract)**

| Register | Role |
|---|---|
| `$a0` | First number |
| `$a1` | Second number |
| `$s0` | Quotient |
| `$s1` | Remainder |

### Key algorithms & data structures

Division is computed with the naive/manual approach a hardware `div` circuit would otherwise abstract away:
1. Both operands are sign-checked with `slti`; negative operands are flipped to positive (`mul ×-1`) so the core loop only deals with magnitudes.
2. The quotient is accumulated by repeatedly subtracting the divisor from the dividend until the remainder becomes negative, using a branch-delay-slot trick to increment/decrement the quotient counter (`$s0`) correctly around the loop-exit branch.
3. Once the loop exits, `evaluate` restores the correct sign combination on quotient and remainder based on the original operand signs (both negative → remainder negated; one negative → quotient and remainder negated; etc.), matching signed integer division semantics.

This is intentionally an **O(n)** algorithm (n = number of subtractions), a direct trade-off explained below.

### Design decisions

**A real hardware exception for divide-by-zero**

- **Choice:** Rather than just checking for divide-by-zero with a branch and printing an error (the "safe" approach), the exception path was deliberately routed through a **real hardware exception**: a `syscall` is triggered on purpose when the second operand is `0`, trapping into the exception vector at `0x80000180`. The handler then reads the faulting address out of `$14` (EPC), overwrites it with the address of the `retry` label, and returns with `eret` — resuming execution as if the user had simply been asked for input again.
- **Cost:** This meant reasoning about coprocessor 0 registers and the exact mechanics of exception return, instead of just avoiding the crash with ordinary control flow.

### Testing

Manually tested in the simulator across the sign combinations the `evaluate` routine explicitly branches on: positive/positive, negative/positive, positive/negative, and negative/negative operands, plus the divide-by-zero path to confirm the exception handler correctly loops back to `retry` instead of terminating the program.

## License & credits

Released under the [MIT License](LICENSE).

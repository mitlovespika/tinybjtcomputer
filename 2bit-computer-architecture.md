# 2-bit computer: architecture

A tiny **stored-program** computer: it reads instructions from its own memory, one after another, and runs them. Everything is 2 bits wide, so numbers go 0–3.

## The big picture

```
            ┌───────────────┐   address    ┌──────────────────────┐
  CLOCK ───►│ PROGRAM       │─────────────►│ PROGRAM MEMORY (ROM) │
  (button)  │ COUNTER (PC)  │   (2 bits)   │ 4 rows × 4 bits      │
            │ 2 bits        │◄──┐          │ diode matrix         │
            └───────────────┘   │          └──────────┬───────────┘
                                │ jump address        │ instruction (4 bits)
                                │                     ▼
                                │          ┌──────────────────────┐
                                └──────────┤ DECODER              │
                                           │ opcode → LDI/ADD/    │
                                           │          JMP/HLT     │
                                           └──────────┬───────────┘
                                                      │ control lines
                                                      ▼
            ┌───────────────┐           ┌──────────────────────┐
            │ REGISTER A    │──────────►│ ADDER                │
  CLOCK ───►│ 2 bits        │◄──────────┤ A + n                │◄── n (operand)
            │ → LEDs        │  (or n    └──────────────────────┘
            └───────────────┘   for LDI)
```

## The 5 blocks

| Block | What it does | ~Transistors |
|---|---|---|
| **Program counter (PC)** | 2-bit number saying which instruction is next (0–3). Normally adds 1 each tick; on JMP it loads the operand instead. | ~10 (2 bits × 4 for storage, ~2 for the +1 logic) |
| **Program memory (ROM)** | 4 instructions × 4 bits. Each row is one instruction; a diode at a crossing = 1, no diode = 0. You program it by placing diodes. | 4 (row drivers) |
| **Decoder** | Looks at the top 2 bits (opcode) and turns on the right control line. | 3–4 |
| **Adder** | Adds the operand n to A. 2-bit ripple adder, diode logic + a few transistors. | 6–8 |
| **Register A** | The accumulator: the computer's one working number, shown on 2 LEDs. | 8 (2 bits × 4) |
| **Clock** | Push button + debounce. Each press = one instruction. | 2 |
| | **Total** | **~35–40 of your 50** |

## Instruction format (4 bits)

```
 bit:  3   2   1   0
     [ opcode ][ operand n ]
```

| Opcode | Name | What happens on a clock tick |
|---|---|---|
| 00 | `LDI n` | A = n, PC = PC + 1 |
| 01 | `ADD n` | A = A + n (wraps 3 → 0), PC = PC + 1 |
| 10 | `JMP n` | PC = n (A unchanged) |
| 11 | `HLT` | nothing changes, the computer stops |

## Example program: count 0, 1, 2, 3, 0, 1 …

| Address | Instruction | Bits |
|---|---|---|
| 0 | LDI 0 | 00 00 |
| 1 | ADD 1 | 01 01 |
| 2 | JMP 1 | 10 01 |
| 3 | (unused) | 11 00 |

Press the button and the LEDs on A count up forever. Change the diodes in row 1 to `01 10` (ADD 2) and it counts 0, 2, 0, 2 instead. **That is programming.**

## One tick, step by step (single-cycle design)

1. PC points at a row of the ROM. That row's diodes put the 4 instruction bits on the wires.
2. The decoder sees the opcode and picks one action.
3. The adder is always computing A + n in the background.
4. **Press the button** (clock edge): A grabs its new value (adder output, or n for LDI), and PC grabs its new value (PC + 1, or n for JMP).
5. Release the button. Now the next instruction is showing, ready for the next press.

Every instruction finishes in **one** tick. That's why we don't need a step counter or microcode, which saves a lot of transistors.

### The trick for registers: press = phase 1, release = phase 2
A register can't load a new value that depends on itself (A = A + n) in the same instant, or it races around in a loop. The fix is two latches per bit:
- **Button pressed:** the first latch (the "master") copies the new value. The output doesn't change yet.
- **Button released:** the second latch (the "slave") copies the master, and the output updates.

So each register bit = 2 latches × 2 transistors = 4 transistors. That's where most of the budget goes.

## With one breadboard

You can't fit the whole thing on one board, and you don't need to yet. Build **one block at a time**, test it, photograph it, then take it apart or move it:

1. **One latch** (2 transistors + LEDs + 2 buttons for set/reset). Learn how memory works.
2. **One register bit** (master + slave, clock button). Check it only updates on release.
3. **1-bit full adder** in diode logic, with switches as inputs.
4. **ROM**: 4 rows of diodes, select a row by hand with a jumper wire, read the 4 bits on LEDs.
5. PC, decoder, then join everything.

For the final machine you'll likely need **2 breadboards** (one 64-row board has ~128 strips; the machine needs ~170–190 nodes) and **~50–80 1N4148 diodes**. Keep the power supply on its own small board or the cardboard box.

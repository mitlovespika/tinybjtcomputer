# Step 2: the D latch (a bit you can *write*)

Your SR latch needs two buttons: one to set, one to reset. A computer doesn't work like that. It has a **data** wire, **D** (is the new value 1 or 0?), and a **clock** wire, **CLK** (store it *now*). That's a **D latch**:

- **CLK not pressed:** the latch ignores D and keeps its value.
- **CLK pressed:** the latch copies D.

You'll build it by adding 4 transistors to your working step 1 latch. **Leave step 1 exactly as it is.**

## The idea

Your latch is controlled by pulling a base to GND:
- pull **Q1's base** low → right LED on → **Q = 1**
- pull **Q2's base** low → left LED on → **Q = 0**

So we need:
- pull Q1's base low when **CLK = 1 and D = 1**
- pull Q2's base low when **CLK = 1 and D = 0**

"Pull low only when A **and** B" = two transistors **in series** to GND: current only flows when both are on. **CLK goes on the top transistor, D on the bottom one.** (The order matters. A transistor whose emitter is left floating leaks current from its base out of its *collector*. With CLK on top, that leak only happens while CLK is pressed, and it pushes the latch the same way as the other side, so it helps instead of fighting.)

```
        Q1 base                   Q2 base
           │                         │
         C │                       C │
 CLK ─[10k]─B  Q3         CLK ─[10k]─B  Q5
         E │                       E │
         C │                       C │
   D ─[10k]─B  Q4          D̄ ─[10k]─B  Q6
         E │                       E │
          GND                       GND
```

## Parts
- 4 more **BC547** (same type as step 1, so the pinout is the same: flat face towards you → **C B E** left to right)
- 5× 10k
- Your **6-leg self-locking switch** as the **D switch**. Locking is exactly what you want for data, and its two rows give you D and D̄ for free.
- A jumper wire (or a momentary button) as **CLK**

## Wiring (continuing your step 1 layout: Q1 in rows 10–12, Q2 in rows 20–22)

| Part | Rows | Connections |
|---|---|---|
| **Q3** (CLK, top, D side) | C = 26, B = 27, E = 28 | jumper **row 26 → row 11** (Q1 base) |
| **Q4** (D, bottom) | C = 30, B = 31, E = 32 | jumper **row 28 → row 30**; **row 32 → GND** |
| **Q5** (CLK, top, D̄ side) | C = 36, B = 37, E = 38 | jumper **row 36 → row 21** (Q2 base) |
| **Q6** (D̄, bottom) | C = 40, B = 41, E = 42 | jumper **row 38 → row 40**; **row 42 → GND** |
| **CLK point** | row 45 | the CLK jumper wire plugs in here; touch its free end to +5 V = clock pulse |
| 10k | row 45 → row 27 | CLK to Q3 |
| 10k | row 45 → row 37 | CLK to Q5 |
| 10k | row 45 → GND | pull-down: keeps CLK at 0 when you're not touching it |
| 10k | → row 31 | from the D switch, row A middle leg |
| 10k | → row 41 | from the D switch, row B middle leg |

**D switch (6 legs = 2 rows of 3):**
- Row A: middle → 10k → row 31; one outer leg → **+5 V**; the other outer leg → **GND**
- Row B: middle → 10k → row 41; the outer legs **crossed** compared with row A (the leg next to row A's +5 leg goes to **GND**, the other to **+5 V**)

So when D sends +5 V to Q4, it automatically sends GND to Q6, and vice versa. Make sure every switch leg sits in its **own** strip.

⚠️ Check your rails: on a split board they probably break around row 30. Bridge both + and − across the break.

## Tests
1. **Don't touch CLK. Flip D back and forth.** Nothing happens. The latch ignores D.
2. **Set D one way, touch CLK to +5 V, remove it.** The right LED (Q) follows D and stays.
3. **Flip D, pulse CLK again.** Q changes to the new D.
4. **Hold CLK on +5 V and flip D.** Q follows D live, as long as CLK is held.

## Think about it
Test 4 shows the D latch is "transparent" while the clock is high.
- Imagine the computer doing **A = A + 1**, where the adder's output feeds back into this latch's D. What goes wrong if the latch is transparent for the whole time you hold the button?
- That problem is what step 3 (master-slave) fixes.

Transistor count so far: **6**.

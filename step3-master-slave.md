# Step 3: master-slave flip-flop (changes exactly once per press)

Two D latches in a row, with opposite clocks:

```
   D ──►[ MASTER latch ]──Q──►[ SLAVE latch ]──► OUTPUT (slave LEDs)
          open when             open when
          CLK = 1               CLK = 0
          (button pressed)      (button released)
```

| Button | Master | Slave | Output |
|---|---|---|---|
| pressed (CLK = 1) | **copies D** | holding | doesn't change |
| released (CLK = 0) | holding | **copies master** | changes **now** |

The two latches are never open at the same time, so a signal can't race all the way through. The output changes **once**, at the moment you **release** the button.

## What you're adding

- **Master** = the D latch you already built (top half of the board, rows 8–45). Don't change it.
- **Slave** = a **copy of the same D latch** built on the **bottom half** of the board, same row numbers, flat faces towards you. 6 more BC547s, 2 LEDs (same colour!).
- **Inverter** (1 BC547) to make **CLK̄** (NOT CLK) for the slave.

Total so far: 6 + 6 + 1 = **13 BC547s** (you have 15).

### Power the bottom half
Bridge the top **+** rail to the bottom **+** rail, and **−** to **−**. Same care as before: red to red, blue to blue, check it doesn't short, and bridge the bottom rails across their mid-board break too.

## Wiring

### 1. The slave latch (bottom half)
Build exactly what you have on top, rows 8–42, **with two changes**:
- **No D switch.** The slave's D comes from the master (step 3 below).
- **No 10k pull-down** from row 45 to GND. The slave's clock is actively driven by the inverter.

### 2. The inverter (top half, rows 50–52)

| Part | Rows | Connections |
|---|---|---|
| **Q13** (inverter) | C = 50, B = 51, E = 52 | **row 52 → GND** |
| 1k | row 50 → **+5 V** | pull-up, so CLK̄ is high when Q13 is off |
| 10k | **row 45 (top, master CLK) → row 51** | CLK drives the inverter |
| wire | **row 50 (top) → row 45 (bottom)** | CLK̄ becomes the slave's clock |

CLK low → Q13 off → row 50 is high → slave open.
CLK high → Q13 on → row 50 is ~0 V → slave closed.

### 3. Master → slave data

| From (top half, master) | Through | To (bottom half, slave) |
|---|---|---|
| row 10 (master Q1 collector) | 10k | **row 31** (slave's D transistor base) |
| row 20 (master Q2 collector) | 10k | **row 41** (slave's D̄ transistor base) |

*Why those rows:* when the master stores Q = 1, its Q1 is **off**, so row 10 is **high**. That's exactly the "D = 1" the slave needs. Row 20 is always the opposite, which is D̄. A latch gives you D and D̄ for free!

## Tests (D from your switch / jumper pair on the master)
1. Set D = 1, **press and hold** CLK. **Master** LEDs change to 1, **slave** LEDs don't move.
2. **Release** CLK. Now the **slave** changes to 1.
3. Set D = 0. Slave doesn't change (nothing happens until you clock).
4. Press: master → 0, slave stays 1. Release: slave → 0.

## The magic test: a 1-bit counter
Remove the D switch wires from the master and connect the master's D to the slave's **opposite** output:
- **row 20 (bottom, slave Q̄) → 10k → row 31 (top)**
- **row 10 (bottom, slave Q) → 10k → row 41 (top)**

Now every press + release **flips** the output: 0, 1, 0, 1 … It's a toggle flip-flop, and the start of a **counter**. Two of these chained together count 0, 1, 2, 3, which is your **program counter**.

Question for you: with the **D latch** from step 2 wired this way (no slave), what would happen while you hold the button? Why does the master-slave fix it?

# Step 1: one bit of memory (SR latch)

Two transistors that **remember** a 1 or a 0 after you let go of the button. Every register in your computer is built from this.

## Parts
- 2× **2N2222** (or 2N3904). Use the **same type for both** so the pinouts match.
- 2× 1k, 2× 10k resistors
- 2× LEDs (different colours help: LED2 green = Q, LED1 red = Q̄)
- 2× **momentary** push buttons (not self-locking), or just use a jumper wire: touch the base to GND for a second
- 5 V supply (your LiPo box, with the fuse!)

**Pinout, 2N2222 / 2N3904:** flat side facing you, legs down → **E  B  C** (left to right).

## Circuit

```
        +5 V                         +5 V
         │                            │
        [1k]                         [1k]
         │                            │
      LED1 (Q̄)                    LED2 (Q)
         │ cathode                    │ cathode
         ├───────[10k]───┐  ┌───[10k]─┤
         │                ╲╱          │
       C │                ╱╲          │ C
   Q1  ──┤B ◄────────────┘  └──────► B├──  Q2
       E │                            │ E
         │                            │
        GND                          GND

   Q1 base ──[SET button]── GND
   Q2 base ──[RESET button]── GND
```

In words:
1. Each transistor: **emitter → GND**, **collector → LED cathode**, LED anode → **1k → +5 V**.
2. **Cross-couple:** Q1's collector → 10k → Q2's base. Q2's collector → 10k → Q1's base.
3. **SET** button from Q1's base to GND. **RESET** button from Q2's base to GND.

## Tests
1. **Power on:** exactly **one** LED lights. Which one is random.
2. **Press SET** → the red LED1 goes **off** and the green LED2 (Q = 1) comes **on**. **Let go** and it stays like that. *That's memory.*
3. **Press RESET** → it flips back. Let go and it stays.
4. Press SET a few more times. Nothing changes, because it's already set.
5. Unplug the power and plug it back in. It forgets. (Like RAM.)

**Reading the LEDs:** in this circuit an "off" LED still glows **dimly**, because a small current leaks through it into the other transistor's base. So **dim = off, normal brightness = on**. If an LED is ever *brighter* than normal, its 1k resistor is being bypassed somewhere.

## Think about it (tell me your answers)
- Why does it **stay** after you let go? Follow the loop: Q1 on → Q1 collector low → ... ?
- What happens if you hold **both** buttons? Why is that called the "forbidden" state?
- Where does each 10k carry current, and why 10k instead of 1k?

## Next step
Step 2 adds a **clock**: two of these latches in a row (master + slave) so the bit only changes when you press and release a single button.

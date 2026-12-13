# Wire cut list: generic sizes (62 cm, zero waste)

Cut your 62 cm into **3 standard sizes**. Each length **includes ~7 mm stripped at each end**. Standard sizes can be reused in every future step, so nothing goes to waste.

| Size | Length | Qty | Total | Spans about | Typical use |
|---|---|---|---|---|---|
| **S** | 3.5 cm | **6** | 21 cm | up to ~6 rows (strip only **5 mm** on these) | emitter → GND rail, resistor → rail, rail-break bridges |
| **M** | 5 cm | **5** | 25 cm | up to ~14 rows | jumpers between parts on the same half, links across the centre gap |
| **L** | 8 cm | **2** | 16 cm | up to ~25 rows | rail-to-rail power, long links |
| | | **13** | **62 cm** | | |

**Cut order along your wire:** L L M M M M M S S S S S S (8+8+5+5+5+5+5+3.5×6 = 62).

Rule of thumb: **4 breadboard rows ≈ 1 cm.** Anything 1–2 rows long: use **snipped resistor/LED legs** instead of wire.

## How step 3 uses them

| Wire | Size | From → To |
|---|---|---|
| Power + | L | top + rail → bottom + rail |
| Power − | L | top − rail → bottom − rail |
| Rail break + | S | bottom + rail, across its mid-board break |
| Rail break − | snipped resistor leg | bottom − rail, across its mid-board break (bent into a flat staple) |
| Emitter | S | bottom row 12 → GND |
| Emitter | S | bottom row 22 → GND |
| Emitter | S | bottom row 32 → GND |
| Emitter | S | bottom row 42 → GND |
| Emitter | S | top row 52 (inverter) → GND |
| Clock gate | M | bottom row 26 → row 11 |
| Clock gate | M | bottom row 36 → row 21 |
| CLK̄ | M | top row 50 → bottom row 45 |
| Data | M + 10k | top row 10 → 10k → bottom row 31 (stretch the resistor's legs to cover part of the distance) |
| Data | M + 10k | top row 20 → 10k → bottom row 41 |
| Series pairs | resistor legs | bottom rows 28 → 30 and 38 → 40 |

**All 13 used: 2 L, 5 M, 6 S** (+ resistor-leg snips). Put the transistors whose emitters go to GND in **column b**, so the run to the rail is short.

## Toggle test (step 4)
It needs 2 more links (about M–L size). **Reuse the two wires that currently connect your D switch**. The toggle replaces the switch, so they're freed up.

## Future
- The whole computer needs **~6–8 m** and a 2nd breadboard. Before step 5, buy a **10 m+ spool of 22 AWG solid wire (2–3 colours)** and a **wire stripper** (~₹250 total).
- Cut new wire into the **same S / M / L sizes** (and maybe an XL 12 cm for links between boards). Keep each size in its own pile or box.
- When you take a module apart, the wires go back into their piles for the next one. Nothing is wasted.

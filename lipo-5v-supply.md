# 12 V LiPo → 5 V breadboard supply

Built from the parts you're likely to have: your **L298N board** (its built-in 5 V regulator does the real work), **BC547s**, **10k/1k resistors**, **LEDs**, **47 µF caps**. No power transistors needed.

Things you may need to buy for about ₹30 if they're not in your kit: **one 1N4007 diode**, **one 1 A fuse + holder** (or a 1 A glass fuse with an inline holder), and **a small on/off switch**.

---

## 1. Power path

```
LiPo +  ──[1 A FUSE]──[SWITCH]──|>|──┬──────────► L298N "12V" terminal
                                1N4007 │
                                 (VIN) │            L298N "5V" terminal ──┬──► breadboard +5 V rail
                                       │                                   │
                                       │                                47 µF (+ to 5 V)
                                       │                                   │
LiPo −  ───────────────────────────────┴──────────► L298N "GND" ──────────┴──► breadboard GND rail
```

- **Fuse first, right at the battery.** A short across a LiPo can push 50+ A and melt the breadboard. The fuse is the most important part of this circuit.
- **1N4007 (stripe towards the L298N).** If you plug the battery in backwards, the diode blocks it and nothing gets damaged. It costs about 0.7 V, which doesn't matter here.
  - No 1N4007? A 1N4148 also works if you stay under ~150 mA.
- **5V-EN jumper on the L298N stays ON.** That enables the onboard 78M05 regulator, and the "5V" terminal becomes an **output**.
- **47 µF across the 5 V rail** on the breadboard, + leg to 5 V. Also put a 0.1 µF cap next to each chip/logic block if you have them.
- **Limit: about 200 mA.** The regulator turns (12 − 5) V × current into heat. At 200 mA that's 1.4 W and it gets hot. Your BJT logic + LEDs will use far less than this.

## 2. Power-on LED + bleeder (5 V side)

```
+5 V ──[1k]──|>|── GND        (green LED: "5 V is on")
+5 V ──[1k]────── GND         (bleeder, needed for the warning circuit below)
```

## 3. "Charge soon" warning LED (2× BC547)

The red LED lights when the battery drops to about **11 V (≈3.65 V per cell)**. It compares the battery against the regulated 5 V rail, so you don't need a zener.

```
VIN ──[10k]──┬──[10k]──[1k]──[1k]── GND        divider (bottom = 12k from three resistors)
             │
             └───────── base Q1                 (this junction is TAP)

Q1 (BC547):  emitter → +5 V rail
             collector ──[10k]── VIN
             collector ──[10k]── base Q2

Q2 (BC547):  emitter → +5 V rail
             collector ──|<|──[1k]── VIN        (red LED, cathode towards Q2)
```

Simpler written as a netlist:

| Part | From | To |
|------|------|----|
| R1 10k | VIN | TAP |
| R2 10k + R3 1k + R4 1k in series | TAP | GND |
| Q1 base | TAP | |
| Q1 emitter | +5 V | |
| R5 10k | VIN | Q1 collector |
| R6 10k | Q1 collector | Q2 base |
| Q2 emitter | +5 V | |
| R7 1k | VIN | red LED anode |
| Red LED cathode | Q2 collector | |

**How it works**

- Battery healthy: TAP is above 5.65 V, so Q1 is on and pulls its collector down to ~5.1 V. Q2's base-emitter only sees ~0.1 V, so Q2 is off and the LED is off.
- Battery low: TAP falls below 5 V + 0.65 V, so Q1 switches off. R5 + R6 pull Q2's base up, Q2 turns on, and the red LED lights.
- Threshold: VIN ≈ 5.65 × 22/12 ≈ 10.4 V. Add the diode's 0.7 V and the battery reading is **≈ 11.1 V**. Resistor tolerance can move it by ±0.3 V.
  - Want it to trigger lower? Add another 1k to the bottom string (13k → ≈10.5 V battery).

**Rules for the LED**
- **Red LED on means unplug soon.** Under no circumstances run the pack below ~10 V (3.3 V/cell). Below 9 V (3.0 V/cell) it's permanently damaged and can swell.
- This only **warns** you. It doesn't cut off power, so turn the switch off when you're done. The divider draws about 0.5 mA all the time, which will slowly drain a pack left connected.

## 4. LiPo safety checklist

- Fuse at the battery, always. Insulate every bare joint on the + side.
- Charge only with a proper **LiPo balance charger** (like an IMAX B6), never with a plain adapter.
- Never leave it charging unattended. Charge it on a non-flammable surface.
- Puffed or swollen pack → stop using it. Don't puncture it.
- Disconnect the battery before changing any wiring.
- Get a multimeter (~₹300) soon. It's the only way to check the battery voltage and confirm the 5 V rail really reads 4.9–5.1 V before you connect your logic.

## First power-up

1. Build sections 1 + 2 with **nothing else on the breadboard**.
2. Switch on and check: green LED on, regulator only slightly warm.
3. Add section 3. With a charged pack (12.0–12.6 V) the red LED should be **off**.
4. Only then connect your BJT circuits to the 5 V rail.

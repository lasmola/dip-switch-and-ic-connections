# Countdown timer: wiring and parts

A 4-bit countdown timer (start value 1–10 set on DIP switches) built from 74LS-series logic,
matching the Digital simulator circuit:

- **GO** = Zero · NOT Pause
- **LD** = Load + GO (reloads the counter on the next clock edge)
- **Alert** = GO · NOT Load (LED and buzzer)
- Counter **en** = NOT Pause, **dir** = down

The board layout with every wire drawn is in [`countdown-breadboard.html`](countdown-breadboard.html).
Open it in a browser and pick a build step.

> This design has not been built and tested. Check every pin against your datasheets before powering up.

## Parts

### Integrated circuits

| Label | Part | Job |
|---|---|---|
| U1 | NE555 | 1 Hz clock |
| U2 | 74LS173 | 4-bit register (start value) |
| U3 | 74LS191 | 4-bit down counter |
| U4 | 74LS74 | Dual D flip-flop (reload on the clock edge) |
| U5 | 74LS04 | Hex NOT |
| U6 | 74LS08 | Quad AND |
| U8 | 74LS02 | Quad NOR (zero detect, LD) |
| U9 | CD4511BE | BCD to 7-segment decoder (ones digit) |
| U10 | 74LS157 | Quad 2-to-1 mux (ones digit) |

### Other parts

| Qty | Part |
|---|---|
| 1 | 4-position DIP switch (Sw0–Sw3) |
| 2 | Tactile pushbuttons (Load, Pause) |
| 2 | Common-cathode 7-segment displays, 10-pin |
| 1 | Red LED |
| 1 | 2N2222 NPN transistor |
| 1 | Diode (1N4148 or 1N4001) |
| 1 | 5 V active buzzer |
| 12 | 1 kΩ resistors |
| 1 | 68 kΩ resistor |
| 4 | 4.7 kΩ resistors |
| 10 | 330 Ω resistors |
| 1 | 10 µF electrolytic capacitor |
| 1 | 10 nF ceramic capacitor |
| 9 | 100 nF ceramic capacitors (one per chip) |
| 2 | Full-size breadboards (830 holes) |
| 1 | Regulated 5 V supply |

Not used: 74LS32, 74LS151, 74HC595.

## Power

| Chip | VCC (+5 V) | GND |
|---|---|---|
| U1 | 8 | 1 |
| U2, U3, U9, U10 | 16 | 8 |
| U4, U5, U6, U8 | 14 | 7 |

Put a 100 nF capacitor across VCC and GND beside every chip.

## Inputs

- **DIP switch:** one side of each switch to +5 V; the other side to its signal and 1 kΩ to GND.
  Sw0 → U2-14, Sw1 → U2-13, Sw2 → U2-12, Sw3 → U2-11.
- **Load button:** +5 V → button → signal, 1 kΩ from signal to GND. Signal → U5-3, U8-11.
- **Pause button:** same wiring. Signal → U3-4, U5-1.

Use diagonally opposite legs of each 4-leg button.

## U1 – 555 clock (1 Hz)

| Pin | Connect to |
|---|---|
| 1 | GND |
| 2 | Pin 6, and 10 µF to GND |
| 3 = CLK | U2-7, U3-14, U4-3, U5-5 |
| 4 | +5 V |
| 5 | 10 nF to GND |
| 6 | Pin 2, and 68 kΩ to pin 7 |
| 7 | 1 kΩ to +5 V |
| 8 | +5 V |

## U2 – 74LS173 register

| Pin | Connect to |
|---|---|
| 1, 2, 15 | GND |
| 3 | U3-15 |
| 4 | U3-1 |
| 5 | U3-10 |
| 6 | U3-9 |
| 7 | CLK |
| 9, 10 | NOT LOAD (U5-4) |
| 11 | Sw3 |
| 12 | Sw2 |
| 13 | Sw1 |
| 14 | Sw0 |

## U3 – 74LS191 counter

| Pin | Connect to |
|---|---|
| 1 | U2-4 |
| 2 = Q1 | U8-3, U6-12, U10-5 |
| 3 = Q0 | U8-2, U10-2 |
| 4 (CTEN̅) | Pause |
| 5 (D/U̅) | +5 V (count down) |
| 6 = Q2 | U8-5, U10-11 |
| 7 = Q3 | U8-6, U6-13, U10-14 |
| 9 | U2-6 |
| 10 | U2-5 |
| 11 (LOAD̅) | U8-13 |
| 12, 13 | not connected |
| 14 | CLK |
| 15 | U2-3 |

## U8 – 74LS02 NOR (outputs are pins 1, 4, 10, 13)

| Gate | Inputs | Output |
|---|---|---|
| NOR 1 | 2 = Q0, 3 = Q1 | 1 = X → U5-9 |
| NOR 2 | 5 = Q2, 6 = Q3 | 4 = Y → U5-11 |
| NOR 3 | 8 = X̅ (U5-8), 9 = Y̅ (U5-10) | 10 = ZERO → U6-1 |
| NOR 4 | 11 = Load, 12 = LP (U6-8) | 13 = LD̅ → U3-11 |

## U5 – 74LS04 NOT

| In → Out | Signal | Goes to |
|---|---|---|
| 1 ← Pause → 2 | NOT Pause | U6-2 |
| 3 ← Load → 4 | NOT LOAD | U2-9, U2-10, U6-5 |
| 5 ← CLK → 6 | NOT CLK | U4-11 |
| 9 ← X → 8 | X̅ | U8-8 |
| 11 ← Y → 10 | Y̅ | U8-9 |
| 13 ← TEN → 12 | TEN̅ | Tens segments a, d, e, f (via 1 kΩ each) |

## U6 – 74LS08 AND

| Gate | Inputs | Output |
|---|---|---|
| GO | 1 = ZERO, 2 = NOT Pause | 3 = GO → U4-2, U6-4 |
| Alert | 4 = GO, 5 = NOT LOAD | 6 = ALERT → 1 kΩ → 2N2222 base |
| Load pulse | 9 = QA (U4-5), 10 = QB̅ (U4-8) | 8 = LP → U8-12 |
| Tens detect | 12 = Q1, 13 = Q3 | 11 = TEN → U10-1, U5-13 |

## U4 – 74LS74 (reload on the clock edge)

| Pin | Connect to |
|---|---|
| 1, 4, 10, 13 | +5 V |
| 2 | GO (U6-3) |
| 3 | CLK |
| 5 = QA | U4-12, U6-9 |
| 8 = QB̅ | U6-10 |
| 11 | NOT CLK (U5-6) |
| 12 | QA (U4-5) |
| 6, 9 | not connected |

## U10 – 74LS157 ones mux

| Pin | Connect to |
|---|---|
| 1 (sel) | TEN |
| 2, 5, 11, 14 | Q0, Q1, Q2, Q3 |
| 3, 6, 10, 13, 15 | GND |
| 4 | U9-7 |
| 7 | U9-1 |
| 9 | U9-2 |
| 12 | U9-6 |

## U9 – CD4511 ones decoder

| Pin | Connect to |
|---|---|
| 7, 1, 2, 6 | From U10-4, 7, 9, 12, each with a 4.7 kΩ pull-up to +5 V |
| 3, 4 | +5 V |
| 5 | GND |
| 13, 12, 11, 10, 9, 15, 14 | Segments a, b, c, d, e, f, g through 330 Ω each |

Ones display common cathodes → GND.

## Tens display

| Display pin | Connect to |
|---|---|
| b, c | 330 Ω each to +5 V (always on) |
| a, d, e, f | 1 kΩ each to TEN̅ (U5-12) |
| g, dp | not connected |
| Common cathodes | GND |

## Alert

| Part | Connect to |
|---|---|
| 2N2222 base | 1 kΩ from ALERT (U6-6) |
| 2N2222 emitter | GND |
| 2N2222 collector | Buzzer − and LED cathode |
| Buzzer + | +5 V |
| Diode | Across the buzzer, stripe to +5 V |
| LED anode | 330 Ω to +5 V |

## Layout on two breadboards

```
Board 1 (top):    DIP switch | U2 173 | U3 191 | U10 157 | U9 4511 | tens | ones
Board 2 (bottom): buttons | U1 555 | U8 02 | U5 04 | U6 08 | U4 74 | LED, 2N2222, buzzer
```

All chips have the notch to the left. U8 sits under U3 because it takes all four counter outputs.

## Using it

1. Set a value from 1 to 10 on the switches.
2. Hold Load for about 2 seconds.
3. The display counts down; at 00 the LED and buzzer come on for one second, then it reloads.
4. Hold Pause to freeze the count.

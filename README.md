# Boost Converter (100 V to 120 V) in LTspice

## Problem
Design and verify an open-loop boost converter in CCM.

## Specs
Vin 100 V | Vo 120 V | D 1/6 | R 12 ohm | L 100 uH | C 69.4 uF | f 20 kHz

## Hand calculation
- Io = 10 A, I(L) avg = 12 A, ripple = 8.33 A
- Output ripple = 1.2 V (formula)
- L_crit = 34.7 uH, L = 100 uH > L_crit, so CCM

## Results (LTspice)
| Quantity | Calculated | Simulated |
|---|---|---|
| Vo | 120 V | ~120 V |
| I(L) average | 12 A | 11.977 A |
| I(L) RMS | 12.2 A | 12.202 A |
| Output ripple | 1.2 V | ~1.4 V |

![schematic](images/schematic.png)
![inductor current](images/il_current.png)

## How to run
Open boost_100V.asc in LTspice and press Run.

## What I learned
Formulas are approximate (ripple differs ~15%), startup overshoot is normal in open-loop.# boost-converter-ltspice
"Boost converter 100 V to 120 V, designed and verified in LTspice".

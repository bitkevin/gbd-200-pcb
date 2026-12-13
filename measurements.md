# Test pad measurements

[Pad map and board overview](README.md) · [One row per pad](pads.csv)

Measurements from one GBD-200-1, recorded on 12 December 2026. G1 is on the battery side. G2 and G3 are on the MCU side. The map uses the orientation shown in the [annotated photograph](images/pad_numbering.png).

## Electrical readings

Running voltages below were taken with the coin cell installed. Resistance and continuity checks used the unpowered board. Diode-mode columns identify which meter lead touched ground. A dash means no reading was recorded.

| Pad | Running voltage | Resistance to VCC | Black lead on GND | Red lead on GND | Reset through 1 kΩ to GND |
| --- | ---: | ---: | ---: | ---: | --- |
| F1–F4, each | 0 V | — | ~1.95 V | ~0.59 V | — |
| F5 | 3 V | ~10 kΩ | — | — | Yes |
| F6 | 3 V | ~10 MΩ | — | — | No |
| T1, T2, each | 3 V | ~10 kΩ | ~1.95 V | ~0.73 V | No |
| B6 | 0 V | — | — | — | — |

- **G1.** B6 had continuity to battery negative. None of the eleven pads showed direct continuity to VCC.
- **G2.** None of the six pads showed direct continuity to either ground or VCC.
- **G3 to G2.** T1–F5, T1–F6, T2–F5 and T2–F6 all tested open in continuity mode. Cross-face pairs between G1 and G2 remain untested.

The resistance values include every parallel path on the assembled PCB. The diode readings alone cannot establish the value of a series resistor. In particular, use B6 as the known ground reference. F1–F4 also sit at 0 V during operation.

## Signal identification

The Raspberry Pi Debug Probe D port used pin 1 (orange) for clock, pin 3 (yellow) for data and pin 2 (black) for common ground. A Nordic PPK2 supplied 3.3 V at the battery contacts with the cell removed. T1, T2 and F5 each measured 3.3 V at idle in this setup. [Raspberry Pi probe pinout](https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html)

Both clock/data orientations initially failed at 50 and 100 kHz with reset left alone. After a manual reset on F5, OpenOCD 0.12.0 repeatedly returned the following IDs at 100 kHz. The last recorded wiring was **clock on T1, data on T2**. The orientation comes from the wiring notes. The probe logs identify the responding ports.

| Observation | Value | Interpretation |
| --- | --- | --- |
| SW-DP DPIDR | `0x5BA02477` | Arm debug port responded |
| AP0 IDR | `0x74770001` | AHB access port for the system address space |
| AP1 IDR | `0x44770002` | APB access port for the dedicated debug registers |

The RE01 datasheet maps the ports in Figure 2.2. The MCU part number comes from the package marking. [RE01 datasheet, p. 48](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/7559/r01ds0363ej0100re011500kb.pdf#page=48) · [Chip photographs](components.md)

## Reset and sleep observations

One continuous AP1 session sampled `MCUSTAT` 1,000 times at an average interval of about 12.9 ms. F5 was initially held low. The operator received the release prompt about 2.58 s into the run. The actual release edge was not instrumented.

The log showed four values, `0x00`, `0x02`, `0x04` and `0x06`. The sleep and clock-stop flags changed while the authentication flag stayed clear in every sample. After the initial transitions, seven returns to `0x00` occurred at 6,052, 7,049, 8,055, 9,051, 10,046, 11,053 and 12,048 ms. Their mean spacing was **999.3 ms**. The next sample showing both sleep and clock stop came 117–132 ms after each return. Some of these intervals included brief sleep periods.

A separate read at flash address `0x00000000` failed. These observations leave the exact security configuration unresolved. SWD investigation stopped at this point. [RE01 status bits, p. 55](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/7559/r01ds0363ej0100re011500kb.pdf#page=55) · [Authentication cases, p. 60](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/7559/r01ds0363ej0100re011500kb.pdf#page=60)

## Whole-watch current

In a separate 10.00 s capture at **3.0 V**, the PPK2 sampled at 100 kS/s and reported **2.74 µA average**, **6.70 µA recorded peak** and **27.44 µC total charge**. The measurement covers the whole watch in that interval. The current trace and the SWD log had no shared time reference, so the source of the roughly once-per-second activity remains open.

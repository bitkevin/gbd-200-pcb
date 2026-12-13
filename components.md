# GBD-200 component identification

[Board overview and test pads](README.md) · [Bench measurements](measurements.md)

Use the [MCU-side overview](images/mcu-side.jpg) with the display connector at the top. The large square chip is the RE01. The part marked `5220K` is on its left, the Bluetooth chip is on its right, and the metal can marked `A614L` is directly below it. The [opposite orientation](images/components-rotated.jpg) makes the markings on the radio and nearby components easier to read.

## Main MCU

**Renesas R7F0E017D2DBN** is legible on the central package. The RE01 1500KB series datasheet lists an Arm Cortex-M0+ core, 1.5 MB of code flash, 256 KB of SRAM and a memory-in-pixel LCD controller (MLCD). The 156-ball WLBGA package measures about 4.47 × 4.27 mm with a 0.30 mm pitch. [RE01 datasheet, Tables 1.2, 1.3 and 1.7](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/7559/r01ds0363ej0100re011500kb.pdf)

[![RE01 top marking and surrounding components, including A614L below the MCU](images/re01.jpg)](images/re01.jpg)

| Signal | WLBGA ball | MCU port | PCB pad |
| --- | --- | --- | --- |
| SWCLK | A9 | P411 | T1 |
| SWDIO | C9 | P207 | T2 |
| RES# | B11 | Dedicated | F5 |
| MD | C10 | P201 | F6 is a hypothesis |

The ball names come from the datasheet. The PCB assignments come from functional measurements. The solder balls are hidden beneath the package, so the individual traces have not been checked end to end.

## Bluetooth Low Energy

The chip near the board edge reads **`531 / 549 / AE`**. Renesas application note AN-B-075, §3.1, identifies `531` as **DA14531**. The second line is a date code in YWW format (year ending in 5, week 49), and `AE` is the lot identifier. The package shape and visible edge contacts are consistent with the 24-pin FCGQFN version. Both package variants use the same part marking, so the full ordering suffix remains open. [Renesas marking guide, figures 4–5](https://www.renesas.com/en/document/apn/b-075-da14530531-hardware-guidelines#page=9)

[![DA14531 close-up rotated for upright reading of 531, 549 and AE](images/ble.jpg)](images/ble.jpg)

The DA14531 has its own Cortex-M0+ and 2.4 GHz transceiver. This accounts for a separate Bluetooth Low Energy device alongside the RE01. The interface between the two chips has yet to be traced. [DA14531 datasheet](https://www.renesas.com/en/document/dst/da14531-datasheet)

## Other markings

| Marking | Where to look | Identification |
| --- | --- | --- |
| [`5220K / R64X`](images/5220k.jpg) | MCU side, left of the RE01 | Unknown. The dot precedes the second line. |
| [`540B / 6021 / J`](images/540b.jpg) | Battery side, close to one end of the G1 pad array | Unknown. This small package has a dot near one corner. |
| [`A614L`](images/re01.jpg) | Metal can immediately right of T1 | Possible timing component. Frequency unverified. |
| [`P327`, `M02`, `YK`](images/re01.jpg) | Around the RE01 | Top marks only. Several small parts share a marking. |

Casio lists an accelerometer for this watch. Its location and part number remain open. [Casio specifications](https://www.casio.com/us/watches/gshock/product.GBD-200-1/)

## Display and flex

| Display connected to the board | Flex and connector |
| :---: | :---: |
| [![Display assembly above the MCU board](images/module.jpg)](images/module.jpg) | [![Close-up of the flex marked 65563 and 138](images/lcd-flex.jpg)](images/lcd-flex.jpg) |

The flex reads `65563 138`. Inspection of the glass yielded `0094AVA` and a small two-dimensional code recorded as `BNGFJS`. The connector appears to have 19 contacts. Its pitch and pin 1 orientation still need direct measurement.

The RE01 evaluation board manual lists a Kyocera **TN0104ANVAANN-GN00** as an optional parallel MIP panel on CN3. That panel has 19 contacts, a 0.30 mm pitch and a 176 × 176 pixel matrix. Those specifications describe the comparison panel only. The watch's display model, resolution and signal assignments remain unverified. [RE01 evaluation kit manual, §8.9](https://media.distrelec.com/Web/Downloads/_m/an/RTK70E015DS00000BE_eng_man.pdf#page=92) · [Kyocera mechanical drawing](https://www.y-ic.it/datasheet/90/TN0104ANVAANN-GN00.pdf#page=21)

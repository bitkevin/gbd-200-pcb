# Casio G-SHOCK GBD-200 PCB and test pads

On the GBD-200-1 examined here, **T1 is SWCLK, T2 is SWDIO, F5 is active-low reset, and B6 is ground**. The board carries a Renesas RE01 microcontroller and a separate DA14531 Bluetooth Low Energy SoC.

These findings come from one watch. The PCB is marked **3481** near the display flex. Casio's operating guide for this model is **3506**. Compare the pad pattern and nearby components with your board before using the labels. [Casio GBD-200-1](https://www.casio.com/us/watches/gshock/product.GBD-200-1/) · [Operation Guide 3506](https://www.casio.com/content/dam/casio/global/support/manuals/watches/pdf/35/3506/qw3506_EN.pdf)

[Electrical measurements](measurements.md) · [OpenOCD diagnostics](openocd/README.md) · [All 19 pads as CSV](pads.csv) · [Component photos and markings](components.md)

## Test pad map

On the **MCU side**, place the LCD connector at the top. Find the metal can marked `A614L` below the main chip. The two isolated pads to its left are T1 and T2. On the **battery side**, place the small downward-pointing triangle above the two rows of gold pads. B6 is the rightmost pad in the row of six.

[![Annotated GBD-200 PCB. Left, T1 and T2 beside A614L and F1 through F6 below. Right, B1 through B11 with B6 circled in green.](images/pad_numbering.png)](images/pad_numbering.png)

The labels are local to this project. The voltages printed on the map were measured with the watch running on its coin cell.

| Pad | Location in the map | Function | Evidence on this watch |
| --- | --- | --- | --- |
| **T1** | G3, upper pad | SWCLK | Repeated SWD responses with the probe clock on T1 and data on T2 |
| **T2** | G3, lower left | SWDIO | The same wiring returned the debug port ID and both access port IDs |
| **F5** | G2, lower left | RES# | Pulling F5 to ground through 1 kΩ reset the watch |
| **B6** | G1, upper right | GND | Continuity to battery negative with power removed |
| F6 | G2, lower right | Possible MD mode input | High at rest, about 10 MΩ to VCC. Function remains unverified |
| F1–F4 | G2, upper row, left to right | Unknown | All four measured 0 V while running. None showed direct continuity to ground |
| B1–B5, B7–B11 | G1, remaining ten pads | Unknown | No direct continuity to VCC. Connections to the opposite face remain unmeasured |

**PCB pad B11 and MCU ball B11 use different numbering systems.** The reset signal on MCU ball B11 corresponds to PCB pad **F5**. The function of PCB pad B11 remains open.

## Both faces of the PCB

| MCU side · connector at top | Battery side · flex at bottom |
| :---: | :---: |
| [![MCU side with the foam strip still fitted over part of G2](images/mcu-side.jpg)](images/mcu-side.jpg) | [![Battery side with the eleven-pad group at the top and 3481 at the bottom](images/battery-side.jpg)](images/battery-side.jpg) |

The foam strip below `A614L` obscures part of G2 in the whole-board photo. The annotated close-up shows the area with the foam removed. Open either photo for the full-resolution view.

## What the measurements establish

The watch returned SW-DP ID `0x5BA02477` after a manual reset. The debug status register remained readable across reset release and subsequent sleep cycles. A separate attempt to read the start of code flash failed. **Firmware access research is paused.** The exact protection configuration remains unknown. [Bench results](measurements.md)

The original MIP display connects through a flex marked `65563 138`. The photos show what appear to be 19 contacts. The panel model, pinout and protocol remain open questions. [Display and connector photos](components.md#display-and-flex)

## Comparing another board

The most useful additions would be a second board's markings, a continuity map between the two faces, or a documented identification of `5220K / R64X` or `540B / 6021 / J`. For a measurement, include the exact watch variant, an oriented photo, the supply voltage, the meter mode and the reference point.

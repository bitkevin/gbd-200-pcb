# OpenOCD diagnostics for the GBD-200

Use the first command to check the SWD connection and the second to observe the RE01 across a manual reset. Both use CMSIS-DAP at 100 kHz. OpenOCD initializes the debug interface. The scripts read identification and status registers only. They issue no CPU halt, authentication, flash programming or erase commands. **F5 resets the watch when you pull it low.**

## Bench setup

The measurements here used OpenOCD 0.12.0, a Raspberry Pi Debug Probe and one GBD-200-1. Compare your board with the [annotated pad map](../images/pad_numbering.png) before connecting anything.

| Debug Probe D port | Watch | Function |
| --- | --- | --- |
| Pin 1, orange | T1 | SWCLK |
| Pin 2, black | B6 | Ground |
| Pin 3, yellow | T2 | SWDIO |
| Separate manual lead | F5 | Active-low reset through 1 kΩ to ground |

On the test bench, a PPK2 supplied 3.3 V at the battery contacts with the coin cell removed. T1, T2 and F5 each measured 3.3 V at idle. Use one power source and check the logic levels on your own board. The probe's three-pin D port has no reset line. Leave F6 disconnected. [Probe pinout](https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html) · [Board measurements](../measurements.md)

Run the commands from the repository root. The OpenOCD installation needs the bundled `interface/cmsis-dap.cfg` file.

## 1. Check the debug port and access ports

Prepare the command in the terminal. Briefly pull F5 low through the resistor, release it, then immediately run the command. On this watch, attempts with the watch already running sometimes missed the connection window.

```sh
openocd -f openocd/read-ids.cfg
```

Compare the output with the values recorded on this sample. OpenOCD prints the DPIDR during initialization. The remaining lines come from [read-ids.cfg](read-ids.cfg).

```text
Info : SWD DPIDR 0x5ba02477
CTRL/STAT = 0xF0000040
AP0 IDR   = 0x74770001
AP1 IDR   = 0x44770002
```

The DPIDR identifies the Arm debug port. The high four bits of CTRL/STAT show the two power requests and their acknowledgements. Other bits can vary. AP0 connects to the system bus, and AP1 exposes the dedicated debug registers. Reading the AP IDs alone leaves firmware read access undetermined. [RE01 datasheet, Figure 2.2](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/7559/r01ds0363ej0100re011500kb.pdf#page=48)

## 2. Watch sleep and clock state across reset release

**Keep F5 low while starting this command.** Release F5 when the terminal prints `>>> RELEASE F5 NOW <<<`. The script continues sampling in the same connection and exits automatically.

```sh
openocd -f openocd/read-mcustat.cfg
```

The [sampling script](read-mcustat.cfg) reads AP1 register `MCUSTAT` at `0x80000400` 1,000 times. It prints every observed change and every 50th sample. The release prompt follows the first 200 samples. The timestamps measure elapsed time since sampling began. The prompt marks a request to the operator, so the physical release edge occurs later.

Selected lines from the original capture follow. The average interval was 12.9 ms including communication overhead.

```text
     0 ms  MCUSTAT=0x00000000 AUTH=0 SLEEP=0 STOPCLK=0
>>> RELEASE F5 NOW <<<
  2579 ms  MCUSTAT=0x00000000 AUTH=0 SLEEP=0 STOPCLK=0
  4980 ms  MCUSTAT=0x00000002 AUTH=0 SLEEP=1 STOPCLK=0
  5278 ms  MCUSTAT=0x00000006 AUTH=0 SLEEP=1 STOPCLK=1
  6052 ms  MCUSTAT=0x00000000 AUTH=0 SLEEP=0 STOPCLK=0
```

| Bit | Output | Meaning when set |
| --- | --- | --- |
| 0 | AUTH | Debug authentication succeeded |
| 1 | SLEEP | CPU reports sleep |
| 2 | STOPCLK | CPU clock supply is stopped |

AUTH resets to zero. On this sample it stayed clear after release, including during repeated wake periods. A separate flash read failed. The exact protection setting remains unknown. [Status register, p. 55](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/7559/r01ds0363ej0100re011500kb.pdf#page=55) · [Recorded sleep intervals](../measurements.md#reset-and-sleep-observations)

## Interpreting errors

- **`cannot read IDR`** means the probe failed to read the debug port ID. Check common ground, power, wire orientation and the timing of F5 release. A successful USB connection alone only identifies the probe.
- **`gdb services need one or more targets defined`** is expected on OpenOCD 0.12.0 for the ID check, which declares a DAP without a CPU target. Look for the DPIDR and both AP IDs.
- **`READ FAILED`** marks an unsuccessful status read. Treat that interval as missing data. The script reports identical repeated failures every 50 samples and prints the next successful read.

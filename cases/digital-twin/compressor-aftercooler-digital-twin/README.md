# Compressor aftercooler digital twin with an embedded plant log

**Category:** digital-twin
**Status:** community
**DWSIM version:** 10.4.0
**DWSIM edition:** Patreon Edition (Digital Twin, Operator Training)
**Language:** English
**Contributor:** Daniel Medeiros (built with the DWSIM automation API)

> **Requirement.** The twin belongs to the Digital Twin extension of DWSIM Patreon level 3, in the Classic
> edition and in the cross-platform edition on Windows, Linux and macOS, 10.4.0 or later. The course that goes
> with this case is at [dwsim.org/tutorials](https://dwsim.org/tutorials), section Digital Twin.

## Summary

The aftercooler and knock-out drum of the [compressor aftercooler OTS case](../../operator-training/compressor-aftercooler-ots)
with its Digital Twin already set up, and with two hours of plant data stored inside the simulation file. When
you open the case and start the twin, it replays the plant at 10 times real time and follows it. During the
replay it finds a loss of cooling duty that the plant's own screens don't show: the tracked parameter
**E-101 duty effectiveness** falls from 100 % to 70 % of nominal while the fault grows, and the outlet temperature
residual stays in the noise. You don't need an OPC UA server or a second DWSIM to run it.

## Process description

Compressed gas at 150 °C and 10 bar flows through **FV-101** (flow loop **FIC-101**, 5 400 kg/h) into the
aftercooler **E-101** and on to the knock-out drum **D-101** at 7 bar (**PIC-101**), with the condensate under
level control (**LIC-101**). **TIC-101** holds the gas outlet at 45 °C by setting the cooling duty of E-101 from
the transmitter **TT-101**. The [OTS case](../../operator-training/compressor-aftercooler-ots) describes the plant,
its alarms and interlocks in full; this case carries the same screens, interlocks and 3D site.

![The aftercooler plant](compressor-aftercooler-digital-twin.png)

## The plant log

The file stores `plant-log.csv` in its file storage (Classic: **File Explorer** of the flowsheet). It was
recorded from the same flowsheet run as an Operator Training "virtual plant", one row per 2 s step, from 08:05
to 10:00 of 2 November 2026 (3 451 rows, 83 columns, the points the OTS OPC UA server publishes):

| Time | What the plant did | What the plant's screens show |
|---|---|---|
| 08:05 to 08:10 | steady at 5 400 kg/h, outlet at 45 °C, cooling duty 475 kW | normal |
| 08:10 to 08:40 | hidden duty shortfall on E-101: the cooler delivers less and less of the duty TIC-101 asks for, down to 70 % at 08:40 | TIC-101 output climbs from 475 to 679 kW; the outlet stays at 45 °C |
| 09:00 | FIC-101 set point to 6 500 kg/h | the outlet settles at 46.4 °C, because TIC-101 leaves an offset |
| 09:30 | FIC-101 set point back to 5 400 kg/h | back to 45 °C |

TT-101 carries a measurement noise of 0.15 °C (standard deviation).

## The twin setup

The configuration is stored in the file (Digital Twin window, Tags and Parameters tabs):

| Item | Setting |
|---|---|
| Plant data | **CSV recording**, `embedded:plant-log.csv`, replay speed 10 (two hours in about 12 minutes) |
| Tag map | 31 tags from the automatic mapping: 18 measurements (flows, temperatures, drum level and pressure, transmitters, the cooling duty indicator QI-101) and 13 inputs (set points, outputs and modes of the four controllers, the XV-101 opening) |
| State correction | D-101 level, pressure and temperature, 30 s |
| Tracked parameter | **E-101 duty effectiveness**, input gain on TIC-101.OUT driven by E-101.OutletT, direction -1, nominal 1, range 0.3 to 1.3, time constant 300 s, quiet for 60 s |

## How to run it

1. Open the case and the **Digital Twin** window from the flowsheet's **Digital Twin** menu.
2. Press **Connect**. The log shows the recording's period, and **Start following** becomes available.
3. Press **Start following**. Watch the **Parameters** tab, the residuals in **Live values** and, if you like,
   the 3D window, where E-101 shows the effectiveness as a percentage of nominal.

When the recording ends, the log reads "The recording ended" and the model holds the plant's last values. To
replay it from the start, press **Disconnect**, **Connect** and **Start following**; **Reset to nominal** in the
Parameters tab starts the parameter over.

## Thermodynamics

- **Property package:** Peng-Robinson
- **Why this package:** light hydrocarbons at 3 to 10 bar with a condensing heavy end; a cubic equation of state
  handles the partial condensation and keeps the holdup flashes fast.

## Tuning and convergence notes

- The cooling duty of E-101 is positive (heat removed), and TIC-101 is reverse acting with an output from 0 to
  856 kW, as in the corrected [OTS case](../../operator-training/compressor-aftercooler-ots).
- The effectiveness moves only while E-101.OutletT and TIC-101.OUT have been steady for 60 s, so the gas rate
  steps at 09:00 and 09:30 don't teach it the wrong value.
- The model is the same flowsheet as the plant. The twin knows the controllers' outputs and the set points from
  the log, and it doesn't know the fault.

## Results

The case was opened in a fresh headless DWSIM and replayed to the end with the stored configuration; the
replay took 11.5 minutes on a desktop PC.

| Plant time | E-101 duty effectiveness |
|---|---|
| 08:11 | 0.997 |
| 08:16 | 0.940 |
| 08:26 | 0.838 |
| 08:36 | 0.737 |
| 08:41 | 0.701 |
| 08:46 to 10:00, across both gas rate steps | 0.700 |

The fault takes 30 % of the duty away over 30 minutes from 08:10, so the true effectiveness is 0.84 at 08:26
and 0.74 at 08:36. The twin follows it within 0.01 and settles on 0.700. During the first three minutes, while
the twin pulls the drum to the plant's state, the outlet temperature residual swings by up to 1.2 %. After that,
the RMS residuals over the replay, as a percentage of the plant value, are:

| Tags | RMS residual |
|---|---|
| D-101 level, LIT-101, LIC-101.PV | 0.006 % |
| D-101 pressure, PIT-101, PIC-101.PV | 0.007 to 0.008 % |
| FI-101, FI-103, FI-104, FIC-101.PV | 0.04 to 0.08 % |
| QI-101 (cooling duty) | 0.21 % |
| E-101.OutletT, TI-101, TI-103, TT-101, TIC-101.PV | 0.30 % (0.13 °C), the size of the TT-101 noise, which reaches the model through the TIC-101 output |

## Files

- `compressor-aftercooler-digital-twin.dwxmz` - the flowsheet with the twin configuration, the embedded plant
  log, the OTS screens, interlocks and scenarios, and the 3D site.
- `compressor-aftercooler-digital-twin.png` - the flowsheet.

## Confidentiality

Nothing to anonymise: a made-up plant with textbook numbers, and a plant log recorded from the model.

## References

- DWSIM tutorials, Digital Twin section, pages 3 (equipment health) and 4 (history and replay).
- [Compressor aftercooler and knock-out drum with a scenario pack](../../operator-training/compressor-aftercooler-ots), the plant this case is built on.

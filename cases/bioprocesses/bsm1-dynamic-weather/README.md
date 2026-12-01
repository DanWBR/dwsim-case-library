# BSM1 activated sludge plant in dynamic mode: the dry, rain and storm weather influents of the benchmark

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This is the BSM1 plant of the case bsm1-activated-sludge-plant in the dynamic mode of DWSIM, with the three influent files of the benchmark: two weeks of dry weather, a week of dry weather and a long rain, and a week of dry weather and two storms, one row every 15 minutes. A flowsheet script feeds the file of the current schedule before each integrator step. Over days 7 to 14 the dry and rain weather averages agree with the open-loop results of the BSM1 report within 0.5 %.

## Process description

**Influent:** The script BSM1 weather influent runs before each integrator step. It reads the row of the current time from the table of the current schedule and sets the flow of INF WATER and the COD fractions, TKN, ammonia and TSS of INF. A table in the same layout feeds any other influent.

**Bioreactor:** BIOREACTOR is the BSM1 plant in open loop: ASM1 in two anoxic and three aerated tanks with the internal recycle and the ten-layer Takacs clarifier, whose layers also carry the solubles in dynamic mode.

**Dynamics Manager:** The schedules Dry weather, Rain weather and Storm weather run 14 days in steps of 15 minutes from the stored state After 14 d of dry weather, as the BSM1 report does. The integrator records the effluent ammonia, nitrate, total nitrogen, TSS and COD and the influent flow. The file opens at the steady state of the average influent.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Steady effluent ammonia (mg N/L) | 1.7336 | BSM1 Appendix 4 |
| Steady effluent TSS (mg/L) | 12.499 | BSM1 Appendix 4 |
| Effluent ammonia after the 14 d set-up, against the validation run (mg N/L) | 1.3851 | the same run with the influent fed by the test harness |
| Effluent TSS after the 14 d set-up, against the validation run (mg/L) | 12.616 | the same run with the influent fed by the test harness |
| Largest deviation of the effluent ammonia over the first storm day from the validation run (mg N/L) | 0 | the same run with the influent fed by the test harness |
| Dry weather, days 7 to 14 | effluent ammonia (mg N/L): 4.7816 | BSM1 report, open loop, p. 44 |
| Dry weather, days 7 to 14 | effluent total nitrogen (mg N/L): 15.592 | BSM1 report, open loop, p. 44 |
| Dry weather, days 7 to 14 | effluent TSS (mg/L): 13.019 | BSM1 report, open loop, p. 44 |
| Dry weather, days 7 to 14 | effluent quality index (kg PU/d): 6704.4 | BSM1 report, open loop, p. 44 |
| Rain weather, days 7 to 14 | effluent ammonia (mg N/L): 5.0047 | BSM1 report, open loop, p. 46 |
| Rain weather, days 7 to 14 | effluent total nitrogen (mg N/L): 14.342 | BSM1 report, open loop, p. 46 |
| Rain weather, days 7 to 14 | effluent TSS (mg/L): 16.19 | BSM1 report, open loop, p. 46 |
| Rain weather, days 7 to 14 | effluent quality index (kg PU/d): 8953.2 | BSM1 report, open loop, p. 46 |

**Deviation:** Storm weather, days 7 to 14: effluent ammonia (mg N/L): 5.363 against 5.681. The independent Python BSM1 deviates from the report in the same way (see ../dynamic/README.md). Storm weather, days 7 to 14: effluent total nitrogen (mg N/L): 15.12 against 15.33. The independent Python BSM1 deviates from the report in the same way (see ../dynamic/README.md). Storm weather, days 7 to 14: effluent TSS (mg/L): 15.29 against 15.17. The independent Python BSM1 deviates from the report in the same way (see ../dynamic/README.md). Storm weather, days 7 to 14: effluent quality index (kg PU/d): 8032 against 8198. The independent Python BSM1 deviates from the report in the same way (see ../dynamic/README.md).

## Limitations

- A 14-day schedule takes about 20 minutes on a desktop computer, since the bioreactor solves 1345 TR-BDF2 steps.
- In storm weather the averages deviate from the report by up to 6 % (effluent ammonia), and an independent Python BSM1 with the same file deviates in the same way; the cause isn't identified.
- The plant runs in open loop; the BSM1 dissolved oxygen and nitrate controllers aren't included.

## Files

- `bsm1-dynamic-weather.dwxmz`: the flowsheet.
- `bsm1-dynamic-weather.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/G-plants`).

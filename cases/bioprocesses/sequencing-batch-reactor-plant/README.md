# Sequencing batch reactor plant: four reactors on a 4 h cycle of fill, react, settle and draw

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

Four sequencing batch reactors of 2500 m3 treat the BSM1 influent (18446 m3/d at 15 C) on a 4 h cycle. In steady state the block finds the periodic state of the cycle, and one staggered cycle in dynamic mode gives the same flow-weighted effluent ammonia, 0.615 mg N/L. The HRT (13.0 h) and the F/M (0.106 kg BOD5/(kg VSS d)) sit in the ranges of the US EPA for municipal SBRs.

## Process description

**SBR:** Each reactor fills with mixing (anoxic) for 60 min, reacts with aeration at 2 mg/L of DO for 120 min, settles for 30 min and draws for 30 min. The influent splits over the four reactors, the waste holds a sludge age of 15 d (25.5 m3 per cycle), and the outlets carry the averages over the cycle. In dynamic mode the reactors run their cycles staggered by one hour.

**Options:** An end condition can stop the aeration when the ammonium falls below a limit, and the block also models aerobic granular sludge with a plug-flow feed.

**THICKENER:** THICKENER thickens the waste sludge. Between the draws the waste stream doesn't carry any flow, and the thickener then leaves both outlets empty.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Effluent ammonia (mg N/L) | 0.61485 | phase D check |
| Effluent nitrate (mg N/L) | 10.358 | phase D check |
| Effluent TSS (mg/L) | 12.005 | phase D check |
| Waste volume per cycle (m3) | 25.549 | phase D check |
| MLSS at the end of the aerated phase (mg/L) | 3372.1 | phase D check |
| HRT (h) | 13.01 | municipal SBR, US EPA (1999) |
| F/M (kg BOD5/(kg VSS d)) | 0.1059 | small SBRs, US EPA (2000) |
| Effluent BOD5 (mg/L) | 2.079 | usual guarantee |
| Flow-weighted effluent ammonia over one cycle in dynamic mode (mg N/L) | 0.61485 | periodic state |

## Limitations

- The outlets carry the averages over the cycle, so a downstream block sees a steady flow; the swings of a real plant need an equalization tank or the dynamic mode.

## Files

- `sequencing-batch-reactor-plant.dwxmz`: the flowsheet.
- `sequencing-batch-reactor-plant.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/W2-G-plants`).

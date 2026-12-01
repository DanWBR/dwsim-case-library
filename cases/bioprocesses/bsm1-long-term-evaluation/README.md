# BSM1_LT: the long-term evaluation of BSM1 with the influent generator and the seasonal temperature

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This is the long-term version of the BSM1 benchmark (Rosen et al. 2004; Gernaey et al. 2014). The BSM1 plant with its default control strategy runs for 609 days of a phenomenological influent, and the Effluent Quality Monitor evaluates the last 364 days. The temperature of the influent series sets the temperature of the plant, so the kinetics of the bioreactor slow down in winter.

## Process description

**Influent:** In dynamic mode INF runs the BSM influent generator with the BSM1 loads: households and industry with their daily and weekly patterns, the holidays, the seasonal temperature (15 +- 5 C, 19.8 C on day 0), the rain and the infiltration.

**Bioreactor:** BIOREACTOR runs ASM1 in two anoxic and three aerated tanks with the Takacs clarifier, the DO loop on tank 5 and the nitrate loop on tank 2 (class A and B0 sensors).

**EQM:** The Effluent Quality Monitor evaluates days 245 to 609: the averages, EQ, the 95th percentiles and the time above the limits of 4 mg N/L of ammonia, 18 mg N/L of total nitrogen and 30 mg/L of TSS, with AE, PE, SP and OCI.

**Dynamic run:** The schedule runs 609 days in steps of 15 min. The steady state is the closed-loop steady state of BSM1 at the constant influent and 15 C.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Closed-loop steady state at 15 C | internal recycle (m3/d): 16486 | BSM1 Appendix 5 |
| The bioreactor follows the generator's temperature (C, July start) | 19.52 | BSM generator: 15 +- 5 C over the year, 19.8 C on day 0 |
| The daily swing of the temperature over the two days (C) | 1.055 | 0.5 C amplitude |
| Tank 5 DO, mean of the two days (mg/L) | 1.999 | set point 2 |
| The monitor counts the samples of the second day | 96 | internal check |

## Limitations

- The 609-day schedule takes several hours on a desktop computer; the check runs two days.
- The published BSM1_LT runs also carry sensor noise, sensor and actuator faults and time-varying parameters, which the case doesn't model.

## Files

- `bsm1-long-term-evaluation.dwxmz`: the flowsheet.
- `bsm1-long-term-evaluation.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/W2-G-plants`).

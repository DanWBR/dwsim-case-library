# BSM1 with the default control strategy: dissolved oxygen and nitrate loops, an online ammonia sensor and the effluent quality monitor

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This is the BSM1 plant of the IWA (Alex et al. 2008) with its default control strategy, 18446 m3/d of municipal wastewater at 15 C. Two PI loops inside the Activated Sludge Bioreactor hold the dissolved oxygen of tank 5 and the nitrate of tank 2. The steady state agrees with the closed-loop state of Appendix 5 of the BSM1 report within 0.1 %, and in dynamic mode the influent comes from the BSM influent generator, so the case doesn't need an influent file.

## Process description

**Influent:** INF (Wastewater Influent) writes the BSM1 fractions of the average influent in steady state. In dynamic mode it runs the BSM influent generator with the BSM1 loads and rain; change "Influent in dynamic mode" to a file to run the BSM1 dry, rain or storm weather files.

**Bioreactor:** BIOREACTOR runs ASM1 in two anoxic and three aerated tanks with the ten-layer Takacs clarifier. A PI loop holds 2 mg/L of DO in tank 5 by its KLa (class A sensor, 4 min aeration response), and a second PI loop holds 1 mg N/L of nitrate in tank 2 by the internal recycle (class B0 sensor). In steady state the loops give an internal recycle of 16486 m3/d and a KLa of 131.65 1/d in tank 5.

**AIT-NH4 and EQM:** An online ammonia sensor (class B0) reads the effluent, and the Effluent Quality Monitor evaluates the effluent over days 7 to 14 of a dynamic run: the averages, EQ, the 95th percentiles, the time above the limits of 4 mg N/L of ammonia, 18 mg N/L of total nitrogen and 30 mg/L of TSS, and AE, PE, SP and OCI.

**Dynamic run:** The schedule runs 14 days in steps of 15 min. Over one day of the generator the loops hold 2.00 mg/L of DO and 0.98 mg N/L of nitrate on average.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Internal recycle (m3/d) | 16486 | BSM1 Appendix 5 |
| Tank 5 ammonia (mg N/L) | 0.67193 | BSM1 Appendix 5 |
| Tank 5 nitrate (mg N/L) | 13.524 | BSM1 Appendix 5 |
| Tank 1 nitrate (mg N/L) | 3.5133 | BSM1 Appendix 5 |
| Tank 3 DO (mg/L) | 1.635 | BSM1 Appendix 5 |
| Tank 4 DO (mg/L) | 2.4745 | BSM1 Appendix 5 |
| Tank 5 KLa (1/d) | 131.65 | BSM1 Appendix 5 |
| Specific sludge age (d) | 9.139 | BSM1 Appendix 5 |
| The sensor reads the effluent ammonia in steady state (mg N/L) | 0.67205 | internal check |
| Tank 5 DO, mean of the day (mg/L) | 1.996 | set point 2 |
| Tank 2 nitrate, mean of the day (mg N/L) | 0.9825 | set point 1 |
| Effluent ammonia over the day (mg N/L) | 4.198 | BSM1 closed loop, dry weather 0.3 to 9 (Alex et al. 2008) |
| The monitor counts the samples of its window (h) | 12 | internal check |
| Monitor EQ of the window (kg PU/d) | 6985 | BSM1 6123 kg PU/d over days 7 to 14 |

## Limitations

- The 14-day schedule takes about 45 minutes on a desktop computer; the check runs one day, which takes about 3 minutes.
- The generator gives a phenomenological influent with the BSM1 loads, so the averages of a run differ from the BSM1 results for the dry, rain and storm weather files; load one of those files to compare against the report.

## Files

- `bsm1-closed-loop-control.dwxmz`: the flowsheet.
- `bsm1-closed-loop-control.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/W2-G-plants`).

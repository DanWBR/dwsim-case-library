# UASB and activated sludge sewage plant, 302 L/s, after the Brazilian plant of Saliba (2016)

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

A sewage plant that follows the Brazilian plant Saliba (2016) monitored: a UASB of 8.8 h, one aerated tank of 6.1 h at 1 mg/L of DO with the clarifier inside, and the waste activated sludge returned to the UASB. The COD, BOD5, TSS and ammonia of the effluent sit within the medians and standard deviations of the plant.

## Process description

**UASB:** UASB (empirical mode) removes about two thirds of the COD and recovers the biogas.

**Activated sludge:** AERATION TANK is an Activated Sludge Bioreactor with one aerated tank and the clarifier inside (25 m3/(m2 d)).

**Sludge:** R-SLUDGE returns the waste activated sludge to the UASB, where it thickens and digests.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| UASB effluent COD (mg/L) | 151.6 | Saliba 2016 median 158 +- 91 |
| Final effluent COD (mg/L) | 44.95 | Saliba 2016 median 33 +- 19 |
| Final effluent BOD5 (mg/L) | 2.134 | Saliba 2016 median 10 +- 9 |
| Final effluent TSS (mg/L) | 20.08 | Saliba 2016 median 14 +- 15 |
| Final effluent ammonia (mg N/L) | 3.071 | Saliba 2016 median 4.0 +- 8.9 |
| Aeration tank volatile solids (mg/L) | 2877 | Saliba 2016 MLVSS 3433 (MLSS 5017 with VSS/TSS 0.64; ASM1 doesn't carry the mineral solids) |
| Sludge age (d) | 16.02 | Saliba 2016 median 13.4, mean 16.4 +- 11.8 |

**Deviation:** final effluent total nitrogen (mg N/L): 31.25 against 20.2. Saliba (2016) measured part of its nitrogen removal as simultaneous nitrification and denitrification in the floc, which a completely mixed ASM1 tank at uniform DO doesn't reproduce; its own TN median also exceeds the sum of its ammonia, nitrate and organic N medians (14.3 mg N/L).

## Limitations

- A completely mixed tank at uniform DO doesn't denitrify inside the floc, so the plant removes less total nitrogen than the real one (see the deviation in the table).

## Files

- `uasb-activated-sludge-sewage-plant.dwxmz`: the flowsheet.
- `uasb-activated-sludge-sewage-plant.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/G-plants`).

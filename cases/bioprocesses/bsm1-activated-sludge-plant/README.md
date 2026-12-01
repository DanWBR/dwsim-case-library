# BSM1 activated sludge plant: the IWA Benchmark Simulation Model no. 1 at the dry-weather average influent

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This is the Benchmark Simulation Model no. 1 of the IWA (Alex et al. 2008), the reference activated sludge plant for nitrogen removal, at its dry-weather average influent of 18446 m3/d at 15 C. The Activated Sludge Bioreactor carries the five tanks and the ten-layer Takacs clarifier in one block. The effluent agrees with Appendix 4 of the BSM1 report within 0.2 %, and the file solves in about 1 s.

## Process description

**Influent:** INF (Wastewater Influent) writes the BSM1 fractions of the influent from its COD, TSS, TKN and ammonia.

**Bioreactor:** BIOREACTOR runs ASM1 with the BSM1 parameters in five tanks: two anoxic tanks of 1000 m3 and three tanks of 1333 m3 aerated at KLa 240, 240 and 84 1/d. The internal recycle (55338 m3/d) brings nitrate to the first tank. The clarifier (1500 m2, 4 m) returns 18446 m3/d of sludge and wastes 385 m3/d.

**Energy and emissions:** BLOWER POWER carries the blower and pumping power for the techno-economic analysis, and the block estimates its N2O and methane with the IPCC 2019 Tier 1 factors.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Effluent COD (mg/L) | 47.561 | BSM1 Appendix 4 |
| Effluent TSS (mg/L) | 12.499 | BSM1 Appendix 4 |
| Effluent ammonia (mg N/L) | 1.7336 | BSM1 Appendix 4 |
| Effluent nitrate (mg N/L) | 10.417 | BSM1 Appendix 4 |
| Effluent total nitrogen (mg N/L) | 14.048 | BSM1 Appendix 4 |
| Sludge age (d) | 9.1436 | BSM1 report |
| Aeration energy (kWh/d) | 3341.4 | BSM1 open loop |
| Pumping energy (kWh/d) | 388.17 | BSM1 formula |

## Limitations

- The plant runs at the constant average influent. The case bsm1-dynamic-weather runs it through the BSM1 dry, rain and storm weather influents.
- ASM1 doesn't carry phosphorus or the mineral solids.

## Files

- `bsm1-activated-sludge-plant.dwxmz`: the flowsheet.
- `bsm1-activated-sludge-plant.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/G-plants`).

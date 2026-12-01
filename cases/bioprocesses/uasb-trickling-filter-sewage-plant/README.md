# UASB and trickling filter sewage plant, 302 L/s: the Brazilian anaerobic and aerobic combination with the humus sludge returned

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

The most common sewage plant in Brazil: an upflow anaerobic sludge blanket reactor followed by a high-rate trickling filter. The raw sewage is the one Saliba (2016) measured at a Brazilian plant, and the filter humus returns to the UASB, as UFMG (2020) operated its plant. The effluent sits in the range of the UFMG operating phases.

## Process description

**UASB:** UASB (empirical mode, 8.8 h, 4.5 m) removes the COD by the Chernicharo correlations, checks the NBR 12209 limits and recovers the biogas. It reports the methane that leaves dissolved in the effluent and the methane lost.

**Trickling filter:** TRICKLING FILTER (NRC equation, stone media at 0.72 kg BOD5/(m3 d)) polishes the effluent, strips the dissolved methane and settles the humus.

**Sludge:** R-HUMUS returns the humus sludge to the UASB, so the plant has a single sludge outlet.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| UASB effluent COD (mg/L) | 159.3 | Saliba 2016 median 158 +- 91, UFMG 2020 202 to 306 |
| UASB effluent TSS (mg/L) | 83.4 | Saliba 2016 59 +- 48, UFMG 2020 87 to 91 |
| Final effluent COD (mg/L) | 67.86 | UFMG 2020 phases 63 to 88, Bressani-Ribeiro 2015 105 |
| Final effluent TSS (mg/L) | 25 | UFMG 2020 phases 20 to 29 |
| Filter BOD load (kg BOD5/(m3 d)) | 0.7431 | Brazilian high-rate filters 0.5 to 1.0 |

## Limitations

- The UASB uses empirical correlations for sewage; its kinetic mode (ADM1) needs a calibration for sewage.
- The filter nitrifies little at this high organic load.

## Files

- `uasb-trickling-filter-sewage-plant.dwxmz`: the flowsheet.
- `uasb-trickling-filter-sewage-plant.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/G-plants`).

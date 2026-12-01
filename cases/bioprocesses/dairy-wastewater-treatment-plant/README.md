# Dairy wastewater treatment plant: equalization, neutralization, coagulation, DAF and activated sludge with nutrient removal

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

A dairy that receives 600 t/d of milk and keeps the whey out: 900 m3/d with 3000 mg/L of COD through equalization, neutralization, coagulation and flotation, and an activated sludge plant with ASM2d. The effluent meets the BAT-AELs of the FDM BREF for dairies.

## Process description

**Pretreatment:** EQ TANK holds 12 h, NEUTRALIZATION brings the pH from 5.5 to 7 with NaOH, FECL3 adds 150 mg/L of ferric chloride and the DAF removes the fat and the solids.

**Biology:** BIOREACTOR runs ASM2d in an anoxic tank and two aerated tanks with a nitrate recycle of 4 Q and the clarifier inside.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| DAF COD removal (%) | 20.66 | FDM BREF 15 to 65 % with coagulant |
| Treated effluent COD (mg/L) | 73.29 | FDM BAT-AEL for dairies 25 to 125 |
| Treated effluent TSS (mg/L) | 12.34 | FDM BAT-AEL 4 to 50 |
| Treated effluent total nitrogen (mg N/L) | 3.604 | FDM BAT-AEL 2 to 20 |
| Treated effluent total phosphorus (mg P/L) | 0.6763 | FDM BAT-AEL for dairies 0.2 to 4 |
| Treated effluent BOD5 (mg/L) | 1.412 | IFC dairy 50 |
| Neutralized pH | 7 | target 7 |

## Limitations

- The fat is part of the slowly biodegradable COD; the model doesn't carry it as a separate phase.

## Files

- `dairy-wastewater-treatment-plant.dwxmz`: the flowsheet.
- `dairy-wastewater-treatment-plant.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/G-plants`).

# Orange juice effluent treatment plant: equalization, neutralization, UASB with biogas and activated sludge with nitrogen removal

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

The effluent of an orange juice plant that processes 100 t/h of fruit with water recirculation: 2400 m3/d with 6000 mg/L of COD through equalization, neutralization, a UASB at 12 kg COD/(m3 d) and an activated sludge plant with nitrogen removal. The chain removes about 99 % of the COD, and the effluent meets the BAT-AELs of the FDM BREF for fruit and vegetable processing.

## Process description

**Pretreatment:** EQ TANK holds 12 h and NEUTRALIZATION brings the pH from 5 to 7 with NaOH.

**UASB:** UASB (empirical mode with a set removal of 80 %, as the CWW BREF gives for UASB reactors on 5 to 15 g/L) recovers the biogas.

**Biology:** BIOREACTOR has an anoxic tank, two aerated tanks, a nitrate recycle of 4 Q and the clarifier inside.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| UASB organic load (kg COD/(m3 d)) | 12 | CWW BREF UASB 4 to 12 |
| UASB COD removal (%) | 80.01 | CWW BREF UASB 75 to 85 % |
| Treated effluent COD (mg/L) | 62.59 | FDM BAT-AEL for fruit and vegetables 25 to 120 (abatement of 95 % or more) |
| Treated effluent TSS (mg/L) | 12.06 | FDM BAT-AEL 4 to 50 |
| Treated effluent total nitrogen (mg N/L) | 14.94 | FDM BAT-AEL 2 to 20 |
| Overall COD removal (%) | 98.96 | CWW: anaerobic plus aerobic chains remove 95 to 97 % |

## Limitations

- The d-limonene is recovered upstream; above about 50 mg/L it inhibits the biology, which the model doesn't represent.
- The neutralization counts the carbonate system; the organic acids of the fruit, which the model carries as COD, add to the real NaOH demand.

## Files

- `orange-juice-effluent-treatment-plant.dwxmz`: the flowsheet.
- `orange-juice-effluent-treatment-plant.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/G-plants`).

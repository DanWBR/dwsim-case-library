# Kraft mill effluent treatment plant: primary clarifier and low-loaded activated sludge for a 1500 ADt/d eucalyptus mill

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

The combined effluent of a 1500 ADt/d bleached eucalyptus kraft mill at 30 m3/ADt and 25 kg COD/ADt, cooled to 37 C, through a primary clarifier and a low-loaded activated sludge plant. The effluent loads sit within the BAT-AELs of the PP BREF.

## Process description

**Primary:** PRIMARY (12000 m3) removes the fibre and the settleable solids.

**Activated sludge:** AERATION BASIN has two aerated tanks of 14300 m3 (about 15 h) at 2 mg/L of DO with the clarifier inside, at an F/M near 0.14 kg BOD5/(kg VSS d).

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Treated effluent COD (kg/ADt) | 8.052 | PP BREF BAT-AEL 7 to 20 for bleached kraft |
| Treated effluent TSS (kg/ADt) | 0.5117 | PP BREF BAT-AEL 0.3 to 1.5 |
| Treated effluent total nitrogen (kg/ADt) | 0.2358 | PP BREF BAT-AEL 0.05 to 0.25 |
| COD removal of the activated sludge (%) | 55.79 | PP Table 3.10 50 to 70 %, good mills about 70 % |
| BOD5 removal of the activated sludge (%) | 98.99 | PP Table 3.10 85 to 98 % |
| F/M (kg BOD5/(kg VSS d)) | 0.1434 | low loaded, below 0.15 kg BOD/(kg MLSS d) |
| Hydraulic retention time (h) | 15.36 | PP p. 282: 14 h to 2 d |

## Limitations

- Urea is dosed at BOD:N = 100:5, the maximum demand of the PP BREF, because ASM1 doesn't slow the heterotrophs when ammonium runs short.
- The effluent BOD5 counts only the biodegradable fractions, so it comes out lower than the 25 mg/L that the BREF expects from the slow lignin derivatives.
- The cooling of the raw effluent and the phosphorus aren't modelled.

## Files

- `kraft-mill-effluent-treatment-plant.dwxmz`: the flowsheet.
- `kraft-mill-effluent-treatment-plant.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/G-plants`).

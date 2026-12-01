# BSM2 plant-wide wastewater treatment: primary clarifier, activated sludge, thickener, anaerobic digester (ADM1) and dewatering

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This is the Benchmark Simulation Model no. 2 of the IWA (Jeppsson et al. 2007) at its constant influent, built from the Lund reference code: the water line, the sludge line with the anaerobic digester and the return of the thickener overflow and the reject water. The effluent agrees with the Lund Matlab model after 200 days within 0.3 %, and the file solves in about 4 s.

## Process description

**Water line:** PRIMARY (Otterpohl and Freund clarifier, 900 m3) removes about half of the solids. BIOREACTOR runs ASM1 in two anoxic and three aerated tanks (12000 m3) with external carbon and the Takacs clarifier inside.

**Sludge line:** THICKENER (ideal, 7 % solids) and the primary sludge feed DIGESTER (3400 m3 at 35 C), which runs ADM1 through the BSM2 ASM/ADM interfaces and makes the biogas. DEWATERING makes a cake of 28 % solids.

**Recycles:** R-OVERFLOW and R-REJECT return the thickener overflow and the reject water to the head of the plant.

**Energy:** BLOWER POWER and DIGESTER HEATING carry the electricity and the heat for the techno-economic analysis.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Effluent flow (m3/d) | 20640 | Lund Matlab 200 d |
| Effluent ammonia (mg N/L) | 0.15855 | Lund Matlab 200 d |
| Effluent nitrate (mg N/L) | 9.2003 | Lund Matlab 200 d |
| Effluent TSS (mg/L) | 14.329 | Lund Matlab 200 d |
| Effluent COD (mg/L) | 47.845 | Lund Matlab 200 d |
| Digester pH | 7.264 | adm1init_bsm2.m |
| Digester feed (m3/d) | 178.49 | adm1init_bsm2.m |
| Methane in the biogas (%) | 65.61 | typical sewage sludge digester gas |

## Limitations

- The plant runs at the constant influent; the BSM2 dynamic influent file isn't included.
- The thickener and the dewatering are ideal separators, as in BSM2.

## Files

- `bsm2-plant-wide-wastewater-treatment.dwxmz`: the flowsheet.
- `bsm2-plant-wide-wastewater-treatment.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/G-plants`).

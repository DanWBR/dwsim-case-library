# BNR plant with chemical phosphorus, tertiary filtration and UV for water reuse

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

A municipal plant that removes nitrogen and phosphorus and makes water for reuse, fed with the typical primary effluent of the IWA ASM2d report (STR 9): ferric chloride before an A2O activated sludge plant with ASM2d, a sand filter and UV disinfection. The reuse water holds less than 1 mg P/L and less than 1000 coliforms per 100 mL.

## Process description

**Chemical phosphorus:** FECL3 (Chemical Dosing) adds ferric chloride at 2 mol Fe per mol of phosphate; the iron that doesn't precipitate at once goes on binding phosphate in the tanks.

**A2O bioreactor:** A2O BIOREACTOR runs ASM2d in two anaerobic, two anoxic and three aerated tanks, with the nitrate recycle to the first anoxic tank and the Takacs clarifier inside.

**Polishing:** SAND FILTER brings the TSS to 5 mg/L and returns 3 % of the flow as backwash water, and UV gives 40 mJ/cm2.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Clarified effluent ammonia (mg N/L) | 0.5713 | nitrifying plant |
| Clarified effluent total nitrogen (mg N/L) | 4.622 | EU UWWTD 15 mg N/L (10 000 to 100 000 PE) |
| Reuse water total phosphorus (mg P/L) | 0.7423 | EU UWWTD 1 to 2 mg P/L |
| Reuse water TSS (mg/L) | 5 | US EPA 2010, below 5 mg/L for a well-run filter |
| Reuse water coliforms (per 100 mL) | 2.995 | WHO agricultural reuse 1000 per 100 mL |
| Sludge age (d) | 13.91 | nitrifying BNR plant at 20 C |

## Limitations

- Enter the specific energy of the UV supplier in the UV block to count the lamp power.
- The return sludge brings nitrate into the anaerobic tanks, as in a real A2O plant, so the biological phosphorus removal is partial and the iron does the rest.

## Files

- `bnr-plant-chemical-phosphorus-uv.dwxmz`: the flowsheet.
- `bnr-plant-chemical-phosphorus-uv.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/G-plants`).

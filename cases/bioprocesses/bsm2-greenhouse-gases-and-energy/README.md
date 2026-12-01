# BSM2 with greenhouse gases and energy recovery: the NDHA nitrous oxide model and the biogas in a CHP engine and a boiler

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This is the BSM2 plant (Jeppsson et al. 2007) at its constant influent of 20648 m3/d with the two additions of the greenhouse gas benchmark BSM2G (Flores-Alsina et al. 2011, 2014): a nitrous oxide model in the water line and the use of the digester gas. The model emits 7.2 % of the influent nitrogen as N2O. The CHP engine makes 249 kW of electricity at 40.8 % and 273 kW of heat, which covers the 173 kW the digester needs, so the boiler stays off, and the electricity covers 116 % of the blower and pumping power.

## Process description

**Bioreactor:** BIOREACTOR runs ASM2d with the NDHA model (two-step nitrification and four-step denitrification with NO and N2O), open-loop aeration as in BSM2 and external carbon (CARB) in the first tank. N2O and NO are stripped with the air. The influent carries 5 g P/m3 of phosphate, because ASM2d tracks phosphorus.

**Sludge line:** As in BSM2: PRIMARY, THICKENER, a mesophilic DIGESTER of 3400 m3 (ADM1) and DEWATERING, with the thickener overflow and the reject water returned to the head of the plant.

**Gas line:** GAS HOLDER (1500 m3) sends the gas to CHP, one engine of 610 kW of gas as in bsm2-python. BOILER burns the gas the CHP doesn't take, up to the heat the digester still needs, and the two flares burn the rest.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Bioreactor N in = effluent + waste + N2 + N2O + NO (kg N/d) | 975.14 | internal check |
| N2O emission factor of the model (% of the influent N) | 7.219 | NDHA defaults: 5 to 8 % in BSM1; plants 0.01 to 5 % |
| Effluent ammonia (mg N/L) | 0.1548 | BSM2 limit |
| Effluent total nitrogen (mg N/L) | 8.86 | BSM2 limit |
| Effluent COD (mg/L) | 46.13 | BSM2 limit |
| Digester pH | 7.236 | BSM2 with ASM1 7.263 (case bsm2-plant-wide-wastewater-treatment) |
| The digester keeps the nitrogen of an ASM2d feed (kg N/d) | 324.64 | organic N from the fixed contents, ammonium out |
| Methane in the biogas (%) | 65.52 | sewage sludge digester gas |
| CHP electrical efficiency | 0.408 | bsm2-python load curve, 37.3 to 40.8 % |
| CHP thermal efficiency | 0.448 | bsm2-python load curve, 44.8 to 49.4 % |
| The boiler delivers the digester heat that the CHP heat doesn't cover (kW) | 0 | 173 kW needed, 273 kW from the CHP |

## Limitations

- The NDHA defaults come from one calibration and sit at the high end of plant measurements; the IPCC 2019 Tier 1 factor gives about a fifth of the modelled N2O. Calibrate the model against plant data before using the emission.
- The plant runs at the constant influent of BSM2 in steady state; the BSM2G evaluation over a dynamic year isn't part of the case.
- The gas holder stores 58 % of the daily gas, above the 30 to 50 % that Probiogas (2015) asks for, and the block notes it.

## Files

- `bsm2-greenhouse-gases-and-energy.dwxmz`: the flowsheet.
- `bsm2-greenhouse-gases-and-energy.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/W2-G-plants`).

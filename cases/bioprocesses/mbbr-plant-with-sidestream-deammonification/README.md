# MBBR plant with sidestream deammonification: a moving bed biofilm reactor and partial nitritation/anammox of the reject water

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

A municipal plant for the BSM2 influent (20648 m3/d at 14.9 C) with a moving bed biofilm reactor in the water line and a partial nitritation/anammox reactor for the reject water of the sludge line. The reject water carries 32 % of the influent nitrogen, and the deammonification removes 76 % of it with 2.0 kg O2 per kg N. The effluent then holds 11.5 mg N/L of total nitrogen against 22.9 mg N/L without the deammonification, and the MBBR blowers save 57 kW.

## Process description

**MBBR:** Four stages with carriers at 50 % fill (500 m2/m3): two anoxic stages of 1500 m3 and two aerated stages of 2000 m3 at 4 mg/L of DO, with an internal recycle of three times the influent to the first stage and the BSM2 dose of external carbon (2 m3/d at 400 kg COD/m3). The biofilms are solved in one dimension (ASM1). SECONDARY separates the solids the carriers release, 206 mg TSS/L (Odegaard: 150 to 250).

**Sludge line:** As in BSM2: THICKENER thickens the secondary sludge, which joins the primary sludge in DIGESTER (ADM1, 3400 m3, 35 C), and DEWATERING sends the reject water to the deammonification.

**DEAMMONIFICATION:** A one-stage partial nitritation/anammox reactor of 717 m3 at 0.5 kg N/(m3 d) with the Lotti (2014) stoichiometry converts 86 % of the ammonium, which the alkalinity of the reject water allows, before the treated reject water returns to the head of the plant.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Deammonification nitrogen balance residual (kg N/d) | 0.99912 | internal check |
| Deammonification TN removal (%) | 75.91 | one-stage plants 80 to 90 % (Lackner et al. 2014) |
| Reject water N over the influent N (%) | 31.83 | BSM2 (case bsm2-plant-wide-wastewater-treatment) 21.8 %; the MBBR sludge carries more biomass N to the digester; 15 to 25 % in plants (Lackner et al. 2014) |
| Solids released by the MBBR (mg TSS/L) | 206.1 | 150 to 250 mg SS/L (Odegaard 2014) |
| Effluent ammonia (mg N/L) | 0.3414 | BSM2 limit |
| Effluent total nitrogen (mg N/L) | 11.47 | BSM2 limit |
| Effluent TSS (mg/L) | 7.07 | BSM2 limit |
| Digester pH | 7.346 | BSM2 7.263 |
| Methane in the biogas (%) | 65.56 | sewage sludge digester gas |
| The deammonification lowers the effluent total nitrogen (mg N/L) | 11.41 | 22.88 without, 11.47 with |
| And the blower power of the MBBR (kW) | 57.53 | 224 without, 167 with |

## Limitations

- The reject water carries more nitrogen than the 15 to 25 % of plants (Lackner et al. 2014), because the MBBR sludge carries more biomass N to the digester than activated sludge does.

## Files

- `mbbr-plant-with-sidestream-deammonification.dwxmz`: the flowsheet.
- `mbbr-plant-with-sidestream-deammonification.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/W2-G-plants`).

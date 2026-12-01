# Corn-only dry-grind ethanol plant, 143 t/h of corn: liquefaction, SSF, distillation and molecular sieve, high-protein DDG, fibre product and corn oil

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (Sugar Solutions property package, Starch Liquefaction, SSF Fermenter, DDG Rotary Drum Dryer)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement:** The Sugar Solutions (S-UNIFAC) property package and the three corn ethanol blocks belong to DWSIM Patreon. The file opens anywhere, but it only solves where they are licensed.

## Summary

A Brazilian corn-only ("full") dry-grind plant that grinds 143 t/h of corn (1.2 Mt per year over 350 days) and burns eucalyptus chips. The starch is liquefied to DE 15, fermented with simultaneous saccharification to a beer at 18.6 % v/v of the liquid, and distilled and dehydrated to 48.6 t/h of anhydrous ethanol at 99.6 %, which is 429 L per t of corn. The stillage line makes the two co-products of the new Brazilian plants, a high-protein DDG at 42.9 % crude protein and a fibre product with the syrup, and it takes 12.1 kg of corn oil per t of corn. The yields, the stillage, the co-products, the energy and the biomass fall inside the ranges of the Brazilian and US benchmarks (see Results). The file solves in about 70 s.

## Process description

**Slurry and liquefaction:** SLURRY-TANK mixes the corn (14 % moisture; 72 % starch, 9.5 % protein, 4 % oil, 11 % fibre, 1.5 % ash and 2 % sugars on a dry basis) with 178.5 t/h of cook water and 78.0 t/h of backset to a mash at 32 % solids. LIQUEFACTION, a Starch Liquefaction block, heats the mash with jet steam and liquefies the starch to DE 15 at 85 C. The block splits the starch into glucose, maltose, maltotriose and dextrins by random scission, and it counts the heat of hydrolysis.

**Fermentation:** MASH-COOLER takes the liquefact to 32 C, and FERMENTATION, an SSF Fermenter, ferments it in 60 h batches. The block integrates the glucoamylase hydrolysis and the yeast with ethanol inhibition, with the kinetics fitted to Kumar and Singh (2016), and it makes glycerol, lactic and succinic acids as by-products. Its notes give the sugars and the ethanol every 12 h of the batch. CO2-SCRUBBER returns the ethanol and water of the vent to the beer.

**Beer column:** BEER-PUMP and BEER-HEATER take the beer to 88 C. BEER-COLUMN, 16 stages without condenser or reboiler, strips it with 61.0 t/h of live steam at 2.5 bar. DWSIM columns don't carry solids, so SOLIDS-BYPASS takes the non-volatile solids around the column, and SOLIDS-HEATER brings them to the bottoms temperature before STILLAGE-MIX joins them to the bottoms as the whole stillage.

**Rectifier and molecular sieve:** PHLEGM-CONDENSER condenses the phlegm at 80 C, PHLEGM-DEGASSER vents the CO2, and PHLEGM-PUMP and PHLEGM-HEATER take it to the rectifier at 85 C. RECTIFIER has 40 stages with the feed on stage 28, a reflux ratio of 3 and a bottoms flow that leaves 0.05 % of the ethanol in the rectifier water. SIEVE-SUPERHEATER vaporizes the hydrated ethanol (92.8 %) at 120 C, and MOLECULAR-SIEVE, a Zeolite Adsorber in pressure swing mode, dehydrates it to 99.6 % on 3A zeolite, with the water isotherm of Simo et al. (2009); 3A doesn't take ethanol. The build script sizes the beds for the hydrated vapour: 29.9 t of 3A per 10 min cycle, in two beds of 4.5 m by 3.7 m, regenerated at 0.2 bar. The purge takes 15 % of the product with the regeneration, which REGEN-CONDENSER condenses at 35 C under the vacuum; REGEN-PUMP and REGEN-HEATER return it to the rectifier at 1.3 bar and 80 C.

**Stillage:** FIBRE-SCREENS take the fibre out of the whole stillage. DECANTER splits the rest into the protein cake at 35 % solids and the thin stillage, with 48 % of the solids and 53 % of the oil in the thin stillage (Wang et al. 2008). BACKSET-SPLIT sends 30 % of the thin stillage back to the slurry, EVAPORATOR concentrates the rest to syrup at 35 % solids, SYRUP-FLASH separates the vapour, and OIL-CENTRIFUGE takes the corn oil out of the syrup.

**Dryers:** DDG-DRYER, a DDG Rotary Drum Dryer, dries the protein cake to the high-protein DDG at 8.4 % moisture. FIBRE-MIX joins the fibre and the syrup, and FIBRE-DRYER dries them to the fibre product at 37.3 % moisture. A furnace flue gas at 450 C dries both, and each dryer sets its gas flow from its exhaust temperature.

![The flowsheet, as DWSIM draws it](corn-ethanol-dry-grind-plant.png)

## Feed and operating conditions

| Item | Value | Unit | Notes |
|---|---|---|---|
| Corn | 143 | t/h | 25 C, 14 % moisture |
| Corn composition (dry basis) | starch 72, protein 9.5, oil 4.0, fibre 11.0, ash 1.5, glucose 2.0 | % | fibre as cellulose and xylan; oil as triolein and trilinolein |
| Mash solids | 32 | % | cook water at 60 C |
| Backset | 30 | % | of the thin stillage |
| Liquefaction | DE 15 at 85 | C | DE of the starch hydrolysate |
| Fermentation | 60 h batch at 32 | C | pitch of 1 g/L of yeast |
| Beer heater | 88 | C | |
| Beer column | 16 stages | | live steam at 2.5 bar, saturated |
| Rectifier | 40 stages, feed on stage 28 | | reflux ratio 3 |
| Molecular sieve | 99.6 | % by mass | 3A, 29.9 t per 10 min cycle, regeneration at 0.2 bar with 15 % of the ethanol |
| Fibre cake / decanter cake | 35 / 35 | % solids | |
| Syrup | 35 | % solids | |
| Corn oil | 12.1 | kg per t of corn | |
| DDG / fibre product moisture | 8.4 / 37.3 | % | |
| Dryer gas | 450 | C | flue gas of the furnace |

## Thermodynamics

- **Property package:** Sugar Solutions (S-UNIFAC), DWSIM Patreon, for every stream and block.
- **Why this package:** it covers the whole plant with one model. The sugars follow S-UNIFAC, and maltose, maltotriose and the dextrins have a water activity fitted to maltose data; water, ethanol and the other volatile compounds follow NRTL with the ethanol-water pairs of the distillation. The starch, protein, ash, fibre and yeast are solids. The package also writes the Corn Stream Analysis properties ("Corn: ...") on every stream that has corn compounds: total and dissolved solids, starch, DE, ethanol in g/L and % v/v, oil and crude protein on a wet and a dry basis.
- **Compounds:** water, ethanol, glucose, maltose, glycerol, carbon dioxide, triolein, trilinolein, L-lactic acid, nitrogen and oxygen from the DWSIM databases; corn starch, corn protein, corn ash, corn dextrins (DP10), maltotriose (DP3), succinic acid, cellulose, xylan and the yeast biomass come with DWSIM as JSON compounds.

## Tuning and convergence notes

- **The sieve regeneration is held as a feed:** SIEVE-REGENERATION enters the rectifier as a feed at the value that the build script converged; it isn't a recycle. The rectifier has a bottoms flow specification, and if DWSIM iterates the regeneration loop with it, the water that the regeneration brings back goes to the distillate and the loop drifts to wet hydrated ethanol. If you change the plant, copy the flow and composition of SIEVE-REGEN-CONDENSED into SIEVE-REGENERATION and solve again, two or three times.
- **The backset is a recycle:** R-BACKSET closes the backset loop with Wegstein acceleration.
- **Specifications that the build script set:** the cook water for 32 % solids, the live steam for 0.02 % of ethanol in the column bottoms, the rectifier bottoms flow, the splits of the screens, the decanter, the evaporator and the centrifuge, and the size of the sieve beds. The file keeps their values, so they don't follow a change of the feed by themselves. The sieve answers a change of its feed through its isotherm: with the beds fixed, a wetter hydrated vapour leaves more water in the product.
- **Fibre capture:** the screens take 52 % of the cellulose and xylan. The build script fits that share so that the DDG has the 42.9 % crude protein of the Brazilian high-protein DDG, because the fibre that the screens leave goes with the decanter cake into the DDG.
- **Phlegm condensing:** the rectifier converges with Wang-Henke when the phlegm and the regeneration enter as liquids, so the model condenses both. In a plant the vapours go straight to the rectifier and from the rectifier to the sieves; see Results for how the energy accounts for it.

## Results

| Quantity | DWSIM | Benchmark |
|---|---|---|
| Anhydrous ethanol | 48.6 t/h at 99.60 %, 429 L per t of corn | 400 to 445 L/t (Brazilian plants 420 to 440) |
| Beer | 353.5 t/h, 18.57 % v/v and 146.5 g/L of liquid | 18.7 % v/v at 32 % solids (Guagliano); 133 to 148 g/L (Dai and Hahn) |
| Ethanol in the whole stillage | 0.005 % | below 0.1 % (NREL 2000) |
| Hydrated ethanol to the sieve | 61.4 t/h at 92.79 % | |
| CO2 of the fermentation | 320 kg per t of corn | 332 kg/t (UNEM 2024) |
| Whole stillage | 335.5 t/h at 12.7 % solids | 6 to 16 % |
| Thin stillage | 259.8 t/h at 6.2 % solids | about 7 % (Wang et al. 2008) |
| Corn oil | 1.7 t/h, 12.1 kg per t of corn | 11.8 to 19 kg/t in Brazil |
| High-protein DDG | 19.1 t/h, 134 kg per t of corn, 42.9 % crude protein as fed | 106.5 kg/t (RenovaCalc form); 42.9 % (USGC 2023) |
| Fibre product | 29.6 t/h, 207 kg per t of corn, 12.4 % crude protein as fed | 254 kg/t (RenovaCalc form); 13.9 % (USGC 2023) |
| Co-products, dry basis | 252 kg per t of corn | 257 kg/t (RenovaCalc form) |
| Thermal energy | 9.3 MJ per L of ethanol | 8.2 MJ/L for a US plant that dries all its DG (Gallagher et al. 2016) |
| Eucalyptus chips at 35 % moisture | 432 kg per t of corn | 293 to 464 kg/t in Brazil |
| Mass balance | out / in = 1.0000 | |

**Energy:** the steam goes to the liquefaction (6.5 MW), the live steam of the beer column (40.3 MW), the solids heater (0.5 MW), the rectifier reboiler (64.9 MW), the phlegm heater (0.4 MW) and the sieve regeneration heater (0.6 MW). The two dryers take 20.3 and 25.0 MW of gas heat above 25 C. The energy total leaves out SIEVE-SUPERHEATER (17.0 MW), because in a plant the rectifier vapour goes straight to the sieves, and the evaporator (22.3 MW of steam at an economy of 4), because the rectifier condenser gives up 63.4 MW at about 78 C that can heat the vacuum effects. The rectifier reboiler of the model boils the condensed phlegm again, so its duty and the 9.2 MJ/L are on the high side. The chips assume a boiler at 80 % and furnaces at 90 % efficiency on the lower heating value.

**Co-products:** the dry co-products match the RenovaCalc form of a Mato Grosso plant, but the model puts more of them into the DDG and less into the fibre product than that plant, because the screens leave half of the fibre in the stillage so that the DDG doesn't go above 42.9 % protein.

## Files

- `corn-ethanol-dry-grind-plant.dwxmz`: the DWSIM flowsheet.
- `corn-ethanol-dry-grind-plant.png`: the flowsheet.
- The flowsheet is built by `build_plant.py` in the corn ethanol validation of DWSIM (phase E), which also checks the results above against the benchmarks.

## Confidentiality

The corn composition, the operating conditions and the equipment are typical values for a Brazilian corn-only plant, chosen for this case from public sources. Plant data weren't used.

## References

- D. Kumar, V. Singh, "Dry-grind processing using amylase corn and superior yeast to reduce the exogenous enzyme requirements in bioethanol production", *Biotechnology for Biofuels* 9:228 (2016).
- B. J. Guagliano, "Applications of alpha-amylase corn in the dry grind process for fuel ethanol production", M.S. thesis, University of Illinois (2016).
- W. Dai, J. Hahn, "Computing optimal operating condition profiles for fed-batch fermentation of fuel-grade ethanol", European Control Conference 2013, pp. 3943-3948.
- H. Wang, T. Wang, L. A. Johnson, A. L. Pometto, *Journal of Agricultural and Food Chemistry* 56, 9975 (2008).
- A. McAloon, F. Taylor, W. Yee, K. Ibsen, R. Wooley, "Determining the Cost of Producing Ethanol from Corn Starch and Lignocellulosic Feedstocks", NREL/TP-580-28893 (2000).
- P. W. Gallagher, W. Yee, H. Baumes, "2015 Energy Balance for the Corn-Ethanol Industry", USDA Office of the Chief Economist (2016).
- U.S. Grains Council, co-products handbook, chapter 8 (2023).
- M. Moreira, S. Arantes, Agroicone policy brief on corn ethanol in the Centre-West of Brazil (2018).
- M. F. Neves et al., "Etanol de milho: cenário atual e perspectivas", UNEM e-book (2021).
- UNEM, presentation at the MME workshop "Integração de políticas de mobilidade" (2024).
- RenovaCalc v7, E1GM producer form of a corn-only producer in Mato Grosso.

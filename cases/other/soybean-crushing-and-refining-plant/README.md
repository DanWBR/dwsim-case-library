# Soybean crushing plant, 3000 t/d, with an oil refinery: dehulling, hexane extraction, desolventizing-toasting, miscella distillation, degumming and chemical refining

**Category:** other
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (Vegetable Oils property package and the soybean unit operations, which build on the pulp and paper unit operations; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The Vegetable Oils (NRTL) property package and the soybean unit operations (Percolation Extractor, Desolventizer-Toaster, Meal Dryer-Cooler, Oil Degummer, Caustic Neutralizer, Oil Bleacher and Oil Deodorizer) belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This case is a Brazilian soybean crushing plant of 3000 t/d of beans that makes hipro meal (48 % protein), with a refinery of 330 t/d of oil. It covers the plant from the beans to the meal, the crude oil and the refined oil:
- The beans are dried, dehulled, conditioned and extracted with hexane.
- The lex is desolventized and toasted, and the meal is dried and cooled, with part of the hulls blended back.
- The miscella goes through a pre-evaporator heated by the DT vapour, a second evaporator and the oil stripper, and the hexane is recovered and recycled.
- The crude oil is water-degummed. Part of it is refined by caustic neutralization, bleaching and deodorization, and the rest is sold.

The hexane make-up was found with the solvent loop open, so that the plant recovers the solvent it uses. The flowsheet, with its solvent recycle, solves in about a minute from the saved file.

## Process description

**Seed preparation:** BEAN-DRYER, a Meal Dryer-Cooler used as a bean dryer, dries 125 t/h of beans (13 % moisture, 35.5 % protein, 19.5 % oil) to 11 % with warm air. DEHULLER takes the hulls, 7.3 % of the dry bean, with 8.8 % protein, 1.0 % oil and 85.9 % carbohydrate. HULL-SPLIT sends 47.1 % of them back to the meal to hold 48 % protein, and the rest leave as HULL-PELLETS. CONDITIONER brings the flakes to 60 °C.

**Extraction:** EXTRACTOR, a Percolation Extractor, washes the flakes with 0.8 kg of hexane per kg and leaves 0.5 % oil in the meal. It holds 0.48 kg of solution per kg of solids.

**Meal:** DT, a Desolventizer-Toaster, strips the lex with 100 kg of sparge steam per t of beans, with the dome at 72 °C. The meal leaves at 105 °C with 300 ppm of hexane. DC, a Meal Dryer-Cooler, dries and cools it to 12 % and 38 °C, and MEAL-MIX blends the hulls back into HIPRO-MEAL.

**Miscella distillation:** ECONOMIZER condenses the DT vapour below the 61.6 °C azeotrope, and its heat (7.2 MW) covers the pre-evaporator. EV1-HEATER and EV1, the pre-evaporator, take the miscella from 33 % to 67 % oil at 55 °C and 50.8 kPa. EV2-HEATER and EV2 take it to 98 % oil at 119.7 °C and 32 kPa. STRIPPER, an Oil Deodorizer in counter-current mode (2 stages at 114 °C and 560 mmHg, 24 kg of steam per t of beans), strips the hexane to about 1450 ppm. Its efficiency (0.056) is fitted to a Brazilian plant. CRUDE-PUMP takes the crude oil out of the vacuum.

**Solvent recovery:** VAPOUR-MIX and CONDENSER condense all the vapours at 30 °C, and DECANTER separates the hexane from the water. SOLVENT-MIX adds the hexane make-up, SOLVENT-PUMP and SOLVENT-HEATER bring the solvent to 55 °C at atmospheric pressure, and R-SOLVENT closes the loop.

**Degumming and refining:**
- DEGUMMER, an Oil Degummer, water-degums the crude oil from 720 to 120 ppm of phosphorus.
- OIL-SPLIT sends 330 t/d of degummed oil to the refinery and the rest to CRUDE-DEGUMMED-OIL.
- NEUTRALIZER, a Caustic Neutralizer, uses a 4.25 N lye at 50 % excess and an 8 % water wash.
- BLEACHER, an Oil Bleacher, uses 0.5 % of bleaching earth at 100 °C and 60 mmHg.
- DEODORIZER, an Oil Deodorizer with trays, strips the oil at 240 °C and 3 mbar with 1 % steam into RBD-OIL.

![The flowsheet, as DWSIM draws it](soybean-crushing-and-refining-plant.png)

## Feed and operating conditions

| Item | Value | Unit | Notes |
|---|---|---|---|
| Beans | 125 | t/h | 13 % moisture, 35.5 % protein, 19.5 % oil (720 ppm P in the oil), 25 °C |
| Drying | 11 | % moisture | AP-42 |
| Hulls | 7.3 / 47.1 | % of the dry bean / % back to the meal | Perkins 1995; set for 48 % protein |
| Extraction | 0.8 / 0.5 | kg hexane per kg flakes / % residual oil | Potrich 2019; NOPA |
| DT | 100 / 72 / 105 | kg sparge steam per t of beans / dome °C / meal °C | EU BREF; AOCS |
| Meal | 12 | % moisture | NOPA |
| Evaporators | 55 °C, 67 % oil / 119.7 °C, 98 % oil | | EU BREF, Potrich; Paraiso |
| Stripper | 2 stages, 114 °C, 560 mmHg, 24 kg/t steam, efficiency 0.056 | | fitted to Paraiso et al. 2005 |
| Refinery | 330 | t/d of degummed oil | 11 % of the seed capacity, the Brazilian average |
| Neutralizer / bleacher / deodorizer | 50 % lye excess / 0.5 % earth / 240 °C, 3 mbar, 1 % steam | | Logan; Costa; AOCS |
| Hexane make-up | 64 | kg/h | found with the solvent loop open |

## Thermodynamics

- **Property package:** Vegetable Oils (NRTL), DWSIM Patreon, for the oil, the hexane, the water, the meal solids and the refining chemicals.
- **Why this package:** the miscella, the lex, the DT vapour and the decanter hold oil, hexane and water in up to three phases. The package carries an oil-hexane pair fitted to open bubble point data, a hexane-water pair fitted to the mutual solubilities, the oil density, heat capacity and viscosity of soybean oil, and its own three-phase flash. The meal solids and the salts stay solid.
- **Compounds:** the five simple triglycerides and their fatty acids (with corrected linoleic and linolenic vapor pressures), the minor components, the meal solids, the phosphatides, the soaps, the refining chemicals and the bleaching earth come with DWSIM under the Soybean tag; water, n-hexane, glycerol and air come from the databases.

## Tuning and convergence notes

- **Solvent make-up found with the loop open.** The solvent first entered as fresh hexane at 0.8 kg per kg of flakes. The make-up is the solvent less the hexane the decanter recovers. With it, R-SOLVENT closed the loop at once. If the plant changes, the make-up should be found again.
- **Evaporator pressures.** The build script finds the pressures of EV1 and EV2 by flashing a copy of their feed for the oil content given (67 % and 98 %).
- **Vacuum and pumps.** DWSIM carries the pressure of a vacuum vessel downstream, so the solvent is pumped to atmospheric pressure before it is heated, and the crude oil is pumped out of the stripper.
- **Lye.** The lye flow is the one the neutralizer reports for its target excess.
- **Solve time:** about a minute from the saved file.

## Results

| Quantity | DWSIM | Published | Source |
|---|---|---|---|
| Crude oil | 0.191 t/t of beans | 0.198; 0.203 | NOPA LCI 2024; ABIOVE |
| Hipro meal | 0.733 t/t | 0.764 (all hulls back) | ABIOVE |
| Hulls removed | 0.071 t/t | 0.070 | USDA AH697 |
| Meal | 48.0 % protein, 11.95 % moisture, 0.53 % oil, 204 ppm hexane | at least 48 %, 12 to 12.5 %, about 0.5 %, at most 500 ppm | MAPA 795; NOPA; Embrapa Doc 171; UTFPR |
| Crude oil | 1448 ppm hexane, 0.5 % FFA | 1360 ppm (a Brazilian plant); at most 0.75 % FFA | Paraiso et al. 2005; NOPA |
| RBD oil | 0.034 % FFA, 2 ppm P, 1364 ppm tocopherols, 0.70 % trans | at most 0.05 %, 5 ppm; at least 500 ppm; below 1.5 % | NOPA; AOCS |
| RBD yield on the crude oil | 0.956 | 0.9645 | NOPA LCI 2024 |
| Hexane in the meal / vents | 0.150 / 0.084 kg/t | 0.05 to 0.3 / 0.05 to 0.15 | EU BREF 2019 |
| DT steam | 122 kg/t | 90 to 190 | EU BREF 2019 |
| Crushing heat | 772 MJ/t | 691 MJ/t (864 MJ/t of fuel at 80 %) | NOPA LCI 2024 |
| Crushing and refining | 1.23 MWh/t of oil | 0.65 to 1.65 | EU BREF 2019, BAT |

**Hexane:** the crude oil takes 0.28 kg of hexane per t of beans, against 0.02 to 0.05 kg/t in the BREF plants, because the stripper follows the Brazilian plant it was fitted to (1360 ppm). Without the fugitive losses, the plant loses 0.51 kg/t, at the top of the BAT range of 0.3 to 0.55 kg/t, which includes them.

**Meal drying:** the Desolventizer-Toaster block doesn't have drying decks, so its meal leaves at 21 % moisture and the dryer-cooler does all the drying with heated air.

**Refinery chemicals:** the neutralizer uses 1.0 kg of NaOH per t of refined oil (NOPA 1.7), and the bleacher 5.1 kg of earth per t (NOPA 2.6). The bleaching isotherm comes from one laboratory study and needs more clay than the US plants report.

## Files

- `soybean-crushing-and-refining-plant.dwxmz`: the DWSIM flowsheet.
- `soybean-crushing-and-refining-plant.png`: the flowsheet.
- The flowsheet is built by `build_plant.py` in the soybean validation of DWSIM, which also finds the make-up and the evaporator pressures, checks the plant against the benchmarks, and reloads the saved file.

## Confidentiality

The beans, the oils and the operating conditions come from published studies, trading rules and published benchmarks. No plant data were used beyond what the cited papers publish.

## References

- Embrapa Soja (2015), Documentos 171, Tecnologia para produção do óleo de soja; Embrapa Comunicado Técnico 86.
- NOPA (2024), Life Cycle Inventory Data, Soybean Processing ((S&T)2 Consultants); NOPA Trading Rules for Soybean Meal and Soybean Oil.
- ABIOVE (2025), installed capacity survey; MAPA Portaria 795.
- European Commission JRC (2019), Best Available Techniques reference document for the food, drink and milk industries.
- US EPA, AP-42 Section 9.11.1, Vegetable oil processing.
- Paraíso P.R., Andrade C.M.G., Zemp R.J. (2005), Destilação da miscela II, Ciência e Tecnologia de Alimentos 25(1):37-44.
- Potrich E. (2019), doctoral thesis, UFSCar.
- Galhardo F., Dayton C., Enzymatic Degumming; Brooks D.D. et al., Optimization of Bleaching Process; De Greyt W., Deodorization: AOCS Lipid Library.
- Logan A. (2007), Basics of alkali refining and water washing of vegetable oils, SCI conference, Cairo.
- Medina-Juárez L.A., Gámez-Meza N. (2011), Effect of refining process and use of natural antioxidants on soybean oil, InTech.

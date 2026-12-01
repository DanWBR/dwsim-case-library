# Orange juice plant, 100 t/h of fruit: extraction, TASTE evaporator to FCOJ at 66 Brix, essence recovery, cold-pressed peel oil, d-limonene and citrus pulp pellets

**Category:** other
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (Sugar Solutions property package, TASTE Evaporator, Essence Recovery, Peel Oil Recovery)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement:** The Sugar Solutions (S-UNIFAC) property package and the three orange juice blocks belong to DWSIM Patreon. The file opens anywhere, but it only solves where they are licensed.

## Summary

A Brazilian orange juice plant that processes 100 t/h of fruit (2451 boxes of 40.8 kg per hour) into frozen concentrated orange juice (FCOJ) at 66 Brix. The juice is concentrated in a five-effect TASTE evaporator, and the plant recovers the water phase essence and the essence oil from the first effect condensate, the cold-pressed peel oil and the d-limonene from the extractor emulsion, and dries the peel to citrus pulp pellets. The plant makes 9.16 t/h of FCOJ, which is 267 boxes per t, against the 270 boxes per t of the Brazilian processors in 2019/20 (CitrusBR). The yields, the evaporator, the essence and the oil fall inside the ranges of the open sources (see Results). The file solves in about 20 s.

## Process description

**Extraction:** EXTRACTORS and OIL-SPRAYS, two component separators, split the fruit into the pulpy juice, the peel oil that the extractor sprays wash off, and the peel residue. The splits are set so that the juice is 52.1 t/h at 11.5 Brix after the finisher (the design basis of 59.9 kg of soluble solids per t of fruit), and so that the sprays take 3 kg of oil per t of fruit. FINISHER takes 60 % of the pulp out of the juice, which leaves 0.2 % of insoluble solids in it.

**Evaporator:** EVAPORATOR, a TASTE Evaporator, preheats the juice with the vapour of the effects, pasteurizes it with live steam at 96 C and concentrates it to 66 Brix in five falling film effects at the vapour temperatures of the DOE (1980) balance (88, 79, 66, 54 and 43 C). The block solves the steam for the Brix, computes the boiling point rise of the juice with the package, flashes the condensate of each steam chest into the next one, and sizes each effect from the U of Prost et al. (2006). CONCENTRATE-PUMP takes the concentrate out of the last effect, and FCOJ-CHILLER chills the FCOJ to -10 C, the bulk storage temperature of the Orange Book.

**Essence:** the vapour of the first effect, which carries most of the volatiles of the juice, leaves condensed as the essence strip. ESSENCE-RECOVERY, an Essence Recovery block, distils it in a column with 10 rectifying and 6 stripping stages and a reboiler. The K-values come from the package along the ethanol content of each stage. A chiller at 4 C and a decanter separate the water phase essence, standardized at 13 % ethanol, from the essence oil.

**Peel oil:** SPRAY-MIX joins the fresh spray water and the yellow water that PEEL-OIL-RECOVERY returns (R-YELLOW-WATER, a recycle), and EMULSION-MIX washes the peel oil into the emulsion. PEEL-OIL-RECOVERY, a Peel Oil Recovery block, concentrates the oil in the desludger to a cream of 80 % oil and in the polisher to 99.5 %, and winterizes it at 1 C. It returns 70 % of the yellow water to the sprays and heats the rest to 132 C and flashes it, which strips the d-limonene of the purge (US 4,113,573).

**Feed mill:** FEED-MILL-MIX joins the peel residue, the finisher pulp and the sludge. PRESSES-AND-DRYER, a component separator, takes out the water and the volatiles that leave the pellets at 10 % moisture, and DRYER-HEAT gives the heat to evaporate them at 110 C. FEED-MILL-CONDENSER and FEED-MILL-DECANTER recover 110 kg/h of d-limonene from that vapour, which is the 45 g per box of Markestrat (2011); in a plant the waste heat evaporator of the press liquor recovers it.

![The flowsheet, as DWSIM draws it](orange-juice-fcoj-plant.png)

## Feed and operating conditions

| Item | Value | Unit | Notes |
|---|---|---|---|
| Fruit | 100 | t/h | 25 C; USDA composition: 86.75 % water, 2.4 % fibre, 0.6 % oil |
| Juice to the evaporator | 52.1 | t/h | 11.5 Brix, 0.85 % acidity (ratio 13.5) |
| Evaporator | 5 effects | | vapours at 190, 175, 150, 130 and 110 F (DOE 1980); steam at 100 C |
| Pasteurization | 96 | C | live steam (Orange Book: 95 to 98 C) |
| FCOJ | 66 | Brix | chilled to -10 C |
| Heat loss of the evaporator | 2 | % | of the heat of each effect |
| Water phase essence | 13 | % ethanol | Orange Book: 12 to 15 % |
| Essence column | 10 + 6 stages | | reboiler, 1 atm, boil-up 0.25 kg per kg |
| Emulsion | 231 | L per t of fruit | Orange Book: 200 to 300 L/t |
| Desludger / polisher | 80 / 99.5 | % oil | Orange Book: 70 to 90 % and above 99 % |
| Yellow water purge | 30 | % | Orange Book: 10 to 50 % |
| d-Limonene stripper | 132 | C | flash to 1 atm (US 4,113,573: 270 to 275 F) |
| Pellets | 10 | % moisture | |

## Thermodynamics

- **Property package:** Sugar Solutions (S-UNIFAC), DWSIM Patreon, for every stream and block.
- **Why this package:** the sugars follow S-UNIFAC, and the citric acid and the juice non-sugars have water terms fitted to Apelblat and Manzurola (2003) and to the boiling point rise of orange juice (Moresi and Spinosi), so the effects boil at the right temperatures (4.0 C of rise at 60 Brix against 4.1 C). The aroma compounds are Henry solutes in the juice water, and water, ethanol and the oil follow NRTL and UNIFAC. The package also writes the Orange Juice Stream Analysis properties ("Orange: ...") on every stream: the Brix of the serum, the acidity, the ratio, the insoluble solids, the recoverable oil and the aroma.
- **Compounds:** water, sucrose, glucose, fructose, ethanol, methanol, acetaldehyde, ethyl acetate, hexanal, octanal and decanal from the DWSIM databases; citric acid (juice), the orange juice non-sugars, the orange pulp solids, d-limonene, alpha-pinene, myrcene, valencene, linalool (aroma) and ethyl butyrate come with DWSIM as JSON compounds.

## Tuning and convergence notes

- **Specifications that the build script set:** the splits of the extractors, the sprays and the finisher (for 52.1 t/h of juice at 11.5 Brix and 3 kg of oil per t of fruit), and the splits of the feed mill (pellets at 10 % moisture and 110 kg/h of d-limonene). The file keeps their values, so they don't follow a change of the fruit by themselves.
- **The yellow water is a recycle:** R-YELLOW-WATER closes the spray water loop with Wegstein acceleration. The fresh spray water (7.2 t/h) equals the purge of the yellow water at steady state.
- **Aroma above 57 C:** the Henry constants of the aroma compounds extrapolate their slope at 298 K above 330 K. The first effect boils at 88 C and the essence column at 99 C, and both blocks say so in their notes.
- **Temperatures of the component separators:** the feed mill separators leave their products at the feed temperature, so the pellets are at 25 C.

## Results

| Quantity | DWSIM | Benchmark |
|---|---|---|
| FCOJ | 9.16 t/h at 66 Brix, 267 boxes per t | 9.08 t/h; 270 boxes per t (CitrusBR 2019/20; 281 in 2025/26) |
| Soluble solids in the FCOJ | 5.98 t/h | 5.99 t/h (design basis) |
| Water evaporated | 42.9 t/h, 4.69 t per t of FCOJ | 43.0 t/h; 4.9 t/t (Coelho) |
| Evaporator steam | 10.9 t/h, economy 3.93 | 9.82 t/h at the DOE economy of 4.38 (five effects, without heat loss or pasteurization) |
| Juice ratio | 13.5 in the juice and in the FCOJ | 11.5 to 18 (Brazilian processors) |
| Water phase essence | 258 kg/h at 13 % ethanol, 188-fold over the juice | 133 to 150-fold (US 4,561,941) |
| Acetaldehyde/ethanol of the essence | 0.0060 | 0.005 to 0.05 (US 4,970,085) |
| Essence oil | 14.1 kg/h at 92 % oil | |
| Cold-pressed peel oil | 293 kg/h, 2.93 kg per t of fruit | 3 kg/t (Orange Book); 245 kg/h (Markestrat, 100 g per box) |
| d-Limonene | 110 kg/h from the feed mill and 8 kg/h from the yellow water | 110 kg/h (Markestrat, 45 g per box) |
| Citrus pulp pellets | 7.2 t/h at 10 % moisture | 10.3 t/h (Markestrat, 4.2 kg per box) |
| Heat | 38.9 MW, 1.40 GJ per t of fruit | 2.56 GJ of natural gas per t (DOE 1979, a multi-product plant, with its boilers) |
| Mass balance | out / in = 1.0000 | |

**Essence:** the essence strip is 10.1 t/h and carries 77 % of the ethanol of the juice, so the essence is more folded than the typical 150. If the strip took all the ethanol, the same essence would be about 145-fold.

**Energy:** the heat goes to the evaporator steam (6.9 MW), the essence reboiler (1.9 MW), the d-limonene stripper (0.8 MW) and the feed mill dryer (29.3 MW). The dryer dominates, as in the plants, where the waste heat evaporator recovers part of the dryer vapour heat; the model doesn't count that recovery. The FCOJ chiller removes 0.38 MW.

**Pellets:** the USDA fruit holds 13.25 % of dry matter, and after the juice solids and the oil leave, the residue can make at most about 7.4 t/h of pellets at 10 % moisture. The 4.2 kg per box of Markestrat (10.3 t/h) includes the lime and the molasses of the press liquor that the plants add back, and probably a fruit of higher dry matter.

## Files

- `orange-juice-fcoj-plant.dwxmz`: the DWSIM flowsheet.
- `orange-juice-fcoj-plant.png`: the flowsheet.
- The flowsheet is built by `build_plant.py` in the orange juice validation of DWSIM (phase E), which also checks the results above against the benchmarks.

## Confidentiality

The fruit composition, the operating conditions and the equipment are typical values for a Brazilian orange juice plant, chosen for this case from public sources. Plant data weren't used.

## References

- U.S. Department of Energy, "Energy conservation in citrus processing", Technical Progress Report DOE/CS/40263-T1 (1980).
- Orange Book, online orange juice handbook (orangebook.tetrapak.com), chapters "Fruit processing" and "Add-back components: volatile flavours and floating pulp".
- J. S. Prost, M. T. Gonzalez, M. J. Urbicain, "Determination and correlation of heat transfer coefficients in a falling film evaporator", *Journal of Food Engineering* 73 (2006) 320-326.
- A. Apelblat, E. Manzurola, *Journal of Molecular Liquids* 103-104 (2003) 201-210.
- M. Moresi, M. Spinosi, *Journal of Food Technology* 15 (1980) 265.
- US patents 3,140,187; 4,113,573; 4,561,941; 4,970,085; 4,973,485.
- CitrusBR, industrial yield of the Brazilian orange juice processors (2019/20 to 2025/26).
- M. F. Neves, V. G. Trombin, "Análise de uma década na cadeia da laranja", Markestrat and FEA-USP (2011).
- A. L. A. Coelho, J. E. S. Paterniani, R. P. Tocchini et al., "Caracterização da água evaporada na industrialização de suco de laranja concentrado", IWRA congress paper.
- USDA FoodData Central 169097, oranges, raw, all commercial varieties.

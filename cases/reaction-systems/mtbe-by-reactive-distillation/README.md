# MTBE by reactive distillation: the column of Seader and Henley with a water wash and the recycles of methanol and water

**Category:** reaction-systems
**Status:** community
**DWSIM version:** 11.1+
**DWSIM edition:** Patreon Edition: the Reactive Distillation Column
**Language:** English
**Contributor:** Daniel Medeiros

## Summary

Methanol reacts with the isobutene of a C4 stream to methyl tert-butyl ether (MTBE) in a reactive distillation column. The column is Example 11.9 of Seader and Henley, and the case adds the plant around it: the feed preparation, a water wash that takes the methanol out of the unreacted butenes, a column that recovers this methanol, and the recycles of methanol and water. The reactive column converts 95.1 % of the isobutene, against 95.6 % in the book, and the plant makes 61.2 t/h of product with 96.4 wt % of MTBE.

![The flowsheet](mtbe-by-reactive-distillation.png)

## Process description

**Feeds.**
- M-101 mixes the makeup methanol with the recycled methanol. P-101 and E-101 take it to 11 bar and 320 K.
- P-102 pumps the C4 stream to 11 bar, and E-102 vaporizes it to a saturated vapor.

**Reaction and separation.**
- C-101 has 17 stages, with a total condenser and a reboiler. The catalyst is on stages 4 to 11, the methanol enters on stage 10 and the butenes enter on stage 11.
- MTBE leaves at the bottom, and E-103 cools it to 40 °C. The unreacted butenes leave at the top with 7.5 mol % of methanol.

**Water wash.**
- E-104 cools the distillate to 40 °C, and T-101, a liquid-liquid extractor of 8 stages, washes it with 280 mol/s of water. The raffinate keeps 0.005 mol/s of the 28.8 mol/s of methanol.

**Methanol recovery.**
- V-101 takes the extract to 1.5 bar, and C-102 separates the methanol from the water at 1.1 bar. The distillate (98.6 mol % methanol) goes back to M-101 through R-101.
- P-103 and E-105 send the water back to the wash through M-102 and R-102.
- SPEC-101 calculates the makeup methanol so that C-101 always receives 215.5 mol/s of methanol. SPEC-102 calculates the makeup water so that T-101 always receives 280 mol/s.

## Feed and operating conditions

| Item | Value | Unit | Notes |
|---|---|---|---|
| C4 feed | 195.44 isobutene, 353.56 1-butene | mol/s | Seader and Henley |
| Methanol to C-101 | 215.5 | mol/s | Seader and Henley; 186.7 mol/s of it is makeup |
| C-101 | 17 stages, 11 bar, reflux ratio 7, bottoms 197 mol/s | | Seader and Henley |
| Catalyst | 8000 equivalents of acid groups on each of the stages 4 to 11 | | the RADFRAC input of the book |
| T-101 | 8 stages, 10 bar, 40 °C, 280 mol/s of water | | |
| C-102 | 20 stages, feed on stage 11, 1.1 bar, reflux ratio 3, 0.01 mol % of methanol in the bottoms | | |

The rate of reaction, in mol/s per equivalent of acid groups, is

r = 3.67E12 exp(-92,400 / RT) x(isobutene) / x(methanol) - 2.67E17 exp(-134,454 / RT) x(MTBE) / x(methanol)²

with the activation energies in J/mol and x in mole fractions. The book takes it from the data of Rehfinger and Hoffmann. The liquid holdup of the reactive zone holds the equivalents, so its field shows 8000 instead of a volume.

## Thermodynamics

- **Property package:** UNIQUAC, with an ideal vapor, `UseHenryConstants` off and excess enthalpies.
- **Why this package:** the liquid mixtures of methanol with the butenes, MTBE and water are far from ideal, and the wash needs two liquid phases. The book also uses UNIQUAC for C-101.
- **Interaction parameters:**
  - Methanol, butenes and MTBE: the parameters of the book.
  - Water with 1-butene and with isobutene: the ones that DWSIM ships, from Prausnitz et al. (1980).
  - Methanol and water: DWSIM's own list. MTBE and water: estimated by DWSIM.
- **1-Butene:** DWSIM's database doesn't have the UNIQUAC R and Q of 1-butene, so the case gives them (R = 2.92 and Q = 2.56, from ChemSep). They are saved with the file.
- **Water dissolved in the butenes:** at 80 °C, UNIQUAC gives 1.1 mol % of water in 1-butene, and Vasil'eva et al. measured 0.84 mol %. At 20 °C, UNIQUAC gives 0.53 mol % and the measured value is about 0.01 mol %. So the water that leaves with the C4 raffinate (0.7 mol %), and with it the makeup water, is overestimated.

## Tuning and convergence notes

- **Two steady states:** C-101 has two solutions with the methanol on stage 10, one with a high and one with a very low conversion. The file keeps the last solution of the column, and the option **Start from the last solution** holds it on the high conversion. If a change takes the column to the low conversion, turn the option off, solve again and then turn it back on.
- **The 1-butene and isobutene pair:** both have the same parameters with the other compounds, and the pair is ideal, with its two parameters equal to zero. If you add the UNIFAC groups of 1-butene, DWSIM estimates this pair, and the dew point of the C4 feed falls by 8 K. The column then goes to the low conversion.
- **Wash water:** the first estimate of the recycled water has a trace of methanol. With pure water, T-101 needed many attempts to converge.
- **C-102:** its bottoms are specified by composition. If you fix the bottoms flow instead, the amount of water that circulates with the methanol isn't determined. The Naphtali-Sandholm solver takes the composition.
- **Time:** the whole plant solves in about 20 s.

## Results

| Quantity (C-101) | DWSIM | Reference | Reference source | Rel. error |
|---|---|---|---|---|
| Isobutene conversion, % | 95.1 | 95.6 | Seader and Henley, Example 11.9 (RADFRAC) | -0.5 % |
| MTBE in the bottoms, mol/s | 185.81 | 186.74 | Seader and Henley, Example 11.9 (RADFRAC) | -0.5 % |
| Condenser duty, MW | 52.4 | 53.2 | Seader and Henley, Example 11.9 (RADFRAC) | -1.5 % |
| Reboiler duty, MW | 40.2 | 40.4 | Seader and Henley, Example 11.9 (RADFRAC) | -0.6 % |
| Condenser temperature, K | 351.1 | 347 | Seader and Henley, Example 11.9 (RADFRAC) | +1.2 % |
| Reboiler temperature, K | 418.5 | 420 | Seader and Henley, Example 11.9 (RADFRAC) | -0.4 % |

The book calculates the vapor with Redlich-Kwong, and its vapor pressures come from another database. The wash and the methanol recovery aren't in the book, so they don't have a reference here.

| Plant | Value | Unit |
|---|---|---|
| MTBE product | 61.2 | t/h |
| MTBE in the product | 96.4 | wt % |
| Makeup methanol | 21.5 | t/h |
| C4 raffinate | 71.4 | t/h |
| Heat to C-101, C-102, E-101 and E-102 | 59.9 | MW |

The mass balance of the plant closes within 0.01 %.

## Files

- `mtbe-by-reactive-distillation.dwxmz`: the DWSIM flowsheet.
- `mtbe-by-reactive-distillation.png`: the flowsheet as DWSIM draws it.

## Confidentiality

Everything in the case is public: a textbook example and published data. It doesn't have client or plant data.

## References

- Seader, J. D., Henley, E. J. (2006). *Separation Process Principles*, 2nd ed. John Wiley & Sons, Example 11.9.
- Prausnitz, J. M., Anderson, T., Grens, E., Eckert, C., Hsieh, R., O'Connell, J. (1980). *Computer Calculations for Multicomponent Vapor-Liquid and Liquid-Liquid Equilibria*. Prentice-Hall.
- Vasil'eva, I. I. et al. (1990). *Zh. Prikl. Khim.* 63, 1432-6. Compiled in Skrzecz, A., Shaw, D., Maczynski, A. (1999). IUPAC-NIST Solubility Data Series 69. Ternary Alcohol-Hydrocarbon-Water Systems. *J. Phys. Chem. Ref. Data* 28. https://www.nist.gov/document/jpcrd566pdf

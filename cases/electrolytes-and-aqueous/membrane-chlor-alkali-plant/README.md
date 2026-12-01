# Membrane chlor-alkali plant of 433 t/d of chlorine: bipolar cell room, brine loop with dechlorination and purification, chlorine drying and liquefaction, and caustic evaporation to 50 %

**Category:** electrolytes-and-aqueous
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (Chlor-Alkali (NaCl-NaOH-H2O) and Sulfuric Acid (H2O-H2SO4-SO3) property packages, Membrane Electrolyzer, Strong Acid Tower and Evaporator Train; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The Chlor-Alkali (NaCl-NaOH-H2O) and Sulfuric Acid (H2O-H2SO4-SO3) property packages, the Membrane Electrolyzer, the Strong Acid Tower and the Evaporator Train belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This case is a membrane chlor-alkali plant of 433 t/d of chlorine, the bipolar plant of Table 2.2 of the EU BREF for the chlor-alkali industry (2014): 5 electrolysers of 181 cells of 2.7 m² each. It makes 406 t/d of liquid chlorine, 476 t/d of NaOH as 50 % caustic and 12.5 t/d of hydrogen, and its tail gas becomes bleach:
- The cells split acidified brine into chlorine, hydrogen and 32 % caustic at 90 °C, with 3.13 V per cell and 2475 AC kWh per tonne of chlorine.
- The depleted brine is dechlorinated under vacuum and with sulphite, purged for sulphate, resaturated with washed solar salt, cleaned of calcium and magnesium, and returned to the cells.
- The chlorine is cooled, dried with 98 % sulphuric acid, compressed to 9 bar and liquefied at 25 °C, so the tail gas keeps 3.5 vol % of hydrogen, below its lower explosive limit.
- A triple-effect evaporator concentrates the caustic to 50 % with 0.74 t of steam per tonne of NaOH.

The plant uses 1.79 t of salt, 13.5 kg of sulphuric acid, 7.3 kg of soda ash and 36 kg of HCl per tonne of chlorine. These values and the 30 checks of the build script lie in the ranges of the BREF. The Na and Cl balances over the plant close within 0.07 %, and the flowsheet solves in about 5 s from the saved file.

## Process description

**Cell room:** CELL ROOM, a Membrane Electrolyzer, takes PURIFIED BRINE acidified with HCL ACID and the CATHOLYTE FEED. It finds the current for 433 t/d of chlorine: 15.3 kA per electrolyser, 5.67 kA/m². The caustic current efficiency is 96 %, and each Na+ carries 4 mol of water through the membrane. The hydroxide that crosses back is neutralized by the acid of the brine and of the anode, so the cells make 0.76 vol % of oxygen in the chlorine and no chlorate. The cells are adiabatic: CATHOLYTE COOLER takes 1.2 MW out of the recirculated caustic, so the outlets leave at 90 °C.

**Catholyte loop:** CAUSTIC SPLITTER sends the caustic made in the cells to CAUSTIC EVAPORATOR, and the rest returns with DEMIN WATER, which holds the cell caustic at 32 %.

**Brine loop:**
- DEPLETED BRINE (209 g/L NaCl) takes the CHLORINE WATER, and DECHLORINATOR flashes it at 55 kPa to 22 mg/L of chlorine. VACUUM PUMP returns the gas to the chlorine header.
- SULPHITE REACTOR removes the rest with sodium sulphite.
- BRINE PURGE removes 9.5 % of the brine to hold the sulphate of the salt at 5 g/L.
- SATURATOR adds the SALT (washed solar salt: 0.04 % Ca, 0.01 % Mg, 0.2 % SO4) and MAKE-UP WATER.
- PRIMARY PURIFICATION neutralizes the acid and precipitates CaCO3 with soda ash and Mg(OH)2 with caustic, and CLARIFIER removes the sludge.
- BRINE HEATER returns 297 g/L brine at 75 °C to the cells.

**Chlorine:**
- CHLORINE COOLER (40 °C) and CHLORINE CHILLER (15 °C) condense the chlorine water, and the gas leaves with 1.6 vol % of water.
- DRYING TOWER, a Strong Acid Tower with three stages and the Sulfuric Acid package, dries it to 0.9 mg/Nm³ with 98 % acid, which leaves at 75 %.
- CHLORINE COMPRESSOR 1 and 2 with INTERCOOLER take it to 9 bar.
- CHLORINE LIQUEFIER condenses 94 % of it.
- HYPOCHLORITE ABSORBER turns the tail gas into BLEACH with BLEACH CAUSTIC.

**Hydrogen and caustic:** HYDROGEN COOLER takes the hydrogen to 40 °C. CAUSTIC EVAPORATOR, an Evaporator Train with three effects in backward feed from 1.0 to 0.12 bar and 10 bar steam, makes 50 % caustic at 146 °C.

![The flowsheet, as DWSIM draws it](membrane-chlor-alkali-plant.png)

## Feed and operating conditions

| Item | Value | Unit | Notes |
|---|---|---|---|
| Chlorine made | 433 | t/d | BREF Table 2.2 |
| Electrolysers | 5 x 181 cells x 2.7 m² | | BREF Table 2.2 |
| Cell voltage model | U0 2.35 V, K 0.14 V m²/kA | | BREF: U0 about 2.35 V, K 0.1 to 0.3 |
| Caustic current efficiency | 96 | % | BREF 93 to 97 % |
| Brine to the cells | 25.8 wt % NaCl at 75 °C | | 297 g/L |
| Cell outlet | 90 °C, 32 % NaOH | | |
| HCl to the brine | 36 | kg/t Cl2 | anolyte pH about 2 |
| Dechlorinator | 55 kPa | | BREF 50 to 60 kPa |
| Salt | washed solar salt | | BREF Table 2.3 |
| Drying acid | 98 % in, 75 % out | | 3 stages |
| Liquefaction | 9 bar, 25 °C | | 3.5 vol % hydrogen in the tail gas |
| Evaporator steam | 10 bar | | BREF median 10 bar |

## Thermodynamics

- **Chlor-Alkali (NaCl-NaOH-H2O):** a DWSIM Patreon package for the brine, the caustic, the cells, the wet gases and the bleach. The water activity and the halite solubility come from the Pitzer model of Lach et al. (2015) with the NaOH0 ion pair. The liquid enthalpy comes from the NBS 1982 dilution enthalpies, the specific heats of a caustic soda handbook and the brine enthalpies of Pitzer, Peiper and Busey (1984). Chlorine dissolves by Henry's law (NBS 1982).
- **Sulfuric Acid (H2O-H2SO4-SO3):** the drying tower and its acid.
- **Peng-Robinson:** the compression and liquefaction of the dry chlorine, with the IUPAC critical pressure of chlorine (79.914 bar) and the acentric factor that goes with it (0.090).

## Tuning and convergence notes

- **Built from Python.** The case was built with the FluentAPI. The cell brine, the catholyte feed and the chlorine water were tears, and successive substitution closed them in about 40 passes of 3 s.
- **Controls from the balances.** Each pass set the caustic product share, the demineralized water, the salt and make-up water, the purge, the reagents, the drying acid and the catholyte cooler temperature from the balance of the pass. The liquefier temperature was found last by secant for 3.5 vol % of hydrogen in the tail gas.
- **Fixed in the saved case.** These inputs keep the values the passes found. If the production, the salt or the targets change, they have to be found again.
- **Recycle blocks.** R-BRINE, R-CATHOLYTE and R-CHLORINE WATER (Wegstein) close the loops in DWSIM, and the case solves in about 5 s.

## Results

| Quantity | DWSIM | Reference |
|---|---|---|
| Liquid chlorine, yield, purity | 406 t/d, 94.0 %, 99.93 wt % | 90 to 95 % single stage, at least 99.5 % (BREF) |
| NaOH | 476 t/d, 1.10 t/t Cl2 | 1.128 at 100 % current efficiency (BREF Table 3.13) |
| Hydrogen | 12.5 t/d | |
| Cell voltage | 3.13 V at 5.67 kA/m² | 3.2 V at 6 kA/m² (BREF Table 2.2) |
| AC energy of the cells | 2475 kWh/t Cl2 | 2279 to 3000, median 2573 (BREF) |
| Oxygen in dry chlorine | 0.76 vol % | 0.5 to 1.0 with acidified brine (BREF) |
| Depleted brine, brine per t Cl2 | 209 g/L, 13.0 t | about 200 to 210 g/L, 13 to 14 t |
| Salt | 1.79 t/t Cl2 | 1.608 to 2.339, median 1.70 (BREF Table 3.3) |
| Chlorine after the dechlorinator | 21.7 mg/L | 10 to 30 mg/L (BREF) |
| Na2SO4 in the brine | 5.0 g/L | below 4 to 8 g/L (BREF Table 2.4) |
| Water in chlorine after the chiller, after drying | 1.6 vol %, 0.9 mg/Nm³ | 1 to 3 vol %, below 20 mg/m³ (BREF) |
| Sulphuric acid | 13.5 kg/t Cl2 | 3.5 to 51, median 23 (BREF Table 3.7) |
| Compression | 35 kWh/t of liquid chlorine | 10 to 200, median 50 (BREF) |
| Steam for 50 % caustic | 0.74 t/t NaOH | 0.46 to 1.5, median 0.70 (BREF Table 3.11) |
| Soda ash, caustic used, sulphite | 7.3, 35.7, 0.36 kg/t Cl2 | 0.30 to 39, 7.1 to 55, 0.020 to 4.2 (BREF Table 3.7) |

## Limitations

- The 0.2 % sulphate of washed solar salt needs a purge of 9.5 % of the brine, which raises the salt use above the BREF median. Vacuum salt would need about a fifth of that purge.
- The case doesn't model the chelating ion exchange, the chlorate decomposer (the acidified brine makes no chlorate) or the hydrogen compression.
- The cell parameters (current efficiency, water transport, the anodic oxygen share, hydrogen in chlorine) are inputs inside the BREF ranges, not correlations.
- Lach's model puts the boiling point of 40 to 50 % caustic about 3 K above the handbook, so the last effect of the evaporator runs slightly hot.
- The spent drying acid keeps 45 kg/h of dissolved chlorine.

## Files

- `membrane-chlor-alkali-plant.dwxmz`: the DWSIM flowsheet.
- `membrane-chlor-alkali-plant.png`: the flowsheet.
- The flowsheet is built by `build_plant.py` in the chlor-alkali validation of the DWSIM Patreon sources (phase E). The script converges the loops, runs the 30 checks against the BREF and reloads the saved file.

## Confidentiality

The plant design and the operating data come from published reference documents. No plant data were used.

## References

- European Commission (2014), Best Available Techniques (BAT) Reference Document for the Production of Chlor-alkali.
- Lach A., Andre L., Lassin A., Azaroual M., Serin J.-P., Cezac P. (2015), A new Pitzer parameterization for the binary NaOH-H2O and ternary NaOH-NaCl-H2O and NaOH-LiOH-H2O systems up to NaOH solid salt saturation, from 273.15 to 523.15 K and at saturated vapour pressure, Journal of Solution Chemistry 44, 1424-1451.
- Pitzer K.S., Peiper J.C., Busey R.H. (1984), Thermodynamic properties of aqueous sodium chloride solutions, Journal of Physical and Chemical Reference Data 13, 1.
- Wagman D.D. et al. (1982), The NBS tables of chemical thermodynamic properties, Journal of Physical and Chemical Reference Data 11, supplement 2.
- US 8,535,509 (cell voltage breakdown of a membrane chlor-alkali cell).
- Caustic soda handbook of a US chlor-alkali producer (boiling points, specific heats and densities of caustic soda solutions).

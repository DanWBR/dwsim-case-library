# Sulfur-burning double contact sulfuric acid plant (3+1): burner, four converter beds, drying and absorption towers on one acid circuit

**Category:** reaction-systems
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (Sulfuric Acid (H2O-H2SO4-SO3) property package, Strong Acid Tower and SO2 Converter Bed; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The Sulfuric Acid (H2O-H2SO4-SO3) property package, the Strong Acid Tower and the SO2 Converter Bed belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This case is a sulfur-burning contact plant with double absorption in the 3+1 arrangement. It makes about 4,200 t/d of H2SO4 as 98.6 % acid from 57.3 t/h of liquid sulfur. The design follows the industrial plant that Mounaam et al. (2020) simulated in UniSim Design and checked against plant data:
- A drying tower dries the air with strong acid, and a blower sends it to the sulfur burner.
- The burner gas (10.87 % SO2) passes a waste heat boiler and three catalyst beds, with gas coolers between them.
- The intermediate absorber takes up the SO3, the gas is reheated, and a fourth bed converts most of the SO2 that is left.
- The final absorber takes up the rest of the SO3, and the gas leaves to the stack.
- The three towers share one pump tank of 98.6 % acid. The dilution water holds that strength, and the product acid leaves at 40 °C.

The bed outlet temperatures agree with the paper within 8 K and the cumulative conversions within 0.4 percentage points. The stack carries 156 ppmv of SO2, against about 140 in the paper. The whole flowsheet, with its acid recycle, solves in about 3 s from the saved file.

## Process description

**Air drying:** AIR (25 °C, 60 % relative humidity, 0.98 bar) enters DT, a Strong Acid Tower with two theoretical stages. DT dries it with 98.6 % acid at 65 °C, and the dried air leaves with about 2 mg of water per Nm³. BLOWER compresses it to 1.53 bar with an adiabatic efficiency of 75 %.

**Sulfur burning:** LIQUID SULFUR (130 °C) and the air mix in MIX-B. BURNER, a conversion reactor, burns the sulfur completely to a gas with 10.87 % SO2. WHB, the waste heat boiler, cools the gas to 440 °C, and its duty is the high-pressure steam that the boiler raises.

**Converter, first pass:** BED1, BED2 and BED3 are SO2 Converter Beds, which convert SO2 to SO3 on the energy balance up to equilibrium (an approach of 0 K). C1 and C2 cool the gas back to 440 °C before BED2 and BED3. C3 cools the gas from BED3 to 190 °C, the inlet temperature of the intermediate absorber.

**Intermediate absorption:** IPA, a Strong Acid Tower with two theoretical stages, absorbs the SO3 in 98.6 % acid at 80 °C. The acid leaves at 99.2 % and 107 °C.

**Converter, second pass:** REHEAT takes the gas back to 400 °C, as the hot and cold interpass exchangers of a plant do. BED4 converts the SO2 that is left, and C4 cools the gas to 170 °C.

**Final absorption:** FA absorbs the rest of the SO3 in 98.6 % acid at 65 °C, and the gas leaves to the stack at 67 °C.

**Acid circuit:** the acids from DT, IPA and FA and the dilution water mix in the PUMP TANK, and R-ACID closes the loop. SPL-DT and SPL-ABS send the circulation of each tower and the product draw. Four acid coolers (AC-DT, AC-IPA, AC-FA and AC-PRODUCT) set the inlet temperature of each tower and cool the product to 40 °C.

![The flowsheet, as DWSIM draws it](sulfur-burning-double-contact-sulfuric-acid-plant.png)

## Feed and operating conditions

| Item | Value | Unit | Notes |
|---|---|---|---|
| Liquid sulfur | 57.3 (32 m³/h) | t/h | 130 °C (Mounaam et al.) |
| Air | 25 / 60 / 0.98 | °C / % RH / bar | dry air set for 10.87 % SO2 in the burner gas |
| Blower | 1.53 / 75 | bar / % | outlet pressure, adiabatic efficiency (Mounaam et al.) |
| Bed inlet temperatures | 440, 440, 440, 400 | °C | Mounaam et al. |
| Gas to IPA / FA | 190 / 170 | °C | after the economizers |
| Pump tank acid | 98.6 | wt % H2SO4 | common to the three towers |
| Acid circulation DT / IPA / FA | 622 / 1445 / 515 | kg/s | 1245, 2890 and 1030 m³/h of Mounaam et al. at 1.8 t/m³ |
| Acid inlet temperature DT / IPA / FA | 65 / 80 / 65 | °C | |
| Pressure drops | 3 (burner, boiler, coolers), 6 (beds), 1.5 (towers) | kPa | |

## Thermodynamics

- **Property package:** Sulfuric Acid (H2O-H2SO4-SO3), DWSIM Patreon, for the whole plant.
- **Why this package:** the towers work near the azeotrope of the H2O-H2SO4 system, where the water, H2SO4 and SO3 pressures over the acid set the dried-air moisture, the acid mist and the SO3 slip. The package speciates the acid (H3O+, HSO4-, SO4--, H5O2+, H2SO4, H2O, SO3 and H2S2O7) with a chemical-NRTL model regressed on open data. Its vapour is an ideal gas in which H2SO4, H2O and SO3 react, and its enthalpies carry the heats of absorption and dilution.
- **Gases:** N2, O2 and SO2 follow the ideal gas in the vapour and Henry's law or their vapour pressure in the acid. SO2 dissolves in the acid, and the product carries about 59 mg/kg of it, since the case doesn't have a stripper.
- **Sulfur:** the only elemental sulfur in DWSIM's databases (ChEDL) is written per S atom, and it doesn't have a usable formation enthalpy, melting point or vapour pressure. The case gives the compound it embeds the data of S8: molar mass 256.5, formation enthalpy and Gibbs energy of S8 gas from JANAF, melting point 388.4 K, a vapour pressure through the normal boiling point of 717.8 K and a density of 1.79 t/m³ at 130 °C. With these data, the burner releases the heat that JANAF gives for liquid sulfur at 130 °C burning to SO2.

## Tuning and convergence notes

- **Converter beds.** DWSIM's Equilibrium Reactor didn't finish one bed in several minutes with this package, so the beds are SO2 Converter Beds. They solve the adiabatic equilibrium with the Eklund Kp (Zaker et al. 2021) in a one-dimensional search, which takes milliseconds.
- **Acid circuit solved open first.** The case was first solved with the tower acids as feed streams at the pump tank conditions. The dilution water came from the water balance of the tower acids, and R-ACID then closed the loop, starting from that tank acid. It converged in 19 iterations (Wegstein). A few corrections of the dilution water on the water balance of the product then put the tank at 98.600 %. The dilution water is a fixed value: if the sulfur, the air or the strength change, the water should be found again.
- **Gas-gas exchangers as coolers and a heater.** The hot and cold interpass exchangers would add gas recycles. C1 to C4 and REHEAT carry their duties instead, and the heat they report is what the steam system and the exchangers move.
- **Solve time:** about 3 s from the saved file.

## Results

| Quantity | DWSIM | Mounaam et al. (2020) |
|---|---|---|
| Bed 1 outlet, cumulative conversion | 639 °C, 63.38 % | 643 °C, 63.43 % |
| Bed 2 outlet, cumulative conversion | 525 °C, 90.34 % | 527 °C, 89.95 % |
| Bed 3 outlet, cumulative conversion | 461 °C, 96.96 % | 462 °C, 96.54 % |
| Bed 4 outlet, overall conversion | 412 °C, 99.97 % | 404 °C, 99.97 % |
| Stack SO2 | 156 ppmv | about 140 ppmv |
| Dried air | 65.2 °C | 65.8 °C |
| Drying tower acid out | 98.34 % | 98.33 % |
| Final absorber acid out | 98.65 %, 81.5 °C | 98.67 %, 82.8 °C |
| Blower power | 8.43 MW | 8.30 MW |
| Dilution water | 28.8 m³/h | 31 m³/h |
| Burner gas | 1080 °C | 1216 °C |

**Burner temperature:** the burner gas comes out 135 K cooler than in the paper. An energy balance of a gas with 10.87 % SO2 burned from air at 128 °C gives about 1075 °C, as DWSIM does. The paper doesn't give the air temperature at the burner, so the difference can't be traced further.

**Energy:** the heat released goes 38 % to the waste heat boiler (103 MW), 28 % to the converter coolers net of the reheat (76 MW) and 34 % to the acid coolers (93 MW). The EU BREF (2007, Table 4.17) gives 37 %, 30 % and 31 % for a double contact sulfur-burning plant with 11 % SO2, plus 1.5 % in the waste gas and 0.5 % in the product.

**Towers:** IPA takes up 99.999 % of the SO3 and heats its acid from 80 to 107 °C, and it carries 62 MW of the acid heat. The towers come out 10.0 to 10.9 m in diameter at a gas velocity of 1.5 m/s.

## Limitations

- The beds sit at equilibrium. The paper's beds 2 and 3 sit about 0.4 points below it, so the case converts a little more in those beds.
- The intermediate absorber of the paper is a heat recovery tower with acid at 189 °C. The case runs it as a conventional absorber at 80 °C.
- The case doesn't have a product stripper, so the dissolved SO2 (59 mg/kg) stays in the product, while plants strip it below 30 mg/kg.

## Files

- `sulfur-burning-double-contact-sulfuric-acid-plant.dwxmz`: the DWSIM flowsheet.
- `sulfur-burning-double-contact-sulfuric-acid-plant.png`: the flowsheet.
- The flowsheet is built by `SulfuricAcidPlantTest.cs` (test argument `saplant`) in the DWSIM FluentAPI tests. The builder also closes the acid circuit, checks the sulfur balance and the published plant, and reloads the saved file.

## Confidentiality

The plant design and the operating data come from published papers and reference documents. No plant data were used.

## References

- Mounaam A., Harmen Y., Chhiti Y., Souissi A., Salouhi M., El Khouakhi M. (2020), UniSim-Design simulation and analysis of a sulphuric acid manufacturing plant with double absorption process, SIMULTECH 2020, 91-100, DOI 10.5220/0009832300910100.
- Zaker A., Fauteux-Lefebvre C., Thibault J. (2021), Modeling and simulation of an industrial sulfur dioxide converter, Processes 9, 1072, DOI 10.3390/pr9061072.
- European Commission (2007), Reference document on Best Available Techniques for the manufacture of large volume inorganic chemicals: ammonia, acids and fertilisers, chapter 4.
- EFMA (2000), Production of sulphuric acid, Best Available Techniques booklet No. 3.
- NIST-JANAF thermochemical tables, SO2(g), SO3(g) and S8(g).

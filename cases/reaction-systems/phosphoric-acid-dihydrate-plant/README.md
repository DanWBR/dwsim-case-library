# Phosphoric acid plant of 1000 t/d P2O5 on the dihydrate process with Tapira-type concentrate: digester with vacuum flash cooler, phosphogypsum filter, vacuum concentration to 54 % and fluorine recovery

**Category:** reaction-systems
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (Phosphoric Acid (H3PO4-H2O) property package, Phosphoric Acid Digester and Phosphogypsum Filter; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The Phosphoric Acid (H3PO4-H2O) property package, the Phosphoric Acid Digester and the Phosphogypsum Filter belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This case is a wet-process phosphoric acid plant of 1000 t/d P2O5 on the dihydrate (DH) process, fed with a Brazilian igneous concentrate of the Tapira type. It makes 77.2 t/h of 54 % P2O5 acid from 124.2 t/h of concentrate and 108.6 t/h of sulfuric acid (as 100 % H2SO4). The design follows the open descriptions of the process in the EFMA booklet (2000), the EU BREF (2007), the UNIDO Fertilizer Manual and AP-42, and the rock and the efficiency come from the monograph of Meis (2002) on a Brazilian DH plant:
- The digester attacks the rock with sulfuric acid and recycle acid at 78 °C, and its vacuum flash cooler removes the reaction heat by evaporating water.
- The phosphogypsum filter washes the cake in three counter-current stages. Part of the product filtrate and the return acid go back to the digester.
- The concentrator takes the 28 % acid to 54 % P2O5 under vacuum with 3 bar steam, and it releases part of the fluorine of the acid.
- The fluorine scrubber recovers that fluorine as 22 % fluorosilicic acid, and the fume scrubber treats the vent of the flash cooler.

The plant uses 2.98 t of concentrate, 2.61 t of H2SO4, 1.97 t of steam and 5.45 m³ of wash water per tonne of P2O5, and it makes 4.45 t of gypsum. These values lie in the ranges of the BREF and EFMA for DH plants, and so does the cooling water (109 m³/t at a rise of 15 K). The chemical efficiency is the 93.73 % of the best period of Meis (2002). The mass, P, Ca, S, F and Si balances close to 1e-5, and the flowsheet solves in about 1 s from the saved file.

## Process description

**Rock:** PHOSPHATE-ROCK is the concentrate of Meis (2002, Tabela 9), with 35.8 % P2O5, 51.6 % CaO, 3.7 % CO2, 1.04 % F, 1.5 % SiO2 and 1.07 % Fe2O3. The apatite is one third fluorapatite, which carries the fluorine, and two thirds hydroxyapatite. The CO2 is calcite, the silica is quartz, and the other oxides (MgO, TiO2, BaO, SrO, Al2O3) are lumped as corundum.

**Attack:** DIGESTER, a Phosphoric Acid Digester, takes the rock, the SULFURIC-ACID (98.5 %) and the RECYCLE-ACID. Calcite reacts first to gypsum and CO2, and the apatite reacts to H3PO4 and gypsum with an attack efficiency of 94.5 %, which carries the unattacked and the co-crystallised P2O5. Of the fluorine of the fluorapatite, 7 % leaves with the gas as SiF4 (5 % from the reactor and 2 % from the flash cooler, EFMA), 43 % stays in the gypsum as CaF2, and the rest forms H2SiF6 in the acid. The slurry holds 2000 m³ (4.7 h). The vacuum flash cooler keeps the slurry at 78 °C at 35.8 kPa by evaporating 39.4 t/h of water, and the block reports the gypsum/hemihydrate boundary of the liquid at 80.9 °C, so gypsum is the stable hydrate.

**Flash cooler vapour:** FLASH-COOLER-CONDENSER condenses the vapour at 40 °C, and FLASH-COOLER-SEPARATOR sends the gas to FUME-SCRUBBER, a Conversion Reactor that hydrolyses the SiF4 to H2SiF6 and silica with FUME-SCRUBBER-WATER.

**Filtration:** PHOSPHOGYPSUM-FILTER separates the SLURRY into the PRODUCT-FILTRATE, the RETURN-ACID and the PHOSPHOGYPSUM. The WASH-WATER (227 t/h at 60 °C, 1.13 t per t of dry cake) enters the last of three counter-current stages, and the cake keeps 25 % liquid. FILTRATE-SPLITTER returns 56.3 % of the product filtrate, which with the return acid makes the recycle acid and sets 33 % solids in the slurry. The cake takes 0.81 % of the P2O5 dissolved as soluble P2O5. With 7 t of P2O5 produced per m² and day (UNIDO), the filter has 143 m².

**Concentration:** CONCENTRATOR-VALVE takes the 28 % acid (ACID-28) down to 0.19 bar. CONCENTRATOR, a Conversion Reactor at its outlet temperature with the 3 bar steam as its energy stream (Q-CONCENTRATOR), evaporates 71.7 t/h of water and makes 54 % acid at 91.7 °C. In the same reactor, 70 % of the H2SiF6 of the acid decomposes to SiF4 and HF, which leave with the vapour. PRODUCT-COOLER takes the product acid to 45 °C.

**Fluorine recovery:** FLUORINE-SCRUBBER, a Conversion Reactor, absorbs the SiF4 and the HF of the concentrator vapour into SCRUBBER-WATER as 22 % fluorosilicic acid (FLUORINE-SCRUBBER-LIQUID). BAROMETRIC-CONDENSER condenses the water vapour at 40 °C.

![The flowsheet, as DWSIM draws it](phosphoric-acid-dihydrate-plant.png)

## Feed and operating conditions

| Item | Value | Unit | Notes |
|---|---|---|---|
| Concentrate | 124.2 | t/h | Tapira type (Meis 2002 Tabela 9), set for 1000 t/d of P2O5 |
| Sulfuric acid | 110.3 (98.5 %) | t/h | set for 2.0 % free H2SO4 in the reactor liquid |
| Reactor | 78 °C, 2000 m³ | | UNIDO Table 3: 78 to 85 °C for DH |
| Reactor liquid | 28.0 % P2O5, 2.0 % free H2SO4 | wt % | EFMA 26 to 32 %, UNIDO 1.5 to 2 % |
| Slurry solids | 33 | wt % | UNIDO 30 to 35 % |
| Attack efficiency | 94.5 | % | gives the chemical efficiency of 93.73 % of Meis (2002) |
| Fluorine split in the reactor | 7 % to the gas, 43 % to the gypsum | | EFMA p. 24 |
| Wash water | 227, at 60 °C | t/h | set for 28 % P2O5 in the reactor liquid |
| Filter | 3 counter-current stages, 25 % cake moisture | | moisture to be checked |
| Concentrator | 0.19 bar, 91.7 °C, 54 % P2O5 | | |
| H2SiF6 released in the concentrator | 70 | % | EFMA: 35 % of the rock fluorine to the concentrator vapour |
| Fluorosilicic acid | 22 | wt % | EFMA 20 to 25 % |

## Thermodynamics

- **Property package:** Phosphoric Acid (H3PO4-H2O), a DWSIM Patreon package, for every stream.
- **Liquid:** a binary NRTL of water and H3PO4, fitted to the water pressures of Farr, the boiling points of Li (2017) and Lang et al. (2014), the NBS 1982 heats of solution and the specific heats of the PCS bulletin. The free H2SO4 counts as H3PO4, H2SiF6 is a non-volatile solute, and CO2, HF and SiF4 follow Henry's law or their vapour pressure. The water pressure is IAPWS-IF97.
- **Solids:** the apatites, gypsum, calcite, fluorite, quartz and the oxides stay solid. The digester does the chemistry.
- **Enthalpy:** liquid water (JANAF), liquid H3PO4 and H2SO4 (NBS 1982) and the excess enthalpy of the NRTL. The reaction heats follow from the NBS 1982 formation enthalpies of the apatites, gypsum and the acids.
- **Density and viscosity:** the tables of the PCS bulletin.

## Tuning and convergence notes

- **Built from Python.** The case was built with the FluentAPI from Python. The recycle acid was a tear, and successive substitution closed it in about 30 solves of 0.1 s.
- **Four inputs at once.** The rock, the sulfuric acid, the wash water and the filtrate recycle set the production, the free acid, the strength of the reactor liquid and the solids. They act on one another through the recycle, so a Newton step on all four, with a Jacobian by differences, found them in three passes. The concentrator temperature and the scrubber water sit downstream of the loop and were adjusted after it.
- **Fixed in the saved case.** The four inputs, the concentrator temperature and the scrubber water keep the values the passes found. If the rock, the production or the reactor targets change, they have to be found again.
- **Recycle block.** R-RECYCLE-ACID (Wegstein) closes the loop in DWSIM, and the case solves in about 1 s.

## Results

| Quantity | DWSIM | Reference |
|---|---|---|
| P2O5 production | 1000 t/d | design |
| Product acid | 54.0 % P2O5, 3.9 % free H2SO4 | 52 to 54 % merchant acid (EFMA, UNIDO) |
| Chemical efficiency | 93.73 % | 93.73 % (Meis 2002, best period of 2001) |
| Concentrate per t of P2O5 | 2.98 t | 2.98 t (Meis 2002 at 93.73 % efficiency); 2.6 to 3.3 t (BREF) |
| H2SO4 per t of P2O5 | 2.61 t | 2.4 to 2.9 t (BREF Table 5.5); 2.69 t by the CaO of the rock |
| Gypsum per t of P2O5 | 4.45 t | 4 to 5 t (BREF); 4.72 t by the CaO of the rock |
| CO2 per t of P2O5 | 110 kg | about 110 kg (Meis 2002) |
| Wash water per t of P2O5 | 5.45 m³ | 4 to 7 m³ (EFMA), 3.6 to 4 m³ (BREF), without the scrubbers |
| Steam per t of P2O5 | 1.97 t | about 2 t (UNIDO), 1.9 to 2.4 t (BREF) |
| Cooling water at 15 K | 109 m³/t | 100 to 150 m³/t (EFMA), 110 to 120 m³/t (BREF) |
| Fluorine to the concentrator vapour | 36.6 % of the rock F | 35 % (EFMA), 20 to 40 % (AP-42) |
| Fluorine in the product acid | 14.2 % of the rock F | 15 % (EFMA) |

**H2SO4 and gypsum:** the CaO balance turns all the CaO of the rock into gypsum. In the plant, the apatite that doesn't react and the CaF2 of the cake don't take acid, so the H2SO4 is 3.1 % lower and the gypsum is 5.7 % lower than that balance.

**Fluorine:** the rock carries 31.0 kg of fluorine per tonne of P2O5. The product acid keeps 14.2 % of it, the gypsum 46.5 %, the fluorosilicic acid 32.1 %, the fume scrubber liquor 2.3 % and the condensates 4.9 %. The fluorosilicic acid is 12.6 kg/t as 100 %, below the 20 to 30 kg/t of EFMA, because EFMA refers to sedimentary rock with 3 to 4 % F and this rock holds 1.04 %.

**Cooling water:** the flash cooler condenser takes 27.6 MW, the barometric condenser 49.6 MW and the product cooler 2.1 MW, which is 6.85 GJ per t of P2O5. EFMA doesn't state the rise of its cooling water, so the case takes cooling tower water from 30 to 45 °C, which the barometric condensers allow because they condense at 59 °C and 73 °C. With that rise the plant needs 109 m³/t, and at a rise of 10 K it would need 164 m³/t. The flash cooler removes 2.20 GJ per t of P2O5 against 1.69 GJ/t in UNIDO, because this rock is two thirds hydroxyapatite and holds 8.4 % calcite, which both release more heat than fluorapatite.

## Limitations

- The case doesn't model the rock grinding, the agitators, the filter vacuum and the pumps, which take the 120 to 180 kWh/t of the BREF.
- Fe, Al and Mg of the rock don't dissolve, so the acid doesn't carry the sludge of a real 54 % acid, and the case doesn't have a clarifier.
- The share of the H2SiF6 that the concentrator releases (70 %) is an input, because the package doesn't have HF and SiF4 pressures over the acid.
- The cake moisture (25 %) and the filtration rate (7 t/(m² d), which UNIDO gives for hemihydrate) are to be checked.
- The reactor is one well-mixed tank. The case doesn't model the attack and digestion compartments or the slurry circulation through the flash cooler.

## Files

- `phosphoric-acid-dihydrate-plant.dwxmz`: the DWSIM flowsheet.
- `phosphoric-acid-dihydrate-plant.png`: the flowsheet.
- The flowsheet is built by `build_plant.py` in the fertilizers validation of the DWSIM Patreon sources (phase F). The script converges the loop, runs the checks against Meis, the BREF, EFMA, UNIDO and AP-42, and reloads the saved file.

## Confidentiality

The plant design and the operating data come from published reference documents and an academic monograph. No plant data were used.

## References

- European Commission (2007), Reference document on Best Available Techniques for the manufacture of large volume inorganic chemicals: ammonia, acids and fertilisers, chapter 5 (phosphoric acid).
- EFMA (2000), Production of phosphoric acid, Best Available Techniques booklet No. 4.
- UNIDO (about 1992), Fertilizer Manual, Section XIII: Phosphoric acid.
- US EPA (1995), AP-42, Section 8.9: Phosphoric acid.
- Meis C.T.L. (2002), Caracterização de concentrados de apatita visando a otimização da produção de ácido fosfórico, undergraduate monograph TF-04/2002, IGc-USP.
- Wagman D.D. et al. (1982), The NBS tables of chemical thermodynamic properties, Journal of Physical and Chemical Reference Data 11, supplement 2.
- Li (2017) and Lang et al. (2014), boiling points of phosphoric acid solutions; Farr (1966), water vapour pressures over phosphoric acid.

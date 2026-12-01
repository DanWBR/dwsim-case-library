# Green ethylene plant, 200 kt/y from hydrous ethanol: four adiabatic dehydration beds, quench, compression, caustic wash, drying and C2 splitter

**Category:** reaction-systems
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (Ethanol Dehydration Reactor, Caustic Wash Tower)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement:** The Ethanol Dehydration Reactor and the Caustic Wash Tower belong to DWSIM Patreon. The file opens anywhere, but it only solves where they are licensed.

## Summary

A green ethylene plant of 200 kt/y (25 t/h over 8000 h/y) that dehydrates hydrous ethanol over alumina, the route of the Brazilian bio-polyethylene. Four adiabatic beds with furnaces convert 99.6 % of the ethanol with a molar ethylene yield of 98.5 %. The recovery and purification section makes 25.19 t/h of polymer-grade ethylene at 99.994 mol %, with 54 ppm of ethane, 4.6 ppm of hydrogen and 0.9 ppm of CO2. The plant takes 1.676 t of anhydrous ethanol per t of ethylene, against the 1.687 t/t of the 200 kt/y simulation of Maia (2020), and recovers 99.5 % of the ethylene that leaves the reactors (Maia: 98.97 %). The file solves in about 2 s.

## Process description

**Feed:** HYDROUS-ETHANOL brings 45.4 t/h of ethanol at 93 wt %, with 0.02 mol % of 1-propanol from the fusel oil. FEED-VAPORIZER vaporizes it at 5 bar and heats it to 250 C. ETHANOL-SPLIT-1 and ETHANOL-SPLIT-2 share it over the four beds in the proportions of Maia (2020): 10.75, 17.24, 27.65 and 44.35 %. The volume of gas grows by 60 % from bed to bed.

**Reactors:** MP-STEAM brings 2.6 kg of medium pressure steam per kg of the ethanol stream of bed 1, and only bed 1 takes steam. FURNACE-1 to FURNACE-4 heat the gas to 475 C before each bed. Each bed takes the effluent of the bed before it with its share of fresh ethanol. BED-1 to BED-4 are Ethanol Dehydration Reactors with these settings:
- the kinetics of Ovchinnikova et al. (2023), with the effectiveness factor of 3 x 5.5 mm alumina cylinders;
- LHSV 0.15 h-1, the low end of the 0.15 to 0.5 h-1 of industrial beds, in vessels of 6.5 m;
- the by-product activity of steam-diluted beds, 0.1.

Each bed cools by 117 to 135 K, because the dehydration takes 46 kJ/mol, and leaves at 340 to 358 C.

**Recovery:** EFFLUENT-BOILER raises steam from the effluent down to 160 C. QUENCH-COOLER and QUENCH-DRUM condense the water, most of the unreacted ethanol and part of the oxygenates at 40 C and 1.9 bar. K-1, K-2 and K-3 compress the crude ethylene to 4.81, 10.98 and 21.77 bar, the stage pressures of Maia (2020), at 78 % adiabatic efficiency. IC-1 to IC-3 cool the gas to 32 C after each stage, and KO-1 to KO-3 drain the condensate.

**Caustic wash and drying:** CAUSTIC-TOWER, a Caustic Wash Tower with 6 stages at 70 % efficiency, takes the CO2 from 1832 to 1.3 ppm (mass) with 10 wt % caustic. The NaOH is 3 times the 2 mol per mol of CO2, the margin of the Maia tower. MOLECULAR-SIEVE, a Zeolite Adsorber in temperature swing mode, dries the gas on 3A zeolite with the water isotherm of Simo et al. (2009): 9.2 t of 3A in two beds, a 24 h cycle and regeneration at 250 C, twice the adsorbent that the equilibrium capacity needs. 3A doesn't take ethanol, so the 154 kg/h of ethanol that the quench leaves in the gas go on to the C2 splitter bottoms.

**Purification:** FEED-CHILLER chills the dry gas to -30 C, and FEED-VALVE lets it down to 18.4 bar. C2-SPLITTER has 80 stages, the feed on stage 42 and the top at 17.1 bar (Maia Table F.8). Its condenser runs at total reflux and vents the hydrogen with 70 kg/h of ethylene. The polymer-grade ethylene leaves as a liquid side draw from stage 8, below a pasteurization section where the rising vapour strips the hydrogen. Ethane, propylene, butenes and the oxygenates leave at the bottom with 0.25 % of the ethylene. PRODUCT-CHILLER and STORAGE-VALVE take the ethylene to the storage at -101 C and 1.2 bar.

![The flowsheet, as DWSIM draws it](green-ethylene-from-hydrous-ethanol-plant.png)

## Feed and operating conditions

| Item | Value | Unit | Notes |
|---|---|---|---|
| Hydrous ethanol | 45.42 | t/h | 93 wt %, 42.23 t/h of anhydrous ethanol (Maia 2020: 45.6 t/h at 92.5 wt %) |
| C3 alcohols | 0.02 | mol % | as 1-propanol; bioethanol has 0.001 to 0.03 mol % (Ovchinnikova 2023) |
| Ethanol split to the beds | 10.75 / 17.24 / 27.65 / 44.35 | % | Maia (2020), Table F.1 |
| Steam to bed 1 | 2.6 | kg/kg | of the ethanol stream to bed 1 (12.7 t/h) |
| Bed inlet temperature | 475 | C | furnaces, pressure drops 0.3, 0.5, 0.8 and 1.3 bar (Maia Table F.2) |
| Space velocity | 0.15 | h-1 (LHSV) | 179 t of alumina in four beds of 6.5 m |
| Quench | 40 | C | 1.9 bar |
| Compressor stages | 4.81 / 10.98 / 21.77 | bar | Maia (2020), Table F.5; intercoolers at 32 C |
| Caustic tower | 6 stages, 70 % | | NaOH at 3 times the stoichiometric amount, 10 wt % |
| C2 splitter | 80 stages, feed 42, side draw 8 | | top 17.1 bar, 2.5 bar of pressure drop, internal reflux 4 times the product |

## Thermodynamics

- **Property package:** Peng-Robinson for every stream and block, with the DWSIM kij of ethylene with ethane, hydrogen and CO2.
- **Reactor energy balance:** The Ethanol Dehydration Reactor integrates the beds with the formation enthalpies and the ideal gas heat capacities of the package. It then writes its outlet on the energy balance of the package, so that the flowsheet balance closes.
- **Liquid chemistry of the caustic tower:** The Caustic Wash Tower computes the speciation of the caustic with the equilibrium constants of the USGS PHREEQC database and the Extended UNIQUAC activities of the Thomsen (1997) parameters. The gas stays on Peng-Robinson.
- **Compounds:** ethanol, water, ethylene, diethyl ether, acetaldehyde, hydrogen, 1-butene (standing for the butenes), carbon dioxide, ethane, 1-propanol and propylene from the DWSIM databases; Sodium Hydroxide, Sodium Carbonate and Sodium Bicarbonate from the electrolyte database for the caustic.

## Results

| Quantity | This case | Reference |
|---|---|---|
| Ethanol conversion of the train | 99.62 % | 99.86 % (Maia 2020, Table F.3) |
| Molar ethylene yield of the train | 98.49 % | 98.49 % (Maia 2020, Table F.3) |
| Bed outlet temperatures | 358, 350, 344, 340 C | above 310 C; up to 100 K of drop per bed (Maia 2020) |
| Polymer-grade ethylene | 25.19 t/h | 25.00 t/h (Maia 2020) |
| Ethylene / ethane / hydrogen / CO2 | 99.994 % / 54 / 4.6 / 0.9 ppm mol | at least 99.9 % / at most 900 / 20 / 3 ppm (polymer grade, Maia 2020 p. 224) |
| Anhydrous ethanol per t of ethylene | 1.676 t/t | 1.687 t/t (Maia 2020); 1.642 t/t stoichiometric |
| Hydrous ethanol per t of ethylene | 1.803 t/t at 93 wt % | 1.824 t/t at 92.5 wt % (Maia 2020) |
| Ethylene recovery after the reactors | 99.47 % | 98.97 % (Maia 2020) |
| Compressor power | 2.27 MW | 2.72 MW of electricity for the whole plant (Maia 2020) |
| Steam to bed 1 | 0.50 t per t of ethylene | |
| C2 splitter condenser | 10.2 MW | 9.4 MW of refrigeration at -65 C (Maia 2020) |
| NaOH | 259 kg/h (0.010 t/t) | 103 kg/h (0.004 t/t) for 756 ppm of CO2 (Maia 2020) |

**Ethylene recovery:** The case recovers more of the ethylene than Maia, mainly because the split, the vent and the bottoms are set directly. Maia's C2 splitter sends 0.25 % of the ethylene to the bottom, as here, but its second column recompresses its overhead.

**Caustic:** The crude ethylene carries 1832 ppm of CO2 (mass), against the 756 ppm of Maia and the 200 to 1000 ppm v of the review in the same thesis. The by-product rates of the beds reform more acetaldehyde into CO2 and hydrogen than Maia's industrial model does, so the tower takes more NaOH and one more stage.

## Tuning and convergence notes

- **Fixed by the build script:** The column specifications (the bottoms flow with 0.25 % of the ethylene, the side draw and the 3 kmol/h vent), the NaOH flow and the size of the sieve beds come from the build script. The water isotherm was measured at 100 to 200 C, so at the 33 C of the gas it is extrapolated. The file keeps their values, so they don't follow a change of the feed by themselves.
- **Hydrogen in the C2 splitter:** With a K of about 30 at the top (-32 C, 17 bar), the hydrogen stays in the liquid. A vent from a partial condenser therefore can't take it out of a liquid distillate: the distillate kept 514 ppm. The side draw below the top holds it at 4.6 ppm.
- **Column solver:** The C2 splitter uses the bubble point method (Wang-Henke). Naphtali-Sandholm didn't converge with the total reflux and the side draw.
- **Quench package:** Modified UNIFAC (NIST) fits the oxygenates in water better (phase A of the validation). In this flowsheet, however, its enthalpies don't combine with the Peng-Robinson streams: the quench cooler came out at 0.7 MW instead of 25.5 MW. The quench therefore stays on Peng-Robinson. The quench leaves more ethanol and acetaldehyde in the gas, and the knock-out drums, the molecular sieve and the C2 splitter bottoms take them out.
- **Feed chiller:** At -30 C and 21.5 bar part of the ethylene condenses, so the chiller takes 3.1 MW. Maia cools to -20 C and expands the feed by 1 bar instead.

## References

- Maia, J.G.S.S. (2020). Doctoral thesis, PEQ/COPPE/UFRJ: modelling of an industrial ethanol dehydration plant and a 200 kt/y simulation (Tables 5.28, 5.29, F.1 to F.9).
- Ovchinnikova, E.V., Banzaraktsaeva, S.P., Kovgan, M.A., Chumachenko, V.A. (2023). Catalysts 13, 509. Kinetics of alumina-catalysed bioethanol dehydration with C3-alcohol impurities.
- US 4,232,179 (1980). Process for preparing ethene: adiabatic beds with steam as the heat carrier.
- Plummer, L.N., Busenberg, E. (1982). Geochimica et Cosmochimica Acta 46, DOI 10.1016/0016-7037(82)90056-4; USGS PHREEQC database (phreeqc.dat).
- Thomsen, K. (1997). PhD thesis, Technical University of Denmark: the Extended UNIQUAC parameters of the Plus electrolyte package.

# Urea plant of 2000 t/d on the CO2 stripping loop: pool condenser, reactor, HP stripper and scrubber, LP recirculation, vacuum evaporation, prilling and condensate desorber

**Category:** reaction-systems
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (Urea (Synthesis Loop) and Urea (Recirculation and Finishing) property packages, Urea Reactor, Urea Stripper and Prill Tower; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The two urea property packages, the Urea Reactor, the Urea Stripper and the Prill Tower belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This case is a urea plant of 2000 t/d on the CO2 stripping process, with the synthesis loop at 140 bar. It makes 1993 t/d of prills from 47.3 t/h of NH3 and 61.2 t/h of CO2. The design follows the open descriptions of the process in the EFMA booklet (2000), the EU BREF (2007) and the patents EP 0 435 008, US 5,273,623 and US 4,390,483:
- The fresh CO2 strips the reactor effluent in the HP stripper, which 20 bar steam heats.
- The stripper gas, the fresh NH3 and the carbamate from the HP scrubber condense in the pool condenser, which forms part of the urea and raises LP steam. The reactor finishes the reaction.
- The stripped solution goes down to 4 bar, where the LP section decomposes the rest of the carbamate and returns it to the HP scrubber as LP carbamate.
- Two vacuum evaporators make a 99.8 % melt, and the prill tower turns it into prills.
- The desorber strips the NH3 and CO2 out of the process condensate and sends them back to the LP section.

The reactor feed has N/C 2.95 and H/C 0.40, and the reactor converts 62.5 % of the CO2 at 187 °C. The plant uses 569 kg of NH3 and 737 kg of CO2 per tonne of urea, 0.63 t of net steam, 65 m³ of cooling water and 93 kWh of electricity. These values lie in the ranges of the BREF for stripping plants. The mass, nitrogen and carbon balances close to 1e-4. The whole flowsheet, with its five recycles, solves in about 100 s from the saved file.

## Process description

**CO2 compression:** FRESH-CO2 carries the air that passivates the stainless steel of the loop (0.6 % O2 per mol of CO2). CO2-COMPRESSOR-1 to -4 compress it to 140 bar with an adiabatic efficiency of 75 %, Three intercoolers cool it between the stages, and CO2-AFTERCOOLER brings it to 120 °C, the temperature at which the CO2 enters the bottom of a Stamicarbon stripper (Cicchinelli and Saidane 2026).

**HP stripper:** HP-STRIPPER, a Urea Stripper with 8 equilibrium stages, takes the REACTOR-EFFLUENT at the top and the CO2 at the bottom. The 20 bar steam can give at most 930 kg per tonne of urea (EP 0 435 008), and the heat follows the temperature difference between the steam and the liquid, as in a falling film. The middle stages approach the steam temperature, so 729 kg/t of steam actually condense. The liquid peaks at 208 °C on the sixth stage, and the cold CO2 cools the two stages below it. The stripper strips 85 % of the NH3, and the STRIPPED-SOLUTION leaves at 200 °C with 58.9 % urea.

**Pool condenser and reactor:** NH3-PUMP and NH3-PREHEATER bring the FRESH-NH3 to 140 bar, and NH3-EJECTOR drives the HP carbamate with it. The STRIPPER-GAS, the NH3 and the HP carbamate meet in POOL-CONDENSER, a Urea Reactor held at 167 °C, whose heat raises 4.5 bar steam. With 150 m³ of liquid, the pool condenser converts 39.5 % of the CO2, which is 63 % of its equilibrium (the BREF gives up to 60 %). REACTOR, an adiabatic Urea Reactor of 120 m³, finishes the reaction at 187 °C in 24.8 min of liquid residence. Its outlet is at 96 % of the equilibrium conversion.

**HP scrubber:** the REACTOR-OFF-GAS and the LP carbamate meet in HP-SCRUBBER, which cools them to 120 °C with tempered water. The liquid returns as the HP-CARBAMATE. The inerts leave through HP-VENT-VALVE to LP-ABSORBER, so the NH3 they carry comes back with the LP carbamate.

**LP recirculation:** LP-LETDOWN takes the stripped solution down to 4 bar. LP-HEATER heats it to 135 °C, and LP-SEPARATOR splits the gas from the solution. LP-RECTIFIER cools the gas to 112 °C, and LP-RECTIFIER-DRUM returns the condensed water as LP-REFLUX. In LP-ABSORBER the gas meets the ABSORBENT-WATER, the desorber gas and the HP vent. LP-CARBAMATE-CONDENSER condenses them at 60 °C, and CARBAMATE-PUMP sends the LP carbamate back to the HP scrubber. The solution that leaves the LP section keeps 1.35 % NH3 and 1.26 % CO2.

**Evaporation:** EVAPORATOR-1 concentrates the solution at 0.35 bar and 128 °C, and EVAPORATOR-2 makes the melt at 0.03 bar and 140 °C (US 5,273,623). EV1-CONDENSER and EV2-CONDENSER condense the vapours into the PROCESS-CONDENSATE.

**Prilling:** MELT-PUMP sends the melt to PRILL-TOWER, where 15 m³ of air per kg of melt (US 4,390,483) freeze and cool it to prills at 60 °C.

**Condensate desorber:** CONDENSATE-PUMP and DESORBER-PREHEATER bring the condensate and the desorber reflux to 110 °C. DESORBER, a Urea Stripper with 15 bubble-point stages, strips them with live LP steam. DESORBER-CONDENSER cools the overhead to 115 °C, DESORBER-REFLUX-DRUM sends its gas to LP-ABSORBER, and the liquid returns as DESORBER-REFLUX.

![The flowsheet, as DWSIM draws it](urea-co2-stripping-plant.png)

## Feed and operating conditions

| Item | Value | Unit | Notes |
|---|---|---|---|
| Fresh NH3 | 47.4 | t/h | set by the passes so that the NH3 that leaves is replaced |
| Fresh CO2 | 61.2 | t/h | 1.002 mol per mol of urea, with passivation air |
| Synthesis pressure | 140 | bar | BREF, EFMA |
| Reactor feed N/C and H/C | 2.95 and 0.40 | mol/mol | EFMA 2.95, EP 0 435 008 0.4 |
| HP stripper steam | at most 930, at 20 bar | kg/t | EP 0 435 008 |
| Pool condenser | 167 °C, 150 m³ | | design assumption |
| Reactor | 120 m³, adiabatic | | |
| HP scrubber gas outlet | 120 | °C | |
| LP section | 4 bar, 135 °C, rectifier 112 °C | | BREF 3 to 4.5 bar |
| LP carbamate condenser | 60 | °C | |
| Absorbent water | 0.14 | mol per mol of urea | set for H/C 0.40 |
| Evaporators | 0.35 bar and 128 °C; 0.03 bar and 140 °C | | US 5,273,623 |
| Prill tower | 15 m³ of air per kg of melt, prills at 60 °C | | US 4,390,483 |
| Desorber | 15 stages, 0.15 kg of steam per kg of condensate plus 3 kg per kg of NH3 and CO2, reflux at 115 °C | | design assumption |

## Thermodynamics

- **Property packages:** Urea (Synthesis Loop) for the loop at 140 bar, and Urea (Recirculation and Finishing) for the LP section, the evaporators, the prill tower and the desorber. Both are DWSIM Patreon packages.
- **Why these packages:** the streams carry NH3, CO2, water, urea and biuret as apparent compounds, and the packages speciate the liquid into ammonium carbamate, bicarbonate and carbonate. The phase split, the heats of carbamate formation and of urea formation, and the boiling of the synthesis liquid then follow from the chemistry.
- **Synthesis Loop:** a UNIQUAC model of the Isla and Irazoqui type, with five constant shifts calibrated on the published reactor and pool condenser conditions.
- **Recirculation and Finishing:** the Extended UNIQUAC of Darde (2011) for NH3-CO2-water, with urea and biuret added. Urea crystallizes when the liquid saturates, which the prill tower uses.
- **Flash:** both packages have their own flash, with stability tests, because DWSIM's general flash put urea into the vapour.

## Tuning and convergence notes

- **Loops solved in Python first.** The case was built with the FluentAPI from Python. The five loops (stripper gas, HP carbamate, LP reflux, desorber reflux and HP vent) were iterated as tears until they changed by less than 1 % per pass, and then five recycle blocks (R-STRIPPER-GAS, R-HP-CARBAMATE, R-LP-REFLUX, R-DESORBER-REFLUX and R-HP-VENT, Wegstein) closed them in DWSIM.
- **NH3 balance.** At steady state the fresh NH3 equals the NH3 that leaves, so the excess NH3 that circulates in the loop is a free inventory. The passes set the fresh NH3 from the exits and held N/C 2.95 by correcting the NH3 of the stripper gas tear. The values are fixed in the saved case: if the production, the CO2 or the losses change, the fresh NH3 should be found again.
- **Pool condenser volume.** The loop has two steady states. If the pool condenser forms too little urea, uncondensed gas circulates, and the loop falls on a branch of low conversion. With 150 m³ the pool condenser reaches 63 % of equilibrium and holds the loop on the branch of the plants.
- **Water.** The absorbent water and the rectifier temperature set the water of the loop (H/C 0.40). They were adjusted in the passes and then fixed at 0.14 mol per mol of urea and 112 °C.
- **Solve time:** about 100 s from the saved file. After the reload the plant gives 1977 t/d against the 1993 t/d it was built with, because the recycles converge within their tolerance.

## Results

| Quantity | DWSIM | Reference |
|---|---|---|
| Urea production | 1993 t/d | 2000 t/d (design) |
| Melt, urea and biuret | 99.77 wt % | 99.7 % (EFMA), 99.5 to 99.8 % (US 5,273,623) |
| Biuret in the prills | 0.67 wt % | below 1 % |
| Nitrogen in the prills | 46.55 wt % | 46 % (fertilizer grade) |
| Reactor outlet | 187 °C | 180 to 185 °C (EFMA), 183 °C (EP 0 435 008), 185 °C (BREF) |
| CO2 conversion at the reactor outlet | 62.5 % | 60 % (EFMA), 57 % (EP 0 435 008) |
| NH3 per t of urea | 569 kg | 564 to 570 kg (BREF Table 8.3) |
| CO2 per t of urea | 737 kg | 730 to 750 kg (BREF Table 8.3) |
| Net steam import | 0.63 t/t | 0.57 to 0.95 t/t (BREF Table 8.5) |
| Cooling water at 10 K | 65 m³/t | 51 to 80 m³/t (BREF Table 8.4) |
| Electricity, compressor and pumps | 93 kWh/t | 110 to 115 kWh/t with fans and drives (BREF Table 8.6) |
| HP stripper bottom | 200 °C | 172 to 175 °C (Stamicarbon, BC Insight problem 32) |

**Steam:** the HP stripper takes 60.5 t/h of 20 bar steam, the LP heater and the evaporators take 42.5 t/h of LP steam, and the desorber takes 13.9 t/h of live LP steam. The pool condenser raises 65.0 t/h of 4.5 bar steam, which covers most of the LP demand.

**NH3 losses:** 4.0 kg of NH3 per tonne of urea leave with the LP vent (160 kg/h of NH3), the prill tower exhaust and the treated condensate. Urea and biuret count as NH3 in this figure.

**Electricity:** the CO2 compressor takes 7.2 MW, the NH3 pump 0.40 MW and the carbamate pump 0.17 MW. The case doesn't model the prill tower fans or the cooling water pumps, so its electricity lies below the BREF figure.

## Limitations

- The stripper, the LP section and the desorber use equilibrium stages. In a real stripper the cold CO2 cools the film in the last metres of tube, but an equilibrium stage brings the gas and the liquid to one temperature and still gets its share of the steam, so the HP stripper bottom (200 °C) runs about 25 K hotter than the 172 to 175 °C of Stamicarbon CO2 strippers.
- The LP vent loses 160 kg/h of NH3, because the case doesn't have an LP scrubber after the LP carbamate condenser.
- The case doesn't model the hydrolyser of the process condensate, so the urea of the condensate leaves with the treated water.
- The pool condenser temperature, the rectifier and desorber reflux temperatures and the desorber steam are design assumptions, since the open sources don't give them.
- The Recirculation and Finishing package isn't validated against VLE of dilute NH3 and CO2 over concentrated urea solutions, because the open sources don't give such data.
- The urea of the melt doesn't hydrolyse, and the biuret follows the rate law of Shen (1959), which doesn't include the NH3 that holds biuret back in the synthesis.

## Files

- `urea-co2-stripping-plant.dwxmz`: the DWSIM flowsheet.
- `urea-co2-stripping-plant.png`: the flowsheet.
- The flowsheet is built by `build_plant.py` in the fertilizers validation of the DWSIM Patreon sources (phase D). The script iterates the loops, closes them with the recycle blocks, runs the checks against the BREF and the patents, and reloads the saved file.

## Confidentiality

The plant design and the operating data come from published patents and reference documents. No plant data were used.

## References

- European Commission (2007), Reference document on Best Available Techniques for the manufacture of large volume inorganic chemicals: ammonia, acids and fertilisers, chapter 8 (urea and UAN).
- EFMA (2000), Production of urea and urea ammonium nitrate, Best Available Techniques booklet No. 5.
- EP 0 435 008 B1 (1997), process and plant for urea production (CO2 stripping, 930 kg of 20 bar steam per tonne of urea).
- Cicchinelli S., Saidane N. (2026), Stamicarbon HP stripper for thermal stripping plants, Stamicarbon Symposium (temperature profile of a CO2 stripper, CO2 at about 120 °C).
- BC Insight (2015), Problem No. 32: temperature drop at the bottom outlet of an HP stripper (172 to 175 °C at the bottom of a Stamicarbon CO2 stripper).
- US 5,273,623 (1993), concentration of urea solutions under vacuum (final evaporator, 1000 t/d example balance).
- US 4,390,483 (1983), urea prills (52 m prilling tower, melt and air flows).
- Isla M.A., Irazoqui H.A. (1993), Industrial and Engineering Chemistry Research 32, 2662 (urea synthesis thermodynamics), with the parameters as given by Santos (2013).
- Darde V. (2011), PhD thesis on CO2 capture with aqueous ammonia, Technical University of Denmark (Extended UNIQUAC parameters of NH3-CO2-H2O).
- Kummel et al. (1981), carbamate dehydration rate, and Shen (1959), biuret formation rate, both as given by Santos (2013).

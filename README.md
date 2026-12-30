# DWSIM Case Library

**English** | [Português](README.pt-BR.md)

A community collection of real industrial process cases modeled in [DWSIM](https://dwsim.org): crude distillation, hydrotreating, gas processing, separation and reaction systems, and more. Each case documents the process, the thermodynamic choices, the tuning and convergence tips, and, where allowed, a comparison against plant or commercial-software data and the DWSIM flowsheet file itself.

The goal is simple: shorten the learning curve for new users and show what DWSIM can do on industrial problems, using examples contributed by engineers who actually run these processes.

## What belongs here

- Process cases with enough context that another engineer can reproduce them.
- Thermodynamic package choices and the reasoning behind them.
- Practical tuning and convergence notes (initial estimates, solver settings, what to watch out for).
- Optional: the DWSIM flowsheet file (`.dwxmz`).
- Cases that need the DWSIM Patreon Edition (the Pipe Network, the electrolyte, CCUS or ionic liquid property packages, Operator Training and the other Patreon components). The open-source DWSIM marks them in its Case Library tab, so its users know the case will not open there. See [Cases that use the DWSIM Patreon Edition](CONTRIBUTING.md#cases-that-use-the-dwsim-patreon-edition).
- Optional: a comparison of DWSIM results against plant data or another simulator, **only when you are allowed to publish that comparison** (see [Confidentiality and licensing](#confidentiality-and-licensing)).

## What does not belong here

- Confidential or proprietary plant data you do not have the right to publish.
- Benchmark comparisons that a commercial tool's license forbids you from publishing.
- Personal data of any kind.
- Support questions. Use [DWSIM Discussions](https://github.com/DanWBR/dwsim10/discussions) for those.

## Browse the cases

| Category | Folder | Examples |
|---|---|---|
| Crude and vacuum distillation | [`cases/crude-distillation`](cases/crude-distillation) | atmospheric crude unit, vacuum tower |
| Refining conversion | [`cases/refining-conversion`](cases/refining-conversion) | FCC, reforming, coking, alkylation |
| Hydrotreating and hydrocracking | [`cases/hydrotreating`](cases/hydrotreating) | diesel HDS, naphtha hydrotreater |
| Gas processing | [`cases/gas-processing`](cases/gas-processing) | dehydration, amine sweetening, NGL recovery |
| Carbon capture and utilization | [`cases/carbon-capture`](cases/carbon-capture) | amine CO2 capture, CO2 transport and storage |
| Separation processes | [`cases/separation-processes`](cases/separation-processes) | distillation, absorption, extraction |
| Reaction systems | [`cases/reaction-systems`](cases/reaction-systems) | reactors, kinetics, equilibrium |
| Bioprocesses | [`cases/bioprocesses`](cases/bioprocesses) | anaerobic digestion, fermentation, biogas, wastewater treatment |
| Electrolytes and aqueous systems | [`cases/electrolytes-and-aqueous`](cases/electrolytes-and-aqueous) | sour water, acid gas, brines, seawater |
| Clean energy | [`cases/clean-energy`](cases/clean-energy) | fuel cells, electrolyzers, hydrogen |
| Fluid flow and piping | [`cases/fluid-flow-and-piping`](cases/fluid-flow-and-piping) | pipe networks, hydraulics, relief |
| Heat integration and utilities | [`cases/heat-integration-utilities`](cases/heat-integration-utilities) | exchanger networks, fired heaters, chillers, steam |
| Operator training | [`cases/operator-training`](cases/operator-training) | dynamic plants with alarms, interlocks, operator screens and scored scenarios for the Operator Training Simulator |
| Digital twin | [`cases/digital-twin`](cases/digital-twin) | dynamic models that follow a plant through live or recorded data, with residuals and equipment health |
| Process safety | [`cases/process-safety`](cases/process-safety) | finished HAZOP and PHA studies saved with their flowsheets |
| Other processes | [`cases/other`](cases/other) | anything that does not fit above |

Each case is a folder with a `README.md` built from the [case template](templates/CASE_TEMPLATE.md), plus any files it needs.

### Published cases

The library has 97 cases, listed here by category.

| Case | Category | Highlights |
|---|---|---|
| [Atmospheric crude tower: inside-out solver](cases/crude-distillation/atmospheric-crude-tower-inside-out) | crude-distillation | a whole medium crude at 360 C, 81 % vaporized, into a 20-stage tower with kerosene and diesel draws; the Inside-Out solver (Patreon level 2) converges it in a fraction of a second |
| [Atmospheric crude tower with stripping steam and free water](cases/crude-distillation/atmospheric-crude-tower-steam-stripping) | crude-distillation | no reboiler, 3 kg/s of stripping steam and the free water decanted from the condenser; the residue flash point rises from 187 to 201 C (Patreon level 2) |
| [Straight-run distillate fractionation: product distillation curves](cases/crude-distillation/straight-run-distillate-curves) | crude-distillation | TBP, D86, D1160, D2887 and EFV curves of each cut with the flash point, densities, viscosities and cetane index, checked against Jet A-1 and EN 590 |
| [Straight-run distillate fractionation: secondary specifications](cases/crude-distillation/straight-run-distillate-secondary-specs) | crude-distillation | kerosene and diesel D86 95 % points of 259 and 377 C met by moving the side draw rates, in three outer iterations |
| [Sustainable aviation fuel from jatropha oil by HEFA](cases/hydrotreating/sustainable-aviation-fuel-hefa-from-jatropha-oil) | hydrotreating | hydrotreating, hydrocracking and fractionation on NREL's design basis, the kerosene checked against ASTM D7566 |
| [Fuel gas booster compressor on its performance map](cases/gas-processing/compressor-performance-map) | gas-processing | head and efficiency map at 8000 / 10000 / 12000 rpm, interpolated at 11000 rpm; 44.0 kW |
| [Natural gas HC dew-point control (JT self-refrigeration)](cases/gas-processing/natural-gas-dew-point-control) | gas-processing | gas-gas exchanger + JT valve closed with a recycle; NGL recovery; sales-gas C5 halved |
| [Letdown turboexpander on its measured power map](cases/gas-processing/turboexpander-performance-map) | gas-processing | power map at 14000 / 18000 / 22000 rpm; 300.5 kW at 20000 rpm, gas out at 230 K |
| [BECCS at a sugarcane mill](cases/carbon-capture/beccs-fermentation-co2-dense-phase-pipeline) | carbon-capture | fermentation CO2 compressed, dehydrated and piped in dense phase |
| [Pre-combustion CO2 capture with an ionic liquid](cases/carbon-capture/ionic-liquid-precombustion-capture) | carbon-capture | [hmim][Tf2N] (PC-SAFT) physical absorption at 40 bar, regenerated by pressure alone; 99.2 % CO2 captured, 99.6 % H2 recovered; two closed recycles |
| [Post-combustion CO2 capture with MEA](cases/carbon-capture/post-combustion-co2-capture-mea) | carbon-capture | the Kaiserslautern pilot plant |
| [Benzene/toluene column in dynamics](cases/separation-processes/benzene-toluene-column-dynamics) | separation-processes | tray hydraulics from the internals rating; level and pressure control riding a 10 % feed step for an hour |
| [Benzene/toluene column shutdown](cases/separation-processes/benzene-toluene-column-shutdown) | separation-processes | feed cut, reboiler ramp to zero under total reflux, drum and sump drained through the level controllers |
| [Benzene/toluene column startup](cases/separation-processes/benzene-toluene-column-startup) | separation-processes | from an empty, cold column at 1 atm to the design steady state in two hours: fill, reboiler ramp, pressurisation, reflux, level loops to automatic |
| [Benzene/toluene distillation with feed preheat](cases/separation-processes/benzene-toluene-distillation) | separation-processes | UA-rated preheater; 99.99 % overhead / 99.98 % bottoms |
| [Cachaça in a pot still](cases/separation-processes/cachaca-pot-still-batch-distillation) | separation-processes | a batch distillation in DWSIM's dynamic mode, cut into head, heart and tails against a laboratory alembic |
| [Copolymer devolatilization](cases/separation-processes/copolymer-devolatilization) | separation-processes | PC-SAFT segment-based copolymer (ethylene-co-propylene); 99.8 wt% melt |
| [Ethanol distillery](cases/separation-processes/ethanol-distillery) | separation-processes | fermentation → degassing → 25-stage column; distillate below the azeotrope |
| [Freeze drying of a 5 % mannitol solution in vials](cases/separation-processes/freeze-drying-mannitol-solution-vials) | separation-processes | Lyophilizer block (Patreon): freezing, primary drying at 150 mTorr with the shelves at -5 °C and secondary drying of 20000 vials, with published vial and cake parameters; primary drying of 12.8 h, cycle of 21.9 h, drying times within 5 % of the measured ones |
| [Freeze drying of a 5 % sucrose solution in vials](cases/separation-processes/freeze-drying-sucrose-solution-vials) | separation-processes | Lyophilizer block (Patreon) for a product with a low collapse temperature: shelves at -30 °C and 65 mTorr keep the cake under -35 °C, with a primary drying of 37.4 h; the operating map finds a faster point that respects the limit |
| [Hydrated ethanol distillation with live steam](cases/separation-processes/hydrated-ethanol-distillation-live-steam) | separation-processes | columns A and B-B1 of a Brazilian distillery, heated by live steam (borbotagem) |
| [Antisolvent crystallization of ibuprofen with ethanol recovery](cases/separation-processes/ibuprofen-antisolvent-crystallization-ethanol-recovery) | separation-processes | ethanol solution crystallized with water at 25 °C in a Crystallizer in antisolvent mode, ternary NRTL fitted to published solubilities (it also gives the two liquid layers found at 40 °C), filter, dryer, ethanol column and recycle of both solvents: 98.6 % yield, 573 kW of reboiler |
| [Vacuum contact drying of an ibuprofen cake](cases/separation-processes/ibuprofen-cake-vacuum-contact-drying) | separation-processes | Contact Dryer block (Patreon): an agitated filter-dryer with the jacket at 55 °C and 50 mbar dries 1000 kg batches of a heptane-wet cake in 5.1 h, down to 1000 ppm of heptane against the ICH Q3C limit of 5000 ppm; condenser for the solvent |
| [Cooling crystallization of ibuprofen with mother liquor recycle](cases/separation-processes/ibuprofen-cooling-crystallization-with-recycle) | separation-processes | dissolution in n-heptane, Crystallizer with the solubility from a fitted NRTL pair, rotary filter, vacuum dryer, purge and recycle with Wegstein acceleration: 97.5 % yield at 99.2 wt % with 10 % of purge, against 81.5 % in one pass |
| [Solvent swap of ibuprofen from ethanol to n-heptane](cases/separation-processes/ibuprofen-solvent-swap-ethanol-to-heptane) | separation-processes | a column takes the ethanol overhead with the heptane of their azeotrope, the bottoms go to a cooling Crystallizer in heptane, with filter, vacuum dryer and recycle of the mother liquor: 99.7 % yield, 1.60 kg of heptane per kg of product |
| [Deterpenation of cold-pressed orange oil with supercritical CO2](cases/separation-processes/orange-oil-deterpenation-supercritical-co2) | separation-processes | a countercurrent column and its CO2 cycle |
| [PEG dewatering](cases/separation-processes/peg-dewatering) | separation-processes | PC-SAFT association (hydrogen-bonding PEG/water); vacuum evaporation to ~70 wt% |
| [Polymer solution cloud point](cases/separation-processes/polymer-cloud-point) | separation-processes | PC-SAFT liquid-liquid demixing of polypropylene/n-pentane; auto-seeded split |
| [Polystyrene devolatilization](cases/separation-processes/polymer-devolatilization) | separation-processes | PC-SAFT non-volatile polymer flash; 99 wt% melt, 99.7 % solvent recovered |
| [Reservoir oil from a PVT report to a two-stage separation](cases/separation-processes/reservoir-oil-pvt-two-stage-separation) | separation-processes | PVT Analysis splits the C7+, simulates and fits the experiments of the report, and a separator test repeated with unit operations gives 133.5 Sm3/Sm3, 2.4 % from the laboratory |
| [Soybean oil miscella distillation](cases/separation-processes/soybean-oil-miscella-distillation) | separation-processes | the evaporators and the hexane stripper of a crushing plant |
| [Ammonia synthesis, single pass](cases/reaction-systems/ammonia-synthesis-single-pass) | reaction-systems | equilibrium-limited at 200 bar / 700 K; exact H/N atom balances |
| [Aspirin by acetylation of salicylic acid](cases/reaction-systems/aspirin-acetylation-cooling-crystallization-acetic-acid-recovery) | reaction-systems | reaction with acetic anhydride, cooling Crystallizer in the reaction liquor with a ternary NRTL fitted to 48 published solubilities, filter, vacuum dryer, and a vacuum column that takes the acetic acid out of the recycled liquor: 643 kg/h, 98.5 % yield on salicylic acid |
| [Cumene by benzene alkylation with propylene](cases/reaction-systems/cumene-by-benzene-alkylation) | reaction-systems | Luyben's 2010 plant: cooled tubular reactor, benzene recycle and two columns |
| [Green ethylene from hydrous ethanol](cases/reaction-systems/green-ethylene-from-hydrous-ethanol-plant) | reaction-systems | 200 kt/y: four adiabatic dehydration beds, quench, compression, caustic wash, drying and C2 splitter |
| [Ibuprofen by the BHC three-step route](cases/reaction-systems/ibuprofen-bhc-three-step-synthesis) | reaction-systems | acylation, hydrogenation and carbonylation of isobutylbenzene with the conversions of the patent's examples, then crystallization from n-heptane with solids in the streams: 4.34 t/h at 99.0 wt %, solubility within about 8 % of the measurements |
| [Hydrogen released from a liquid organic carrier](cases/reaction-systems/lohc-hydrogen-release-from-methylcyclohexane) | reaction-systems | methylcyclohexane dehydrogenated in a catalytic reactor heated by engine exhaust, against Usman and Cresswell's reactor model |
| [Methanol synthesis from syngas](cases/reaction-systems/methanol-synthesis-syngas) | reaction-systems | Gibbs reactor + distillation; 99.8 mol% MeOH distillate |
| [MTBE by reactive distillation](cases/reaction-systems/mtbe-by-reactive-distillation) | reaction-systems | Seader and Henley's reactive column in a plant with a water wash, methanol recovery and two recycles; 97.4 % isobutene conversion |
| [Paracetamol by acetylation of 4-aminophenol](cases/reaction-systems/paracetamol-acetylation-evaporative-crystallization) | reaction-systems | reaction in acetic acid, removal of the acid under vacuum, recrystallization from ethanol in an evaporative Crystallizer with a fitted NRTL pair and the two crystalline forms of paracetamol, filter, dryer and solvent recycle: 399 kg/h, 96.0 % yield on 4-aminophenol |
| [Phosphoric acid plant on the dihydrate process](cases/reaction-systems/phosphoric-acid-dihydrate-plant) | reaction-systems | 1000 t/d of P2O5 from a Tapira-type concentrate: digester with vacuum flash cooler, phosphogypsum filter, vacuum concentration to 54 % and fluorine recovery |
| [Steam methane reforming hydrogen plant](cases/reaction-systems/steam-methane-reforming-h2) | reaction-systems | two Gibbs reactors (reformer + shift); 89 % CH4 conversion; exact carbon balance |
| [Bulk styrene polymerization with monomer recovery](cases/reaction-systems/styrene-polymerization) | reaction-systems | free-radical polymerization reactor (method of moments); 78.5 % conversion, Mn 20 000, PDI 1.50; monomer devolatilized |
| [Sulfur-burning double contact sulfuric acid plant](cases/reaction-systems/sulfur-burning-double-contact-sulfuric-acid-plant) | reaction-systems | 3+1: burner, four converter beds, drying and absorption towers on one acid circuit |
| [Urea plant on the CO2 stripping loop](cases/reaction-systems/urea-co2-stripping-plant) | reaction-systems | 2000 t/d: pool condenser, reactor, HP stripper and scrubber, LP recirculation, vacuum evaporation, prilling and condensate desorber |
| [Biogas-to-grid](cases/bioprocesses/biogas-to-grid) | bioprocesses | anaerobic digester + amine upgrader; H2S path verified end to end |
| [BNR plant for water reuse](cases/bioprocesses/bnr-plant-chemical-phosphorus-uv) | bioprocesses | 18446 m3/d: ASM2d A2O activated sludge, FeCl3 phosphorus polishing, sand filter and UV |
| [BSM1 activated sludge plant](cases/bioprocesses/bsm1-activated-sludge-plant) | bioprocesses | 18446 m3/d: ASM1 in two anoxic and three aerated tanks, nitrate recycle and the ten-layer Takacs clarifier, against BSM1 Appendix 4 within 0.2 % |
| [BSM1 with the default control strategy](cases/bioprocesses/bsm1-closed-loop-control) | bioprocesses | DO loop on tank 5 and nitrate loop on tank 2 with the BSM sensor classes, an online ammonia sensor and the Effluent Quality Monitor, against BSM1 Appendix 5 within 0.1 % |
| [BSM1 in dynamic mode](cases/bioprocesses/bsm1-dynamic-weather) | bioprocesses | 14 d of dry, rain and storm weather every 15 min with the influent fed by a flowsheet script, against the open-loop results of the BSM1 report |
| [BSM1_LT, the long-term evaluation of BSM1](cases/bioprocesses/bsm1-long-term-evaluation) | bioprocesses | 609 d of the BSM influent generator with rain and the seasonal temperature, the BSM1 control loops and the Effluent Quality Monitor over days 245 to 609 |
| [BSM2 with greenhouse gases and energy](cases/bioprocesses/bsm2-greenhouse-gases-and-energy) | bioprocesses | ASM2d with the NDHA N2O model, gas holder, CHP engine, boiler and flares: 7.2 % of the influent N as N2O, and 249 kW of electricity that cover 116 % of the blower and pumping power |
| [BSM2 with phosphorus removal and iron dosing](cases/bioprocesses/bsm2-phosphorus-and-iron-dosing) | bioprocesses | ASM2d A2O with the pH of every tank, 350 kg Fe/d of ferric chloride, and struvite and calcium phosphates in the digester: P and Fe balances closed, 2.0 mg TP/L in the effluent |
| [BSM2 plant-wide wastewater treatment](cases/bioprocesses/bsm2-plant-wide-wastewater-treatment) | bioprocesses | 20648 m3/d: primary clarifier, ASM1 activated sludge, thickener, ADM1 digester with the BSM2 interfaces and dewatering, with the side streams returned |
| [Cellulosic ethanol from corn stover](cases/bioprocesses/cellulosic-ethanol-from-corn-stover) | bioprocesses | NREL's 2011 design case: dilute-acid pretreatment, enzymatic hydrolysis, co-fermentation and distillation to anhydrous ethanol |
| [Citric acid by fermentation of glucose](cases/bioprocesses/citric-acid-fermentation-evaporative-crystallization) | bioprocesses | aerobic Bio Reactor, centrifuge, degassing, evaporative Crystallizer of the anhydrous acid at 60 °C with an NRTL pair fitted to tabulated solubilities, filter, vacuum dryer and recycle of the mother liquor: 864 kg/h, 0.58 kg per kg of glucose |
| [Corn-only dry-grind ethanol plant](cases/bioprocesses/corn-ethanol-dry-grind-plant) | bioprocesses | 143 t/h of corn (1.2 Mt/yr): starch liquefaction, SSF, distillation and molecular sieve, fibre separation, decanter, evaporation, corn oil, high-protein DDG and fibre product dryers |
| [Dairy wastewater treatment plant](cases/bioprocesses/dairy-wastewater-treatment-plant) | bioprocesses | 900 m3/d: equalization, NaOH neutralization, FeCl3, DAF and ASM2d activated sludge with pre-denitrification |
| [Integrated biogas and biomethane upgrading plant](cases/bioprocesses/integrated-biogas-biomethane-upgrading-plant) | bioprocesses | pig slurry: ADM1 digester, oxygen desulfurization, gas holder, CHP and a PSA upgrader to 94 % CH4 at 6 bar |
| [Kraft mill effluent treatment plant](cases/bioprocesses/kraft-mill-effluent-treatment-plant) | bioprocesses | 1500 ADt/d bleached eucalyptus mill: primary clarifier and low-loaded activated sludge, against the PP BREF BAT-AELs |
| [MBBR plant with sidestream deammonification](cases/bioprocesses/mbbr-plant-with-sidestream-deammonification) | bioprocesses | four-stage MBBR with one-dimensional biofilms and a partial nitritation/anammox reactor on the reject water: 11.5 mg N/L of total nitrogen in the effluent, against 22.9 without it |
| [Membrane bioreactor plant](cases/bioprocesses/membrane-bioreactor-plant) | bioprocesses | two anoxic, two aerated and a membrane tank: 45615 m2 of membrane, sludge age of 23.4 d, 10187 mg/L of MLSS in the membrane tank and 0.57 kWh/m3 |
| [Orange juice effluent treatment plant](cases/bioprocesses/orange-juice-effluent-treatment-plant) | bioprocesses | 2400 m3/d: equalization, neutralization, UASB with biogas and activated sludge with pre-denitrification |
| [Refinery wastewater treatment plant](cases/bioprocesses/refinery-wastewater-treatment-plant) | bioprocesses | 250 m3/h: API separator, equalization, FeCl3, DAF and activated sludge with pre-denitrification, against the REF BREF |
| [Sequencing batch reactor plant](cases/bioprocesses/sequencing-batch-reactor-plant) | bioprocesses | four reactors of 2500 m3 on a 4 h cycle: the periodic state in steady state and staggered cycles in dynamic mode, 0.615 mg N/L of effluent ammonia |
| [Sugarcane mill with an annexed distillery](cases/bioprocesses/sugarcane-mill-annexed-distillery) | bioprocesses | 500 t/h of cane, the juice split between the sugar factory and the must with the final molasses, Alcoholic Fermenter and columns A and B: 19.4 t/h of hydrated ethanol at 93.2 % m/m with a fusel oil draw |
| [UASB and activated sludge sewage plant](cases/bioprocesses/uasb-activated-sludge-sewage-plant) | bioprocesses | 302 L/s, after the Brazilian plant of Saliba (2016): UASB, one aerated tank of 6.1 h with the Takacs clarifier and the waste activated sludge returned to the UASB |
| [UASB and trickling filter sewage plant](cases/bioprocesses/uasb-trickling-filter-sewage-plant) | bioprocesses | 302 L/s: UASB with biogas and dissolved methane, high-rate trickling filter and the humus sludge returned to the UASB |
| [Membrane chlor-alkali plant](cases/electrolytes-and-aqueous/membrane-chlor-alkali-plant) | electrolytes-and-aqueous | 433 t/d of chlorine: bipolar cell room, brine loop with dechlorination and purification, chlorine drying and liquefaction, and caustic evaporation to 50 % |
| [Seawater desalination by multi-effect distillation](cases/electrolytes-and-aqueous/multi-effect-distillation-seawater-desalination) | electrolytes-and-aqueous | the 14-effect PSA pilot plant |
| [e-Methanol from fermentation CO2 and electrolytic hydrogen](cases/clean-energy/e-methanol-from-fermentation-co2) | clean-energy | a synthesis loop on catalytic kinetics, validated against Pérez-Fortes et al. (2016) |
| [Green hydrogen: solar + electrolysis](cases/clean-energy/green-hydrogen-solar-electrolysis) | clean-energy | H2 production on Faraday's law; ~48 kWh/kg |
| [Hydroelectric turbine with heat recovery](cases/clean-energy/hydroelectric-heat-recovery) | clean-energy | 20.8 kW = ṁ·g·h·η exactly |
| [Mars propellant plant (ISRU)](cases/clean-energy/mars-isru-propellant-plant) | clean-energy | methane and oxygen from the Martian atmosphere and regolith water |
| [Metering pump under flow control (dynamic)](cases/fluid-flow-and-piping/dosing-pump-flow-control-dynamics) | fluid-flow-and-piping | positive displacement pump on a flow loop: setpoint step 1.894 -> 2.6 kg/s, 240 -> 329.4 rpm |
| [Fire water network of a tank park](cases/fluid-flow-and-piping/fire-water-network-tank-park) | fluid-flow-and-piping | jockey, main and standby fire pumps, a ring main and two tanks with cooling and foam: seven code scenarios met (São Paulo ITs 2019), seven water hammer cases within PN 16 |
| [Fire water ring of an LPG bulk plant](cases/fluid-flow-and-piping/fire-water-ring-network) | fluid-flow-and-piping | pipe network: 6 in and 4 in ring, four NBR 15186 conditions, and a fire opened by events in dynamics |
| [Oil field from the reservoir to the plant](cases/fluid-flow-and-piping/oil-field-reservoir-to-plant) | fluid-flow-and-piping | reservoir (OPM Flow) coupled to a gathering network and a production plant: 10 years, 70.3 against 77.1 million STB for the reservoir model alone, the gap set by the plant's liquid limit |
| [Cooling water pump on a variable-frequency drive](cases/fluid-flow-and-piping/pump-variable-frequency-drive) | fluid-flow-and-piping | curves measured at 1450 and 1750 rpm, read and blended at 1600 rpm: 62.8 m, 69.7 % |
| [Propane refrigeration cycle (closed loop)](cases/heat-integration-utilities/propane-refrigeration-cycle) | heat-integration-utilities | first law closes < 0.01 %; COP 2.62 |
| [Water-cooled R-410A chiller](cases/heat-integration-utilities/r410a-water-cooled-chiller) | heat-integration-utilities | a vapour-compression cycle on CoolProp's reference equation of state, with counter-current exchangers and a check against published R-410A tables |
| [Supercritical CO2 recompression Brayton cycle](cases/heat-integration-utilities/sco2-recompression-brayton-cycle) | heat-integration-utilities | the design point of a 10 MWe pilot, its recuperators pinched near CO2's critical point |
| [Back-pressure steam cogeneration of a sugar-cane mill](cases/heat-integration-utilities/sugar-mill-back-pressure-cogeneration) | heat-integration-utilities | 150 t/h of steam at 6700 kPa and 520 °C through a back-pressure turbine to 250 kPa: 27.1 MW and 94.9 MW of process heat, checked by hand against IAPWS-95 |
| [Compressor aftercooler and knock-out drum with a scenario pack](cases/operator-training/compressor-aftercooler-ots) | operator-training | temperature loop on the cooling duty; cooling water shortfall, frozen and drifting transmitters, stuck level valve, air failure; 2 s step |
| [Gas-liquid separator: the training plant of the OTS course](cases/operator-training/gas-liquid-separator-ots) | operator-training | pressure and level loops; feed valve fails open at 01:00, H at 02:40, HH at 03:20, trip at 03:25; scored exercise, interlock and two operator screens |
| [Two-stage separation train with a scenario pack](cases/operator-training/two-stage-separation-ots) | operator-training | HP 30 bar and LP 8 bar separators, level controller on a transmitter; seven scenarios incl. gas blow-by, with the alarm times measured; two example reports |
| [Compressor aftercooler digital twin with an embedded plant log](cases/digital-twin/compressor-aftercooler-digital-twin) | digital-twin | two hours of plant data stored inside the file and replayed at 10x; the twin finds a hidden 30 % loss of cooling duty and follows a 20 % gas rate step |
| [HAZOP and LOPA of a two-stage separation train](cases/process-safety/hazop-two-stage-separation) | process-safety | IEC 61882 study in English and Portuguese: 3 nodes, 57 causes quantified on the model and in time, 8 ranked causes and 8 actions, and the LOPA of the 6 severe causes with its SIL targets, with the reports in PDF and Excel |
| [Preliminary hazard analysis (PHA) of a two-stage separation train](cases/process-safety/pha-two-stage-separation) | process-safety | 28 accident hypotheses from the leaks and their effects, ranked by the team (moderate 21 -> 1), with hazardous areas, building siting, fire water and escape routes |
| [Management of change of a two-stage separation train](cases/process-safety/moc-two-stage-separation) | process-safety | PIC-200 from 8 to 9 bar and the PIT-200 H alarm to 11 bar, in English and Portuguese: 2 differences, 20 items reached in the HAZOP, the LOPA and the training, 12 causes run again (the process safety time of PV-200 fails closed falls from 45 to 30 s), with the reports in PDF and Excel |
| [Bleached eucalyptus kraft mill](cases/other/bleached-eucalyptus-kraft-mill) | other | about 1460 ADt/d: digester to kappa 17.8, oxygen delignification, two chlorine dioxide stages, seven-effect evaporator, recovery boiler, causticizing and lime kiln, with five recycles |
| [Dry-process cement clinker plant](cases/other/dry-process-cement-clinker-plant) | other | 5000 t/d: five-stage cyclone preheater with precalciner, rotary kiln and grate cooler firing petroleum coke, with the filter dust returned to the kiln feed |
| [Gibbsitic bauxite alumina refinery](cases/other/gibbsitic-bauxite-alumina-refinery) | other | about 0.95 Mt/y of smelter-grade alumina from a bauxite of western Pará: low-temperature digestion at 145 °C, red mud washing, precipitation, calcination and the liquor loop |
| [Orange juice plant](cases/other/orange-juice-fcoj-plant) | other | 100 t/h of fruit: extraction, five-effect TASTE evaporator to FCOJ at 66 Brix, essence recovery, cold-pressed peel oil, d-limonene and citrus pulp pellets |
| [Raw sugar mill](cases/other/raw-sugar-mill) | other | 100 t/h of cane: diffuser, five-effect falling film evaporator, three-boiling pan house with B and C sugar recycles, sugar dryer, bagasse boiler and back-pressure turbine |
| [Soybean crushing plant with an oil refinery](cases/other/soybean-crushing-and-refining-plant) | other | 3000 t/d with a 330 t/d refinery: dehulling, hexane extraction, desolventizing-toasting, miscella distillation, degumming, caustic neutralization, bleaching and deodorization |
| [UHT milk by direct steam injection](cases/other/uht-milk-direct-steam-injection) | other | preheating, steam injector, holding tube, vacuum flash cooling and aseptic homogenization, with the lethality F0, B* and C* integrated along the holding tube |

Each case README says how its flowsheet was built and checked. Many cases are built by scripts in the DWSIM repositories (for example `tests/DWSIM.FluentAPI.Tests/Samples`): the script builds the flowsheet through the fluent API, solves it, checks it against its sources, saves it, and then reloads it and solves it again from the saved file.

## Contribute a case

Two ways, pick whichever you are comfortable with:

1. **Web form (no git required).** Open a [Case submission](../../issues/new?template=case-submission.yml) issue and fill in the fields. A maintainer turns it into a case folder.
2. **Pull request.** Copy [`templates/CASE_TEMPLATE.md`](templates/CASE_TEMPLATE.md) into the right category folder, fill it in, add your files, and open a PR.

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. It covers the confidentiality checklist, the template fields, naming, and how cases get reviewed.

## Verified vs community cases

- **Community** cases are published as submitted. They are useful but have not been independently checked.
- **Verified** cases have been reproduced by a maintainer or a second contributor: the flowsheet opens, solves, and matches the reported results. Verified cases carry a badge and are listed first in each category.

Verification criteria are in [VERIFICATION.md](VERIFICATION.md).

## Confidentiality and licensing

This matters, please read it before submitting.

- **Only publish what you are allowed to publish.** Real plant data is usually confidential. If you cannot share absolute values, share the shape of the problem: normalized flows, relative errors, trends. Anonymize stream names, site names, and any identifying detail.
- **Commercial-software comparisons.** Some simulator licenses restrict publishing benchmark comparisons. Check your license before posting Aspen, HYSYS, PRO/II, or similar comparison numbers. When in doubt, describe the agreement qualitatively rather than posting the competitor's raw output.
- **License of what you submit.** Case write-ups (the text and figures) are published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). DWSIM flowsheet files you attach are shared for others to open and learn from. By submitting, you confirm you have the right to publish the material and agree to these terms. See [LICENSE.md](LICENSE.md).

## Relationship to FOSSEE

The [FOSSEE DWSIM flowsheeting project](https://dwsim.fossee.in/) already hosts a large set of user-contributed DWSIM flowsheets with reports, and is a great place to look and to contribute. This library is complementary: it focuses on industrial cases with tuning notes and, where possible, comparisons against real or commercial data. If your case fits FOSSEE better, contribute it there too.

## Disclaimer

The cases here are provided as-is by their contributors, for education and reference. They are not validated engineering deliverables. Do not use them for design, safety, or operational decisions without independent verification.

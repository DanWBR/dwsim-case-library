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
| Bioprocesses | [`cases/bioprocesses`](cases/bioprocesses) | anaerobic digestion, fermentation, biogas |
| Electrolytes and aqueous systems | [`cases/electrolytes-and-aqueous`](cases/electrolytes-and-aqueous) | sour water, acid gas, brines, seawater |
| Clean energy | [`cases/clean-energy`](cases/clean-energy) | fuel cells, electrolyzers, hydrogen |
| Fluid flow and piping | [`cases/fluid-flow-and-piping`](cases/fluid-flow-and-piping) | pipe networks, hydraulics, relief |
| Heat integration and utilities | [`cases/heat-integration-utilities`](cases/heat-integration-utilities) | exchanger networks, fired heaters, chillers, steam |
| Operator training | [`cases/operator-training`](cases/operator-training) | dynamic plants with alarms, interlocks, operator screens and scored scenarios for the Operator Training Simulator |
| Digital twin | [`cases/digital-twin`](cases/digital-twin) | dynamic models that follow a plant through live or recorded data, with residuals and equipment health |
| Other processes | [`cases/other`](cases/other) | anything that does not fit above |

Each case is a folder with a `README.md` built from the [case template](templates/CASE_TEMPLATE.md), plus any files it needs.

### Published cases

| Case | Category | Highlights |
|---|---|---|
| [Natural gas HC dew-point control (JT self-refrigeration)](cases/gas-processing/natural-gas-dew-point-control) | gas-processing | gas-gas exchanger + JT valve closed with a recycle; NGL recovery; sales-gas C5 halved |
| [Propane refrigeration cycle (closed loop)](cases/heat-integration-utilities/propane-refrigeration-cycle) | heat-integration-utilities | first law closes < 0.01 %; COP 2.62 |
| [Steam methane reforming hydrogen plant](cases/reaction-systems/steam-methane-reforming-h2) | reaction-systems | two Gibbs reactors (reformer + shift); 89 % CH4 conversion; exact carbon balance |
| [Ammonia synthesis, single pass](cases/reaction-systems/ammonia-synthesis-single-pass) | reaction-systems | equilibrium-limited at 200 bar / 700 K; exact H/N atom balances |
| [Methanol synthesis from syngas](cases/reaction-systems/methanol-synthesis-syngas) | reaction-systems | Gibbs reactor + distillation; 99.8 mol% MeOH distillate |
| [Ethanol distillery](cases/separation-processes/ethanol-distillery) | separation-processes | fermentation → degassing → 25-stage column; distillate below the azeotrope |
| [Benzene/toluene distillation with feed preheat](cases/separation-processes/benzene-toluene-distillation) | separation-processes | UA-rated preheater; 99.99 % overhead / 99.98 % bottoms |
| [Biogas-to-grid](cases/bioprocesses/biogas-to-grid) | bioprocesses | anaerobic digester + amine upgrader; H2S path verified end to end |
| [Citric acid by fermentation of glucose](cases/bioprocesses/citric-acid-fermentation-evaporative-crystallization) | bioprocesses | aerobic Bio Reactor, centrifuge, degassing, evaporative Crystallizer of the anhydrous acid at 60 °C with an NRTL pair fitted to tabulated solubilities, filter, vacuum dryer and recycle of the mother liquor: 864 kg/h, 0.58 kg per kg of glucose |
| [Hydroelectric turbine with heat recovery](cases/clean-energy/hydroelectric-heat-recovery) | clean-energy | 20.8 kW = ṁ·g·h·η exactly |
| [Green hydrogen: solar + electrolysis](cases/clean-energy/green-hydrogen-solar-electrolysis) | clean-energy | H2 production on Faraday's law; ~48 kWh/kg |
| [Polystyrene devolatilization](cases/separation-processes/polymer-devolatilization) | separation-processes | PC-SAFT non-volatile polymer flash; 99 wt% melt, 99.7 % solvent recovered |
| [Polymer solution cloud point](cases/separation-processes/polymer-cloud-point) | separation-processes | PC-SAFT liquid-liquid demixing of polypropylene/n-pentane; auto-seeded split |
| [Copolymer devolatilization](cases/separation-processes/copolymer-devolatilization) | separation-processes | PC-SAFT segment-based copolymer (ethylene-co-propylene); 99.8 wt% melt |
| [PEG dewatering](cases/separation-processes/peg-dewatering) | separation-processes | PC-SAFT association (hydrogen-bonding PEG/water); vacuum evaporation to ~70 wt% |
| [Benzene/toluene column in dynamics](cases/separation-processes/benzene-toluene-column-dynamics) | separation-processes | tray hydraulics from the internals rating; level and pressure control riding a 10 % feed step for an hour |
| [Benzene/toluene column startup](cases/separation-processes/benzene-toluene-column-startup) | separation-processes | from an empty, cold column at 1 atm to the design steady state in two hours: fill, reboiler ramp, pressurisation, reflux, level loops to automatic |
| [Benzene/toluene column shutdown](cases/separation-processes/benzene-toluene-column-shutdown) | separation-processes | feed cut, reboiler ramp to zero under total reflux, drum and sump drained through the level controllers |
| [Bulk styrene polymerization with monomer recovery](cases/reaction-systems/styrene-polymerization) | reaction-systems | free-radical polymerization reactor (method of moments); 78.5 % conversion, Mn 20 000, PDI 1.50; monomer devolatilized |
| [Gas-liquid separator: the training plant of the OTS course](cases/operator-training/gas-liquid-separator-ots) | operator-training | pressure and level loops; feed valve fails open at 01:00, H at 02:40, HH at 03:20, trip at 03:25; scored exercise, interlock and two operator screens |
| [Two-stage separation train with a scenario pack](cases/operator-training/two-stage-separation-ots) | operator-training | HP 30 bar and LP 8 bar separators, level controller on a transmitter; seven scenarios incl. gas blow-by, with the alarm times measured; two example reports |
| [Compressor aftercooler and knock-out drum with a scenario pack](cases/operator-training/compressor-aftercooler-ots) | operator-training | temperature loop on the cooling duty; cooling water shortfall, frozen and drifting transmitters, stuck level valve, air failure; 2 s step |
| [Compressor aftercooler digital twin with an embedded plant log](cases/digital-twin/compressor-aftercooler-digital-twin) | digital-twin | two hours of plant data stored inside the file and replayed at 10x; the twin finds a hidden 30 % loss of cooling duty and follows a 20 % gas rate step |
| [Cooling water pump on a variable-frequency drive](cases/fluid-flow-and-piping/pump-variable-frequency-drive) | fluid-flow-and-piping | curves measured at 1450 and 1750 rpm, read and blended at 1600 rpm: 62.8 m, 69.7 % |
| [Metering pump under flow control (dynamic)](cases/fluid-flow-and-piping/dosing-pump-flow-control-dynamics) | fluid-flow-and-piping | positive displacement pump on a flow loop: setpoint step 1.894 -> 2.6 kg/s, 240 -> 329.4 rpm |
| [Fire water ring of an LPG bulk plant](cases/fluid-flow-and-piping/fire-water-ring-network) | fluid-flow-and-piping | pipe network: 6 in and 4 in ring, four NBR 15186 conditions, and a fire opened by events in dynamics |
| [Oil field from the reservoir to the plant](cases/fluid-flow-and-piping/oil-field-reservoir-to-plant) | fluid-flow-and-piping | reservoir (OPM Flow) coupled to a gathering network and a production plant: 10 years, 70.3 against 77.1 million STB for the reservoir model alone, the gap set by the plant's liquid limit |
| [Fire water network of a tank park](cases/fluid-flow-and-piping/fire-water-network-tank-park) | fluid-flow-and-piping | jockey, main and standby fire pumps, a ring main and two tanks with cooling and foam: seven code scenarios met (São Paulo ITs 2019), seven water hammer cases within PN 16 |
| [Ibuprofen by the BHC three-step route](cases/reaction-systems/ibuprofen-bhc-three-step-synthesis) | reaction-systems | acylation, hydrogenation and carbonylation of isobutylbenzene with the conversions of the patent's examples, then crystallization from n-heptane with solids in the streams: 4.34 t/h at 99.0 wt %, solubility within about 8 % of the measurements |
| [Paracetamol by acetylation of 4-aminophenol](cases/reaction-systems/paracetamol-acetylation-evaporative-crystallization) | reaction-systems | reaction in acetic acid, removal of the acid under vacuum, recrystallization from ethanol in an evaporative Crystallizer with a fitted NRTL pair and the two crystalline forms of paracetamol, filter, dryer and solvent recycle: 399 kg/h, 96.0 % yield on 4-aminophenol |
| [Aspirin by acetylation of salicylic acid](cases/reaction-systems/aspirin-acetylation-cooling-crystallization-acetic-acid-recovery) | reaction-systems | reaction with acetic anhydride, cooling Crystallizer in the reaction liquor with a ternary NRTL fitted to 48 published solubilities, filter, vacuum dryer, and a vacuum column that takes the acetic acid out of the recycled liquor: 643 kg/h, 98.5 % yield on salicylic acid |
| [Cooling crystallization of ibuprofen with mother liquor recycle](cases/separation-processes/ibuprofen-cooling-crystallization-with-recycle) | separation-processes | dissolution in n-heptane, Crystallizer with the solubility from a fitted NRTL pair, rotary filter, vacuum dryer, purge and recycle with Wegstein acceleration: 97.5 % yield at 99.2 wt % with 10 % of purge, against 81.5 % in one pass |
| [Antisolvent crystallization of ibuprofen with ethanol recovery](cases/separation-processes/ibuprofen-antisolvent-crystallization-ethanol-recovery) | separation-processes | ethanol solution crystallized with water at 25 °C in a Crystallizer in antisolvent mode, ternary NRTL fitted to published solubilities (it also gives the two liquid layers found at 40 °C), filter, dryer, ethanol column and recycle of both solvents: 98.6 % yield, 573 kW of reboiler |
| [Solvent swap of ibuprofen from ethanol to n-heptane](cases/separation-processes/ibuprofen-solvent-swap-ethanol-to-heptane) | separation-processes | a column takes the ethanol overhead with the heptane of their azeotrope, the bottoms go to a cooling Crystallizer in heptane, with filter, vacuum dryer and recycle of the mother liquor: 99.7 % yield, 1.60 kg of heptane per kg of product |
| [Freeze drying of a 5 % mannitol solution in vials](cases/separation-processes/freeze-drying-mannitol-solution-vials) | separation-processes | Lyophilizer block (Patreon): freezing, primary drying at 150 mTorr with the shelves at -5 °C and secondary drying of 20000 vials, with published vial and cake parameters; primary drying of 12.8 h, cycle of 21.9 h, drying times within 5 % of the measured ones |
| [Freeze drying of a 5 % sucrose solution in vials](cases/separation-processes/freeze-drying-sucrose-solution-vials) | separation-processes | Lyophilizer block (Patreon) for a product with a low collapse temperature: shelves at -30 °C and 65 mTorr keep the cake under -35 °C, with a primary drying of 37.4 h; the operating map finds a faster point that respects the limit |
| [Vacuum contact drying of an ibuprofen cake](cases/separation-processes/ibuprofen-cake-vacuum-contact-drying) | separation-processes | Contact Dryer block (Patreon): an agitated filter-dryer with the jacket at 55 °C and 50 mbar dries 1000 kg batches of a heptane-wet cake in 5.1 h, down to 1000 ppm of heptane against the ICH Q3C limit of 5000 ppm; condenser for the solvent |
| [Fuel gas booster compressor on its performance map](cases/gas-processing/compressor-performance-map) | gas-processing | head and efficiency map at 8000 / 10000 / 12000 rpm, interpolated at 11000 rpm; 44.0 kW |
| [Letdown turboexpander on its measured power map](cases/gas-processing/turboexpander-performance-map) | gas-processing | power map at 14000 / 18000 / 22000 rpm; 300.5 kW at 20000 rpm, gas out at 230 K |
| [Pre-combustion CO2 capture with an ionic liquid](cases/carbon-capture/ionic-liquid-precombustion-capture) | carbon-capture | [hmim][Tf2N] (PC-SAFT) physical absorption at 40 bar, regenerated by pressure alone; 99.2 % CO2 captured, 99.6 % H2 recovered; two closed recycles |

These cases are generated and continuously verified by automated tests in the DWSIM repository (`tests/DWSIM.FluentAPI.Tests/Samples`): each flowsheet is built through the fluent API, solved, checked for physical consistency, saved, then reloaded and re-solved from the saved file.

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

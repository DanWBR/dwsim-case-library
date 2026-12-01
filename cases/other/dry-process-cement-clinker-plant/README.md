# Dry-process cement clinker plant of 5000 t/d: five-stage cyclone preheater with precalciner, rotary kiln and grate cooler firing petroleum coke

**Category:** other
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (Cyclone Preheater, Calciner, Rotary Kiln and Grate Cooler; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The Cyclone Preheater, the Calciner, the Rotary Kiln and the Grate Cooler belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

This case is a dry-process clinker line of 5000 t/d, built on the specific values of the CEMCAP reference kiln (the
best available technique kiln of the EU BREF, Politecnico di Milano and VDZ, 2017) and fired with petroleum coke, the
main kiln fuel in Brazil. It uses 3194 MJ of petroleum coke per tonne of clinker, 60 % of it in the calciner, and
emits 0.87 t of CO2 per tonne of clinker, 0.57 t of it from the raw meal. The clinker holds 63 % C3S, 17 % C2S,
9 % C3A and 10 % C4AF at an LSF of 96. The flowsheet solves in about 1 s from the saved file.

## Process description

**Raw meal:** RAW MEAL is the CEMCAP raw meal with its alumina carried by kaolinite: limestone, quartz, kaolinite,
hematite and magnesite. The build script sets its limestone share (77.6 %) for an LSF of 96, because the petroleum
coke brings almost no ash, and its flow for 5000 t/d of clinker. FEED MIX adds the dust of BAG FILTER.

**Preheater:** PREHEATER is a Cyclone Preheater with four stages above the calciner and the CEMCAP cyclone efficiencies.
The hot gas of the calciner heats the meal stage by stage, the clay loses its water and the magnesite calcines. The
gas leaves at 298 °C, and BAG FILTER returns its dust (98 kg/t of clinker) to the kiln feed.

**Calciner:** CALCINER burns petroleum coke in the kiln gas and the tertiary air and calcines the meal to 94 % at 852 °C,
writing its fuel flow for that temperature. Its cyclone sends the HOT MEAL to the kiln.

**Kiln:** KILN is a Rotary Kiln. It burns the rest of the coke with the primary air and the secondary air, forms the
clinker phases by Bogue with 1 % free lime, and sends the clinker at 1450 °C to the cooler. It writes its fuel flow
for a kiln gas of 1078.5 °C at its inlet end. The melt heat (348 kJ/kg) and the false air come from the CEMCAP checks
of the blocks.

**Cooler:** COOLER is a Grate Cooler with 75 % recuperation. It returns the secondary and tertiary air at 1110 °C and
cools the clinker to 115 °C; the exhaust air leaves at 291 °C with 3.5 % of the clinker as dust.

**Thermodynamics:** Peng-Robinson for the gases. The minerals are always-solid compounds with heat capacities fitted to
the Robie and Hemingway (1995) tables, and the blocks take every reaction heat from the formation enthalpies.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Specific heat input | 3194 MJ/t clinker | BREF BAT 2900 to 3300 (test), ECRA 5 stages 3100 to 3500 (year), CEMCAP 3197 |
| Fuel to the calciner | 60 % | up to 65 % (BREF), 62 % (CEMCAP) |
| CO2 at the stack | 0.87 t/t clinker | 0.88 (CEMCAP specific values with petroleum coke) |
| Process CO2 | 0.57 t/t clinker | 0.52 (IPCC at 65 % CaO; this clinker holds 68 %) |
| Preheater exhaust | 298 °C | 310 °C for 5 stages (ECRA) |
| Secondary and tertiary air | 1110 °C | 1050 to 1250 °C |
| Clinker phases | 63 / 17 / 9 / 10 % C3S / C2S / C3A / C4AF | 65 / 15 / 10 / 10 % (BREF, typical grey clinker) |
| Raw meal per t of clinker | 1.62 t/t | 1.57 (BREF), 1.53 (ECRA) |

**Kaolinite:** with the alumina as an oxide, as in CEMCAP, the same plant gives stage temperatures within 9 K of
CEMCAP. Kaolinite takes its dehydroxylation heat in the preheater, so it lowers stages 2 to 4 by 17 to 34 K and adds
45 MJ/t to the fuel.

## Limitations

- The model doesn't capture the sulfur of the coke in the meal and the clinker, so all of it leaves as SO2 at the
  stack (about 6200 mg/Nm³ wet), while a real kiln keeps most of it.
- Alkalis, chlorine and their cycles, a bypass, the raw mill and the coal mill aren't in the flowsheet.
- The clinker phases follow the Bogue stoichiometry, and the melt heat is an empirical term.

## Files

- `dry-process-cement-clinker-plant.dwxmz`: the flowsheet.
- `dry-process-cement-clinker-plant.png`: the flowsheet picture.

The build script and its 32 checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Cement/validation/E-plant`).

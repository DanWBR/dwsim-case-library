# Integrated biogas and biomethane upgrading plant

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.2
**DWSIM edition:** Patreon Edition: Biogas Holder, Biogas CHP Engine and Biogas Flare (wastewater unit operations) and the Sour Water property package (electrolyte property packages)
**Language:** English
**Contributor:** Roberto A. Gonzalez-Castellanos

## Summary

Pig slurry from a finishing farm is digested in an ADM1 anaerobic digester. The biogas is desulfurized with oxygen and stored in a gas holder. Then it is split between a CHP engine and an upgrading train, where it is chilled, compressed and sent to a PSA upgrader that makes biomethane at 6 bar. The plant makes 2.58 kg/h of biomethane with 94.0 mol% CH4, and the CHP gives 8.6 kW of electricity and 10.5 kW of heat.

## Process description

The slurry (1104 kg/h at 15 °C) passes a grit screen (TAMIZ_DES) and an equalization tank (TH-1). A pump (PUMP-1) and a heater (HT-1) bring it to the digester at 35 °C. The digester (AD-5) is the Anaerobic Digester block with the ADM1 model. A valve (VALVE-1) lowers the digestate to atmospheric pressure, and a component separator (CS-1) splits it into a solid and a liquid fraction.

The biogas leaves the digester at 135 kPa and receives a dose of oxygen in M-1. The conversion reactor RC-1 is the biological desulfurizer: 2 H2S + O2 → 2 S + 2 H2O. The elemental sulfur leaves with the liquid of RC-1 and joins the digestate in M-2. The gas holder GH-4 stores the desulfurized gas, and its excess goes to the flare FLR-5. The splitter SPL-1 sends 7.70 kg/h to the CHP engine CHP-3 and the rest to the upgrading train.

In the upgrading train, the gas is cooled to 1 °C (CL-1) and the water that condenses leaves in V-1. The cold gas preheats the incoming gas in H-1, through a recycle (RCY-1), and goes to the compressor C-1 (600 kPa). The cooler CL-2 brings it to 25 °C, and the PSA upgrader BGU-1 separates the biomethane from the tail gas.

![PFD](integrated-biogas-biomethane-upgrading-plant.png)

## Feed and operating conditions

| Item | Value | Unit | Notes |
|---|---|---|---|
| Pig slurry | 1104.45 | kg/h | 15 °C, from a 4,500-head finishing farm |
| Digester | 800 m³, HRT 30.4 d | | ADM1, 35 °C, COD removal 85 % |
| Oxygen to the desulfurizer | 0.491 | kg/h | pure oxygen, for 100 ppm of H2S in the dry gas |
| Gas holder | 165 m³ at 1.05 bar | | 49 % of the daily gas |
| Gas to the CHP | 7.70 | kg/h | the rest goes to upgrading |
| Chiller | 1 | °C | water knockout in V-1 |
| Compressor | 600 | kPa | |
| Upgrader (PSA) | | | CO2 removal 95 %, CH4 loss 3 %, H2S removal 99 %, H2O removal 98 % |

## Thermodynamics

- **Sour Water** (electrolyte property packages of the Patreon Edition) on the slurry, the digester and the digestate, as the contributor chose. The liquid side carries ammonium and bicarbonate ions in water.
- **Peng-Robinson** on the gas line, from the desulfurizer RC-1 to the upgrader. The gas is mostly CH4 and CO2, up to 6 bar and down to 1 °C. With Sour Water, the flash at 1 °C put 90 % of the CO2 into the liquid, so the CO2 left the plant in V-1 and the upgrader received a gas almost free of CO2. With Peng-Robinson, the same stream stays 95.5 % vapor at 1 °C, and only water condenses.

## Tuning and convergence notes

The contributor sent the model, and the DWSIM maintainers made these changes before publishing it:

- **Property packages:** Peng-Robinson on the gas line, as above. The file also carried the Raoult's Law, NRTL and Electrolyte NRTL packages, which no block used, and five master tables from older versions. Those were removed.
- **Oxygen stream:** it had equal fractions of six compounds. It is now pure oxygen. Its flow was raised from 0.15 kg/h to 0.491 kg/h, so that the gas to the CHP and to the upgrader carries 100 ppm of H2S (dry). Before, the gas held about 5 % H2S, far above the 560 ppm that Probiogas (2015, Table 8.1) gives for a gas of 10 kWh/Nm³.
- **Methane combustion in the desulfurizer:** the reaction set of RC-1 also held a methane combustion reaction ("CoGeneracion") from an earlier version of the model. It was deactivated, so that the oxygen reacts with the H2S only.
- **Gas holder:** the holder held 1500 m³, 414 % of the daily gas. It now holds 165 m³, 49 % of the daily gas, inside the 30 to 50 % that Probiogas (2015) asks for when the digester is fed continuously.
- **CHP outlet:** the outlet of the CHP block carries the biogas that the engines can't take. Its name, GasesESC (exhaust gases), suggested the flue gas, so it was renamed to BiogasExceso.

Points that a user should know:

- The CHP block warns that the gas holds 44.7 mol% CH4 (dry), below the 45 % of Probiogas (2015, Table 8.1). The digester makes a gas with about 50 % CO2.
- The upgrader has a purity target of 96 % CH4, and with 95 % CO2 removal it reaches 94.0 %. Raise the CO2 removal to reach the target.
- The streams BGtoFlare and BiogasExceso carry zero flow, so their composition is a placeholder. The energy stream E11 isn't connected to anything.
- The flowsheet names its compounds as the CoolProp database does (CarbonDioxide, HydrogenSulfide). DWSIM 11.1 and earlier versions read those compounds as zero in the biogas blocks, so open the case in DWSIM 11.2 or later.

## Results

| Quantity | DWSIM | Notes |
|---|---|---|
| Raw biogas | 19.04 kg/h | 40.6 mol% CH4, 50.2 % CO2, 5.0 % H2S, 4.2 % H2O |
| H2S after the desulfurizer | 100 ppm | in the dry gas |
| Elemental sulfur to the digestate | 1.68 kg/h stream | Digestato2, 44.5 mol% S |
| CHP electric power | 8.62 kW | |
| CHP recovered heat | 10.54 kW | |
| Chiller condensate | 0.15 kg/h | water |
| Biomethane | 2.58 kg/h | 94.0 mol% CH4, 6.0 % CO2, 600 kPa, 25 °C |
| CH4 recovery in the upgrader | 97 % | |
| Tail gas | 7.41 kg/h | 96.6 mol% CO2 |
| Digestate | 1086.1 kg/h | 69.5 kg/h solid and 1016.7 kg/h liquid fraction |

## Files

- `integrated-biogas-biomethane-upgrading-plant.dwxmz`: the DWSIM flowsheet.
- `integrated-biogas-biomethane-upgrading-plant.png`: PFD screenshot.

## Confidentiality

The contributor shared the model for publication.

## References

- Brasil, Ministério das Cidades / Probiogás (GIZ) (2015). Guia técnico de aproveitamento energético de biogás em estações de tratamento de esgoto. Brasília, 183 p., ISBN 978-85-7958-041-3. https://www.giz.de/sites/default/files/media/pkb-document/2025-08/probiogas-guia-etes.pdf

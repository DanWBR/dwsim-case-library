# BSM2 with phosphorus removal and iron dosing: an A2O water line, ferric chloride and the plant-wide physico-chemistry

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

A BSM2-like plant for the BSM2 influent (20648 m3/d) with the phosphorus load of BSM2-P (9.5 g P/m3), built in the spirit of BSM2-PSFe (Solon et al. 2017): biological and chemical phosphorus removal with the plant-wide physico-chemistry. The plant-wide phosphorus and iron balances close, the effluent holds 2.0 mg TP/L with 1.0 mg PO4-P/L, 78 % of the influent phosphorus leaves with the sludge cake, and the digester runs at pH 6.99 with 64 % methane and 115 kg/d of minerals.

## Process description

**A2O BIOREACTOR:** ASM2d in two anaerobic, two anoxic and three aerated tanks, with the nitrate recycle to tank 3. The block speciates the water of every tank (pH and CO2 stripping) and doses 350 kg Fe/d of ferric chloride into the last tank, where the hydrous ferric oxides bind and co-precipitate the phosphate.

**Sludge line:** PRIMARY, THICKENER, DIGESTER and DEWATERING as in BSM2, with the thickener overflow and the reject water returned to the head of the plant.

**DIGESTER:** ADM1 with the full speciation and the minerals of Flores-Alsina et al. (2016): struvite and calcium phosphates form, and the hydrous ferric oxides are reduced and release part of their phosphate. The organic phosphorus the digester destroys comes back as orthophosphate.

**Influent ions:** Calcium 60, magnesium 15, potassium 25, sodium 60 and chloride 80 mg/L, typical municipal values, because the BSM2-P water-line ions aren't in the open sources.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Plant P balance | influent = effluent + cake (kg P/d): 193.4 | 42.0 + 151.4 against 193.4 |
| Plant Fe balance | effluent + cake = Fe dosed (kg Fe/d): 350 | internal check |
| Effluent TP (mg P/L) | 2.035 | BSM2-P A2 (FeCl3, dynamic): 1.7; A0 without iron 4.6 (steady) |
| Influent P that leaves with the sludge cake (%) | 78.3 | BSM2-P: 51 % (A0) and 67 % (A2, dynamic) |
| The digester keeps the phosphorus (kg P/d) | 231.68 | the organic P it destroys comes back as phosphate |
| Digester pH | 6.993 | 6.9 with precipitation (Flores-Alsina et al. 2016) |
| Methane in the biogas (%) | 64.38 | 62 % (BSM2-P A0) |
| Minerals formed in the digester (kg/d) | 114.7 | struvite and calcium phosphates (Flores-Alsina et al. 2016) |
| Effluent ammonia (mg N/L) | 0.4184 | BSM2 limit |

## Limitations

- BSM2-P strategy A2 averages 169 kg Fe/d with a controller on the dynamic influent. In this steady state the digester returns the phosphorus of the sludge it destroys, so the dose is higher.
- The water line doesn't precipitate minerals: with calcium phosphates in the aerated tanks the nitrifiers ran short of phosphorus, while BSM2-P keeps 4.6 mg TP/L without iron. The plant precipitates minerals only in the digester.
- The plant solves in about 6 minutes on a desktop computer.

## Files

- `bsm2-phosphorus-and-iron-dosing.dwxmz`: the flowsheet.
- `bsm2-phosphorus-and-iron-dosing.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/W2-G-plants`).

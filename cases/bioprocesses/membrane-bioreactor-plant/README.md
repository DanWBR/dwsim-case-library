# Membrane bioreactor plant: activated sludge with submerged membranes, the membrane area, the scour air and the energy

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

A membrane bioreactor for the BSM1 influent (18446 m3/d at 15 C). The membranes hold back all the solids, so the mixed liquor of the membrane tank reaches 10187 mg/L at a sludge age of 23.4 d, and the permeate carries 0.10 mg N/L of ammonia. The block sizes 45615 m2 of membrane and 13685 Nm3/h of scour air, and the plant uses 0.57 kWh per m3, at the low end of full-scale MBRs (0.5 to 2.5 kWh/m3).

## Process description

**MBR:** ASM1 in two anoxic tanks of 1000 m3, two aerated tanks of 1333 m3 and a membrane tank of 1333 m3. The nitrate recycle (three times the influent) leaves tank 4 for tank 1, so it doesn't carry the oxygen of the scour air, and the membrane recycle (four times the influent) returns the concentrated mixed liquor to tank 3. The three aerated tanks run at KLa 240 1/d, and 200 m3/d of mixed liquor are wasted from the membrane tank.

**Membranes:** The permeate leaves without solids. The block sizes the membrane area from the flux and the filtration cycle, the cassettes, the scour air (the larger of SADm times the area and SADp times the permeate) and the transmembrane pressure, and adds the scour blowers and the permeate pumps to the energy.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| Sludge age (d) | 23.419 | phase D1 check (Python model within 1e-5) |
| MLSS of the membrane tank (mg/L) | 10187 | phase D1 check |
| Permeate TSS (mg/L) | 0 | intact membrane |
| Energy per m3 treated (kWh/m3) | 0.569 | full-scale MBRs (Krzeminski et al. 2012) |
| MLSS of the last aerobic tank over the membrane tank | 0.8029 | R/(1 + R) = 0.8 |
| Membrane area = permeate / average flux x the safety factor (m2) | 45615 | design rule of the block |
| Effluent ammonia (mg N/L) | 0.09967, limit 4 | internal check |

## Limitations

- The scour air alone could transfer 2005 kg O2/d in the membrane tank, more than its demand of 1471 kg O2/d, so a real membrane tank runs at a higher DO; the block notes it, and its steady state keeps the set KLa.

## Files

- `membrane-bioreactor-plant.dwxmz`: the flowsheet.
- `membrane-bioreactor-plant.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/W2-G-plants`).

# Refinery wastewater treatment plant: API separator, equalization, coagulation, DAF and activated sludge with nitrogen removal

**Category:** bioprocesses
**Status:** community
**DWSIM version:** 11.0 or later
**DWSIM edition:** Patreon Edition (the wastewater blocks: Wastewater Influent, Activated Sludge Bioreactor and the other treatment blocks; Premium level)
**Language:** English
**Contributor:** Daniel Wagner Oliveira de Medeiros (@DanWBR)

> **Requirement.** The wastewater blocks belong to DWSIM Patreon, Premium level. The file opens anywhere, but it only solves where they are licensed.

## Summary

The oily process water of a 5 Mt/yr fuels refinery (250 m3/h with 1000 mg/L of free oil and the REF BREF composition after pretreatment) through the train the REF BREF describes. The oil after the API separator and the DAF sits in the BREF ranges, and the effluent meets the BAT-AELs.

## Process description

**Oil removal:** API (API 421 design for 150 um droplets) recovers the free oil. EQ TANK holds 8 h, FECL3 adds 30 mg/L of ferric chloride and the DAF floats the remaining oil and solids.

**Biology:** BIOTREATER has an anoxic tank, two aerated tanks, a nitrate recycle of 2 Q and the clarifier inside, at about 20 days of sludge age.

**Thermodynamics:** NRTL for the water and the gases. The wastewater fractions are DWSIM wastewater compounds whose mass is kept on the measured basis (g COD, g N, g P); the particulates are always solid.

## Results against the sources

| Quantity | Plant | Source |
|---|---|---|
| API outlet oil (mg/L) | 80.64 | REF BREF 50 to 100 ppm |
| DAF outlet oil (mg/L) | 8.097 | REF 10 to 20 ppm, CWW 5 to 15 |
| Treated effluent COD (mg/L) | 74.58 | REF BAT-AEL 30 to 125; Table 3.16 median 66 |
| Treated effluent TSS (mg/L) | 11.05 | REF BAT-AEL 5 to 25; median 15 |
| Treated effluent total nitrogen (mg N/L) | 4.962 | REF BAT-AEL below 15 with nitrification and denitrification; median 8 |
| Treated effluent ammonia (mg N/L) | 0.163 | nitrifying biotreater |
| Treated effluent BOD5 (mg/L) | 1.797 | IFC 30; REF median 10 |
| Sludge age (d) | 20.44 | phase 0 route: about 20 d |

## Limitations

- The activated sludge model doesn't degrade hydrocarbons, so the oil that leaves the DAF passes the biology.
- The phenols are part of the readily biodegradable COD; add a compound named Phenol to see their inhibition of the nitrifiers.

## Files

- `refinery-wastewater-treatment-plant.dwxmz`: the flowsheet.
- `refinery-wastewater-treatment-plant.png`: the flowsheet picture.

The build script and its checks are in the DWSIM Patreon sources (`plus/DWSIM.Extensions.Wastewater/validation/G-plants`).

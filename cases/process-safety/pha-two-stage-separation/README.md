# Preliminary hazard analysis (PHA) of a two-stage separation train with its site

**Category:** process-safety
**Status:** community
**DWSIM version:** 11.0
**DWSIM edition:** Patreon Edition (Process Safety, PHA window)
**Language:** English
**Contributor:** Daniel Medeiros

> **Requirement.** The PHA window belongs to the Process Safety extension of DWSIM Patreon level 3, in the
> Classic and the cross-platform interfaces. The flowsheet is the training plant of the Operator Training
> Simulator, whose objects it uses, so it opens in the DWSIM Patreon Edition 11.0 or later; the study travels
> inside the file. If you want to read the study without DWSIM, open `Unit 100 PHA - workbook.xlsx`, which
> holds every table of the study.

## Summary

This is a finished preliminary hazard analysis (PHA, the *análise preliminar de riscos* or APR of Brazilian
practice) of the two-stage separation train of the
[operator training case](../../operator-training/two-stage-separation-ots), on a site with a control room, an
office, a warehouse, an administration building, fire hydrants and an assembly point. DWSIM built the hazard
inventory of the plant from the flowsheet, computed the leaks and their frequencies, the jet fires, pool fires,
fireballs, flash fires and explosions in two weather cases, and their reach on people and buildings. From those
results it filled in the 28 accident hypotheses of the worksheet. The team then accepted the recommendations and
ranked the residual risk: before the recommendations 7 hypotheses are tolerable and 21 are moderate, and after
them 27 are tolerable and one stays moderate. The same study also classifies the hazardous areas, checks the
siting of the buildings, sizes the fire water and traces the escape routes.

## Process description

A rich gas is separated in a high-pressure separator **V-100** at 30 bar and a low-pressure separator **V-200**
at 8 bar, with the gas, liquid and two-phase lines between them. The fluid is a mixture of methane to n-heptane
at 23 to 35 °C, so every item holds a flammable gas or a flashing flammable liquid.

The site was built in the 3D window: a control room 36 m east of V-100, a plant office in a trailer 45 m north,
a warehouse 32 m west, an administration building 130 m to the south-east, two fire hydrants, an assembly point
90 m west, and a fence of 120 m by 120 m with a gate on its west side.

![The plot plan with the farthest 1 % lethality of each item](pha-two-stage-separation.png)

## The study

- **Inventory:** each vessel and line is an item with its mass, its pressure energy and its hazards. V-100, for
  example, holds 1067 kg of liquid and 117 kg of vapour at 29 bar g and 31.5 °C, and its pressure stores 30.5 MJ.
  Its hazards are *Flammable*, *Above flash point*, *Flashing liquid* and *Pressure*.
- **Releases:** the holes of API RP 581 (6.4, 25 and 102 mm) and the rupture, with the frequencies of the Dutch
  Purple Book. The small leak of the gas space of V-100 lets out 0.18 kg/s and empties the vapour in 11.1 min,
  at 7.4E-05 per year; its rupture lets out 707 kg/s in 0.2 s, at 3.5E-06 per year.
- **Effects:** the TNO Yellow Book models (jet fire, pool fire, fireball, flash fire, multi-energy explosion,
  Gaussian dispersion) in the weather cases D at 5 m/s and F at 1.5 m/s, and the probits of the Green Book for
  the harm. The rare ruptures of the gas lines on a still night make the longest clouds: the flash fire of line
  3 reaches 328 m and that of line 4 reaches 290 m, far beyond the fence.
- **Buildings:** the control room is 19 m from line 8. If that line ruptures, the explosion of its cloud reaches
  the control room with 0.869 bar, which would kill the people inside and destroy the building.
- **Hazardous areas (IEC 60079-10-1):** 35 sources of release, 22 of them with a Zone 2 that reaches up to
  3.6 m, and 13 of negligible extent.
- **Fire water:** the design fire is the fireball of the rupture of the gas space of V-100. It asks for
  2123 L/min (223 L/min of cooling and 1900 L/min of hose streams), or 255 m³ for 120 min, and DWSIM suggests
  water spray systems of 120 L/min on V-100 and 110 L/min on V-200.
- **Escape routes:** 5 posts, 1 assembly point and 24 hazard zones give 89 scenario routes: 4 clear, 27 with a
  detour, 30 that shelter in a building and 28 that are blocked or run out of time. The flash fire of a rupture
  of line 8 covers the only assembly point in the F weather, so a second assembly point on the other side of the
  plant is a clear recommendation.

![The effects of the leaks](images/effects.png)

![The fireball of the rupture of the gas space of V-100 in the 3D window](images/3d-fireball.jpg)

## Results

The worksheet has one line per accident hypothesis, which is a leak of an item through a hole with a frequency
above zero. DWSIM writes every column: the hazard, the causes, how the leak is detected, the effects with their
reach, the frequency and severity categories, the risk and the recommendations. The default matrix is the usual
5 × 4 matrix of the PHA: frequency A (below 1E-04 per year) to E (1E-01 per year or more), severity I
(negligible) to IV (catastrophic, 1 % lethality beyond the site or in an occupied building), and the risks
Tolerable, Moderate and Not tolerable.

All 28 hypotheses fall in frequencies A and B. Every rupture and the small leaks of flashing liquid reach
severity IV, and the small leaks of lines 2, 3 and 7 fall in frequency B with severity III, so all of them are
*Moderate*. For the rupture of the gas space of V-100, for example, DWSIM recommends flammable gas detectors with
an alarm, a remotely operated shut-off valve that isolates the inventory of V-100, passive fire protection, the
cooling of the nearby equipment, a review of the siting of the control room (API RP 752/753) and a quantitative
risk analysis of the risk to the public beyond the site boundary.

The team accepted those recommendations and ranked the 21 moderate hypotheses again. The gas detection and the
shut-off valve limit how long the leak lasts and how much inventory feeds the fire, so the worst effect drops
by one severity category. The frequency of the leak doesn't change, because the measures act after the leak
starts. Each of these lines carries a note from the team that says so.

| Risk | Before the recommendations | After the recommendations |
|---|---|---|
| Tolerable | 7 | 27 |
| Moderate | 21 | 1 |
| Not tolerable | 0 | 0 |

The hypothesis that stays moderate is the small leak of flashing liquid from line 9, which has frequency B and
severity IV before, and severity III after. The team would have to lower its frequency as well, for example
with a better inspection plan for that line, or accept it as reduced as far as is practicable.

![The PHA worksheet](images/worksheet.png)

*The screen above shows the worksheet before the team ranked the hypotheses again. When you open the file, the
columns after the recommendations show the team's categories and notes.*

## Thermodynamics

- **Property package:** Peng-Robinson.
- **Why this package:** light hydrocarbons at 1 to 45 bar. The release models flash the fluid to the
  atmosphere and compute the two-phase discharge through the hole, and a cubic equation of state handles both.

## How to use the case

1. Open `pha-two-stage-separation.dwxmz` and choose **Process Safety > Preliminary Hazard Analysis (PHA)**.
2. Press **Build the inventory**. DWSIM computes the inventory, the releases, the effects and the worksheet from
   the flowsheet as it stands, and it keeps the team's text and categories.
3. Go through the tabs in order: inventory, areas, compounds, releases, effects, buildings, plot plan, hazardous
   areas, building siting, fire coverage, escape routes, worksheet, risk matrix and settings.
4. Double-click an effect with the 3D window open to see the flame, the pool, the fireball or the cloud on the
   plant, with the rings of its levels.
5. Change a setting (a weather case, a hole size, the occupancy of a building), press **Apply and build again**,
   and see how the worksheet and the matrix change.

The [process safety tutorial](https://dwsim.org/tutorials) explains each tab with this example, from page 5 on.

## Files

- `pha-two-stage-separation.dwxmz`: the flowsheet with its site and the study, ranked by the team.
- `Unit 100 PHA - workbook.xlsx`: the whole study as the window exports it, with one sheet for each part
  (inventory, areas, compounds, releases, effects and their zones, buildings, worksheet, risk matrix, hazardous
  areas, building siting, fire coverage, fire water demand, escape routes and suggested outlets).
- `images/`: the screens shown above, and the inventory, hazardous areas, building siting, fire coverage and
  escape routes tabs.

# HAZOP and LOPA of a two-stage separation train: complete studies with their reports

**Category:** process-safety
**Status:** community
**DWSIM version:** 11.0
**DWSIM edition:** Patreon Edition (Process Safety, HAZOP and LOPA windows; the dynamic consequences run through the Operator Training Simulator)
**Language:** English + Português
**Contributor:** Daniel Medeiros

> **Requirement.** The HAZOP window belongs to the Process Safety extension of DWSIM Patreon level 3, in the
> Classic and the cross-platform interfaces. The flowsheet is the training plant of the Operator Training
> Simulator, whose objects it uses, so it opens in the DWSIM Patreon Edition 11.0 or later; the study travels
> inside the file. If you want to read the study without DWSIM, open the report in PDF or the worksheets in
> Excel in the `report-en` and `report-pt` folders.

## Summary

This is a finished HAZOP of the two-stage separation train of the
[operator training case](../../operator-training/two-stage-separation-ots), saved with its flowsheet so that you
can open it and see what a complete study looks like in DWSIM. The study follows the IEC 61882 template and has
three nodes, 96 deviations, 57 causes with their consequences and 115 safeguards. DWSIM quantified 51 of the
causes on the model: it computed the new operating point or the relief load in steady state, and it ran 45 of
them in time through the Operator Training Simulator to measure the time to alarm, the trips and the peak
pressure. The team ranked the eight causes that needed more protection and turned them into eight actions with
an owner, a due date and a status. The file holds the same study twice, in English and in Portuguese.

## Process description

A rich gas is separated in a high-pressure separator **V-100** at 30 bar and a low-pressure separator **V-200**
at 8 bar. The feed comes through **FV-100**, **PV-100** and **PV-200** hold the pressures, and **LV-100** and
**LV-200** hold the levels. Three interlocks protect the train: a low-low level trip on V-100 against gas
blow-by, a high-high pressure trip on V-200, and a high-high pressure trip on V-100 that closes the feed. The
operator training case describes the plant, its loops, its alarms and its interlocks in detail.

![The nodes of the study](hazop-two-stage-separation.png)

| Node | Design intent | Deviations | Causes |
|---|---|---|---|
| 1 V-100 | Separate the gas and the liquid in V-100 at 30 bar and 31.5 °C, with 10800 kg/h of feed | 32 (28 apply) | 22 |
| 2 V-100 gas line | Take the gas of V-100 through PV-100 to the gas header, holding V-100 at 30 bar | 32 (25 apply) | 10 |
| 3 V-200 | Separate the gas and the liquid in V-200 at 8 bar and 23.2 °C | 32 (28 apply) | 25 |

DWSIM proposed the nodes, and the team moved the gas line of V-100 out of node 1 into a node of its own.

## The study

- **Team and session:** a facilitator, a process engineer, an instrumentation engineer, an operations
  supervisor and a scribe met once, on 24 November 2026, and covered the three nodes. The names are fictional.
- **Template:** IEC 61882, with ten parameters (flow, pressure, temperature, level, composition, reaction,
  phase, utilities, start-up and shutdown, maintenance) and eleven guide words (no, more, less, reverse, as well
  as, part of, other than, early, late, before, after). DWSIM pairs them into the 32 deviations that make sense
  for a separator node. The risk matrix is 5 × 5: severity 1 Negligible to 5 Catastrophic, likelihood A Remote
  to E Frequent, and the categories Low, Medium, High and Very high.
- **Causes:** the rules of DWSIM proposed 55 causes from the flowsheet (valves that fail open, closed or stuck,
  transmitters that fail, lost duties), and the team added two of its own: the V-100 drain left open after
  maintenance and a hydrate plug in line 3 on a cold day. The team accepted all 57.
- **Safeguards:** 44 alarms, 10 interlocks, 6 controllers, 1 procedure and 54 manual isolations. Each manual
  isolation gives the walk from the control room door to the valve, estimated from the 3D site or timed by
  the field operator of the 3D window. The walk to the LV-100 bypass was timed once at 1.6 min for 104 m.
- **Dynamic runs:** each cause starts from the stored state `a` of the training plant, the fault comes at
  1 min, the run lasts 30 min, and the study assumes that an operator responds in 10 min. The worksheet shows
  the times to each alarm and trip that the run measured, next to the consequence.

![The worksheet with the results of the dynamic runs](images/worksheet-dynamic.png)

## Results

The team ranked the causes that the existing safeguards don't control well enough, before and after its
recommendations:

| Node | Deviation | Cause | Before | After |
|---|---|---|---|---|
| V-100 | More flow | LV-100 fails open | 4 Major, C Possible: High | 4 Major, B Unlikely: Medium |
| V-100 | More level | LV-100 stuck (doesn't follow LIC-100) | 3 Moderate, D Likely: High | 3 Moderate, B Unlikely: Medium |
| V-100 | Less level | V-100 drain left open after maintenance | 5 Catastrophic, B Unlikely: High | 5 Catastrophic, A Remote: Medium |
| V-100 gas line | No flow | Hydrate plug in line 3 on a cold day | 4 Major, B Unlikely: Medium | 4 Major, A Remote: Medium |
| V-100 gas line | More pressure | PV-100 fails closed | 5 Catastrophic, C Possible: High | 5 Catastrophic, A Remote: Medium |
| V-100 gas line | More pressure | The measurement of PIC-100 fails low | 4 Major, C Possible: High | 4 Major, B Unlikely: Medium |
| V-200 | More flow | LV-200 fails open | 3 Moderate, C Possible: Medium | 3 Moderate, B Unlikely: Medium |
| V-200 | More pressure | PV-200 fails closed | 4 Major, C Possible: High | 4 Major, B Unlikely: Medium |

Six causes start in the High category, and after the recommendations all eight are Medium. The worst one is the
failure open of LV-100: if the level valve opens wide, the gas of V-100 blows by into V-200, which can't hold
30 bar. The run of the stuck LV-100 with a feed surge reaches the high level alarm at 17:05 and the high-high
alarm at 27:00, which gives the operator time to act.

| # | Action | Owner | Due | Status |
|---|---|---|---|---|
| 1 | Find the hydrate temperature of stream 3 at the minimum ambient temperature and add heat tracing if needed | Process engineering | 2027-03-15 | open |
| 2 | Fit a blind flange on the V-100 drain and car-seal the valve closed | Maintenance | 2027-03-15 | open |
| 3 | Check that the relief device of V-100 is sized for the blocked gas outlet, with the load and orifice the model gives | Process engineering | 2027-01-15 | closed |
| 4 | Add an independent low-low level trip on V-100 that closes a shutdown valve on line 5 | Instrumentation | 2027-02-28 | in progress |
| 5 | Raise the priority of the LIT-100 high alarm and train the board operator to send the field operator to the LV-100 bypass at once | Operations | 2027-02-15 | open |
| 6 | Check that the relief device of V-200 covers the blocked gas outlet and the gas blow-by from V-100 | Process engineering | 2027-01-31 | open |
| 7 | Add a low-low level alarm on LIT-200 with its own transmitter | Instrumentation | 2027-03-31 | open |
| 8 | Add a second pressure transmitter on V-100 with a deviation alarm between the two | Instrumentation | 2027-02-28 | open |

![The action list](images/actions.png)

![The risk matrix before and after the recommendations](images/risk-matrix.png)

When the 3D window is open, a row of the worksheet places pins on the plant: where the consequence happens, the
relief device, the object that fails and the valve of the manual isolation.

![The pins of the stuck LV-100 in the 3D window](images/3d-lv100-stuck.jpg)

## The LOPA of the same causes

The file also holds a layer of protection analysis (**Process Safety > LOPA Study**) in each language, *Unit 100
LOPA* and *LOPA da Unidade 100*. It takes the six causes of severity 4 and 5 as scenarios, with the initiating
event frequencies of DWSIM's open-source catalog, and DWSIM checks each safeguard against the dynamic runs of the
HAZOP before it credits it. The high pressure trips of V-100 and V-200 are credited as SIFs of SIL 2, and the
team added the factors and the layers below.

| Hazardous event | Scenarios | Mitigated (per year) | Tolerable (per year) | Result |
|---|---|---|---|---|
| V-200 overpressure | PV-200 fails closed | 9E-06 | 1E-05 | Within the criterion with the V-200 trip at a PFD of 3E-03 (SIL 2), presence 0.1 and ignition 0.3 |
| V-200 overpressure by gas blow-by | LV-100 fails open | 1E-03 | 1E-05 | A SIF of SIL 1, with a planned PSV-200 for the blow-by already credited |
| V-100 loss of containment at the drain | the drain left open | 2E-03 | 1E-06 | A risk reduction of 2000 (SIL 3); because the cause is an operator error, the blind flange and car seal of action 2 come first |
| V-100 overpressure | the hydrate plug, PV-100 fails closed, PIC-100 fails low | 3E-03 | 1E-06 | Beyond SIL 3: change the design (V-100 can reach 44 bar g against an estimated design of 31.9 bar g) |

![The results of the LOPA](images/lopa-results.png)

## How to use the case

1. Open `hazop-two-stage-separation.dwxmz` and choose **Process Safety > HAZOP Study**. The study list at the
   top has *Unit 100 HAZOP* in English and *HAZOP da Unidade 100* in Portuguese.
2. Go through the tabs in order: the study and its team, the nodes, the worksheet of each node, the actions and
   the risk matrix.
3. Change something and see the study react: rank a cause, write a recommendation (each line becomes an
   action), or run a cause again in time.
4. Export the report to get the Word and PDF report, the worksheets in Excel, the action list and the P&ID with
   the nodes in colour.
5. Choose **Process Safety > LOPA Study** to see the scenarios, the layers DWSIM credits or refuses and why,
   the SIL targets and the hints.

The [process safety tutorial](https://dwsim.org/tutorials) builds this study step by step, from the first node
to the report.

## Files

- `hazop-two-stage-separation.dwxmz`: the flowsheet with the training plant, its dynamic setup, the two
  HAZOP studies and the two LOPA studies.
- `report-en/Unit 100 HAZOP - HAZOP report.pdf`: the report the study exports (60 pages, with the P&ID of the
  nodes, the worksheets, the dynamic scenarios with their trends, the risk matrix and the actions).
- `report-en/Unit 100 HAZOP - HAZOP worksheets.xlsx`: the study, a sheet per node and the actions.
- `report-en/Unit 100 LOPA - LOPA report.pdf` and `report-en/Unit 100 LOPA - LOPA worksheets.xlsx`: the report
  and the workbook of the LOPA, with the SIFs and the draft of their safety requirements specification.
- `report-pt/`: the same reports and worksheets of the Portuguese studies.
- `images/`: the screens shown above.

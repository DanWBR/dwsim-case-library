# Management of change of a two-stage separation train: a higher pressure in V-200, compared, requantified and recorded

**Category:** process-safety
**Status:** community
**DWSIM version:** 11.0
**DWSIM edition:** Patreon Edition (Process Safety, Management of Change window; the dynamic runs go through the Operator Training Simulator)
**Language:** English + Português
**Contributor:** Daniel Medeiros

> **Requirement.** The Management of Change window belongs to the Process Safety extension of DWSIM Patreon
> level 3, in the Classic and the cross-platform interfaces. The flowsheet is the training plant of the Operator
> Training Simulator, whose objects it uses, so it opens in the DWSIM Patreon Edition 11.0 or later. If you
> want to read the change without DWSIM, open the reports in PDF or the workbooks in Excel in the `report-en`
> and `report-pt` folders.

## Summary

This case takes the two-stage separation train of the [HAZOP and LOPA case](../hazop-two-stage-separation) through
a change. Operations wants to send more gas to the fuel gas header, so it asks to raise the set point of
**PIC-200**, which holds the pressure of **V-200**, from 8 to 9 bar. The change also raises the H alarm of
**PIT-200** from 10.5 to 11 bar, so that it doesn't sound in normal operation. The file holds the plant after the
change, a baseline of the plant as the HAZOP and LOPA studies saw it, and the change twice: **MOC-001** in English
and **MOC-002** in Portuguese.

![The flowsheet after the change, with the changed objects marked](moc-two-stage-separation.png)

## What DWSIM found

**The comparison.** The plant after the change differs from the baseline in two places, and both need attention
because they are safeguards of the HAZOP study: the set point of PIC-200 (8 to 9 bar) and the H alarm of PIT-200
(10.5 to 11 bar).

![The comparison](images/comparison.png)

**The impact.** Through the links of the studies, the change reaches 20 items. In each HAZOP study it reaches
node 3 V-200 and six of its causes: LV-100 fails open (gas blow-by), PV-200 fails closed, PV-200 stuck, the
measurement of PIC-200 fails low or high, and the pool fire under V-200. In each LOPA study it reaches scenario
6, PV-200 fails closed, through its PIT-200 alarm layer. For the training it reaches the operators of the PIT-200
alarms and of PIC-200, and two OTS scenarios that use PIT-200. Because the HH alarm didn't change, the
change doesn't reach the V-200 high pressure trip, which reads the HH alarm, or the low-alarm safeguards.

![The impact](images/impact.png)

**The numbers before and after.** DWSIM ran the 12 reached causes again on the plant after the change, with 8
dynamic runs. It worked on copies of the studies, so the "before" numbers are the ones the team approved. The
runs started from the stored state of the HAZOP study with the change on top.

| Cause | Number | Before | After |
|---|---|---|---|
| PV-200 fails closed | First alarm (H) | 02:15 | 02:25 |
| PV-200 fails closed | Limit (HH and the trip at 12 bar) | 03:00 | 02:55 |
| PV-200 fails closed | Process safety time | 00:45 | 00:30 |
| PV-200 fails closed | V-200 high pressure trip | 03:05 | 03:00 |
| PV-200 stuck | Highest PIT-200 | 9.06 bar | 9.88 bar |
| LV-100 fails open (gas blow-by) | Highest PIT-200 | 8.79 bar | 9.14 bar |
| LV-100 fails open (gas blow-by) | V-100 low level trip | 07:00 | 07:15 |

With V-200 one bar higher, the H alarm comes later and the limit sooner, so the operator has 30 s instead of
45 s between them. The trip still acts before the HH limit is passed, so the LOPA checks of the SIF still pass.

![The numbers before and after](images/before-after.png)

**The record.** DWSIM answered the screening from the comparison and the impact: yes to the safeguards, the
studies, the training and the documents, no to the chemistry and the limits. The team answered the procedures
and the people, and wrote two actions: test the PIT-200 H alarm at 11 bar before the start-up, and revise the
start-up procedure of V-200 for 9 bar. The change waits in review: the team revalidated node 3 V-200, and the
other items, the approvals and the pre-startup review are still open.

![The screening](images/record.png)

**The documents.** The Documents tab lists nine documents to revise. DWSIM lists eight of them: the alarm and
set point list and the control system configuration (from the two differences), the reports of the HAZOP and
LOPA studies, the training material, and the procedures that the team's screening answer asks for. The team
added the start-up procedure of V-200. The alarm list is already revised, and the other eight are pending.
**Write drafts...** writes the documents that DWSIM can generate from the flowsheet after the change (the PFD,
the P&ID with the change marked, the lists, the cause and effect matrix, the reports of the studies), and the
`report-en` folder has the draft of the alarm and set point list, with the row of PIT-200 filled.

![The documents](images/documents.png)

The P&ID of the report marks the changed objects in orange, the PIC-200 loop and the PIT-200 indicator included.

![The P&ID with the change marked](images/pid-marked.png)

## How to use the case

1. Open `moc-two-stage-separation.dwxmz` and choose **Process Safety > Management of Change**. The Change list
   at the top has MOC-001 in English and MOC-002 in Portuguese.
2. Go through the tabs: the change and its plant before (Changes), what changed (Comparison), what it reaches
   (Impact), the numbers before and after (Requantification), the documents to revise (Documents), the record
   (Record) and the baseline (Baselines). The **Hints** button shows DWSIM's hints.
3. Change something else on the flowsheet, such as the HH alarm of PIT-200 or the set of a relief valve, and
   press **Compare**: the comparison, the impact and the record follow.
4. Answer the impact items, complete the record and close the change: the HAZOP and LOPA studies get a revision,
   and the plant after the change becomes the next baseline.
5. Export the report to get the Word and PDF report, the workbook and the P&ID with the change marked.

The [process safety tutorial](https://dwsim.org/tutorials) explains each step on pages 14 and 15.

## Files

- `moc-two-stage-separation.dwxmz`: the flowsheet after the change, with its dynamic setup, the HAZOP and LOPA
  studies of the [HAZOP and LOPA case](../hazop-two-stage-separation), the baseline and the two changes.
- `report-en/MOC-001 - MOC report.pdf`: the report of the change (8 pages: the change, what changed with the
  flowsheet and the P&ID marked, the impact, the numbers before and after, the documents, the screening, the actions, the
  approvals and the pre-startup review).
- `report-en/MOC-001 - MOC workbook.xlsx`: the same tables, a sheet each.
- `report-en/MOC-001 - Alarm and set point list.xlsx`: the draft of the alarm and set point list that DWSIM
  wrote for the change.
- `report-pt/`: the report, the workbook and the alarm list draft of MOC-002, in Portuguese.
- `images/`: the screens shown above.

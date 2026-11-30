# A/B Experiment Brief – RouteLogic (B2B)

**Feature:** B1 – One-Click Compliance Checklist  
**Status:** Pre-launch experiment design (not yet conducted)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B1 – One-Click Compliance Checklist |
| Persona | Frontline coordinators responsible for managing daily dispatch operations. |
| Expected outcome | Reduce manual work and enable coordinators to complete compliance checks faster without increasing errors. |
| Primary success metric | Average compliance check completion time (minutes). |
| Baseline (average time) | 14.6 minutes per compliance check (current baseline). |
| Guardrail metric | Compliance error rate. |
| Guardrail boundary | Non-inferiority margin: TBD by compliance owner before launch |
| Second guardrail | Not specified (optional) |
| Minimum Detectable Effect (MDE) | 3-minute reduction (approximately 20.5% improvement); proposed minimum worthwhile saving |
| Business target | 8.0 minutes per check (6.6-minute reduction, approximately 45%) |
| Sample size per arm | To be calculated using baseline time variability and a continuous-outcome sample size method |
| Traffic split | Proposed 50/50 – Control vs. Variant, subject to feasible coordinator-level assignment |
| Test duration | 4 weeks (pilot) |
| Significance threshold | p < 0.05 (95% confidence level) |

## Control vs. Variant

**Control (A):** Frontline coordinators complete compliance checks using the existing manual workflow, entering and reviewing information across multiple steps without automatic pre-filling. The average compliance check takes 14.6 minutes, slowing down daily operations.

**Variant (B):** B1 – One-Click Compliance Checklist.

- **Dashboard:** Select a compliance check and open the pre-filled checklist with one click.
- **Compliance Checklist:** Display, review, edit, and validate pre-filled information before submission.
- **Confirmation:** Confirm successful submission and display completion status.

The tested change is the one-click pre-filled checklist experience using confirmed existing records.

Completion time will be recorded silently in both groups. Submission validation will be matched across groups before launch to isolate the effect of pre-filling.

**Held constant (isolation check):** Both groups will use the same compliance fields, data sources, submission requirements, and accuracy standards.

Completion time will be measured from opening a check on the dashboard until successful submission, without displaying the timer to users.

The same required-field validation rules must apply to both groups. This must be confirmed before launch.

No changes to regulatory rules, reporting, shift handoff, driver alerts, or other RouteLogic features.

The only intended difference is the one-click pre-filled checklist experience in Variant B.

## Hypothesis
> We believe that introducing B1 – One-Click Compliance Checklist for frontline coordinators will reduce average compliance check completion time by at least 3 minutes from the 14.6-minute baseline, toward our business target of 8 minutes, during a 4-week pilot, without an unacceptable increase in compliance errors.

## Shipping criteria

These are **proposed pre-committed decision rules**. The sample size, audit-based error definition, acceptable error-rate margin, and other safety thresholds remain **TBD** and must be approved before a real experiment begins.

> **SHIP:** Launch if the variant demonstrates a statistically significant reduction in average completion time (p < 0.05), with an observed reduction of at least 3 minutes, and all pre-agreed compliance accuracy guardrails are satisfied.

> **ITERATE:** Improve and retest if the result is promising but the observed saving is below 3 minutes, provided safety requirements are met.

> **INVESTIGATE:** Review inconclusive results, insufficient sample size, inconsistent measurement, unexpected segment differences, or uncertain compliance accuracy.

> **KILL:** Reject the current variant if a sufficiently powered experiment demonstrates no meaningful improvement or unacceptable safety risks.

> **DECISION DATE:** End of the 4-week pilot. Sample size and compliance guardrail thresholds must be confirmed before the experiment begins.

## Pre-launch validation required

- Confirm whether the current control workflow blocks incomplete submissions; match required-field validation between arms or revise what effect the experiment can attribute to pre-fill.
- Define identical start and end events for timing, and record time without displaying it to either group during the experiment.
- Choose randomization at the coordinator level (or depot level if work is shared), then account for clustering in the analysis.
- Calculate sample size using historical variation in check duration, coordinator-level correlation, and actual available coordinators; confirm feasibility within four weeks.
- Agree on an audit-based compliance error definition, acceptable error-rate margin, and safety stop rule before launch.
- Treat underpowered or inconclusive results as **INVESTIGATE**, not automatic **KILL**.

**Interpretation note:** Prototype test timings and simulated submissions are not evidence of real time savings or compliance accuracy.

---
type: plan
status: temporary
---

# Provisional measurement and processing baseline

This is a provisional planning baseline, not an approved protocol. It distinguishes the current proseminar assignment from possible later publication work. The current assignment measures the **back squat only**, comparing **QwikVBT and RepOne against Vicon**. LFTVBT is not part of the current assignment.

**Reference:** Renner A, Mitter B, Baca A (2024), [Concurrent validity of novel smartphone-based apps monitoring barbell velocity in powerlifting exercises](https://doi.org/10.1371/journal.pone.0313919).

## Replication baseline

Use the Renner study as a methodological reference, not as evidence that its full exercise or device scope applies to this assignment:

- **Current assignment design:** concurrent measurement of back-squat barbell velocity across the assignment's loading conditions.
- **Devices and criterion:** QwikVBT and RepOne are the comparators; Vicon-derived barbell trajectory and velocity are the criterion reference. RepOne is not ground truth.
- **Exercise scope:** back squat only for the current assignment. Renner's bench-press and deadlift procedures are contextual reference material, not part of the current assignment.
- **Renner loading reference:** Renner used single repetitions at 45%–90% of recent competition best, in 5% increments and rounded to the nearest 2.5 kg, stopping when a lift was unsuccessful or judged too heavy. This is a literature reference; do not assume it describes the assignment's actual loading schedule.
- **Vicon acquisition — confirmed for this study by the researcher:** 200 Hz sampling and reflective markers arranged at both lateral ends of the barbell. The marker size and exact placement/orientation remain to be verified.
- **Renner's Vicon setup for comparison:** twelve Vicon V8 infrared cameras, 26 mm reflective markers at each lateral end of the barbell, and Nexus 2.14.
- **Vicon processing baseline from Renner:** fourth-order Butterworth filtering with phase correction and a 10 Hz cutoff applied to position; derive velocity from the filtered trajectory.
- **Rep detection reference:** instantaneous velocity threshold of 0.02 m/s plus a 10 cm displacement threshold to reject small unrack/rerack movements. Renner cross-checked detections against reconstructed 3D barbell movement.
- **Primary velocity outcome:** mean concentric velocity.
- **Statistical reference:** exercise-specific comparisons, including mixed-effects models with participant-level random intercepts and slopes; report bias, proportional bias, random error and absolute error. Renner used Bayesian estimation and posterior summaries.

The 200 Hz sampling and bar-end marker arrangement are confirmed from the researcher's recollection. Other Renner-derived values remain proposed until checked against study records. Treat the filtering and event-detection values as candidate methods, not unquestioned rules.

## Study-specific items to confirm

The following details are not yet established in this repository. Do not infer them from Renner:

- participant number, inclusion criteria and ethics approval;
- exact exercise variants, order, warm-up, rest periods and loading schedule;
- whether the present study used the same single-repetition progressive loading design;
- RepOne hardware, firmware/app version and attachment position;
- Vicon camera model/count, Nexus version and calibration procedure;
- marker size, exact placement/orientation, marker labels, gap-filling and reconstruction settings;
- coordinate system and the precise Vicon reference trajectory corresponding to each device's measurement point;
- filtering implementation and whether the 10 Hz cutoff is appropriate for the present capture setup;
- operational definitions of concentric onset/offset and handling of failed, ambiguous or incomplete repetitions;
- primary and secondary outcomes, sample-size rationale and final statistical analysis plan.

## Possible later LFTVBT work

LFTVBT is outside the current proseminar assignment. The later publication study may include it; if it does not, the existing LFTVBT data are intended for a separate later publication. The scope, protocol, ethics approval and permitted use of those data must be determined prospectively with the relevant institution/ethics body. This note does not establish that existing LFTVBT data are approved for publication.

## Processing principles

1. Preserve raw Vicon files unchanged in institution-approved storage; do not commit participant-level or identifiable data to this public repository.
2. Keep acquisition, reconstruction, filtering, event detection, metric calculation and statistical analysis as separate reproducible stages.
3. Retain marker trajectories and per-repetition quality-control outputs sufficient to audit every accepted or excluded repetition.
4. Implement Renner's thresholds as an initial candidate. Validate event detection against plotted trajectories and manual review before batch processing.
5. Define the Vicon trajectory/reference point to match the physical point measured by each comparator. Do not assume that one bar-end marker is automatically equivalent to the RepOne tether or QwikVBT's measured point.
6. Record all deviations from the Renner method and their rationale.

## Next step

Reconcile this baseline against the actual study setup and any lab notes or acquisition records. Then promote confirmed methods into the approved protocol and define the Vicon processing specification before importing or analysing study data.

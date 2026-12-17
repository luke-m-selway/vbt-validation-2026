---
type: plan
status: temporary
---

# Renner-based replication protocol

This is a provisional planning baseline for the LFTVBT-versus-RepOne validation study using Vicon as the criterion reference. It is not an approved protocol and does not establish that the present study used every Renner procedure unchanged.

**Reference:** Renner A, Mitter B, Baca A (2024), [Concurrent validity of novel smartphone-based apps monitoring barbell velocity in powerlifting exercises](https://doi.org/10.1371/journal.pone.0313919).

## Replication baseline

Use the Renner study as the starting point for study design and Vicon processing:

- **Design:** concurrent measurement of barbell velocity across powerlifting exercises and a range of loads.
- **Criterion:** Vicon-derived barbell trajectory and velocity. RepOne is a comparator, not ground truth.
- **Exercises:** squat, bench press and deadlift; Renner allowed conventional or sumo deadlift according to the participant's competition style.
- **Loading:** Renner used single repetitions at 45%, 50%, 55%, 60%, 65%, 70%, 75%, 80%, 85% and 90% of recent competition best, rounded to the nearest 2.5 kg, stopping when a lift was unsuccessful or judged too heavy.
- **Vicon acquisition:** twelve Vicon V8 infrared cameras, 200 Hz, with 26 mm reflective markers on each lateral end of the barbell.
- **Vicon processing:** Nexus 2.14; fourth-order Butterworth filtering with phase correction and a 10 Hz cutoff applied to position; derive velocity from the filtered trajectory.
- **Rep detection reference:** instantaneous velocity threshold of 0.02 m/s plus a 10 cm displacement threshold to reject small unrack/rerack movements. Renner cross-checked detections against reconstructed 3D barbell movement.
- **Primary velocity outcome:** mean concentric velocity.
- **Statistical reference:** exercise-specific comparisons, including mixed-effects models with participant-level random intercepts and slopes; report bias, proportional bias, random error and absolute error. Renner used Bayesian estimation and posterior summaries.

These values are a literature-derived starting point. Confirm each against the actual study records before treating it as the study's final method.

## Study-specific items to confirm

The following details are not yet established in this repository. Do not infer them from Renner:

- participant number, inclusion criteria and ethics approval;
- exact exercise variants, order, warm-up, rest periods and loading schedule;
- whether the present study used the same single-repetition progressive loading design;
- LFTVBT hardware/software/version and acquisition settings;
- RepOne hardware, firmware/app version and attachment position;
- Vicon camera model/count, Nexus version, sampling frequency and calibration procedure;
- marker size, placement, marker labels, gap-filling and reconstruction settings;
- coordinate system and the precise Vicon reference trajectory corresponding to each device's measurement point;
- filtering implementation and whether the 10 Hz cutoff is appropriate for the present capture setup;
- operational definitions of concentric onset/offset and handling of failed, ambiguous or incomplete repetitions;
- primary and secondary outcomes, sample-size rationale and final statistical analysis plan.

## Processing principles

1. Preserve raw Vicon files unchanged in institution-approved storage; do not commit participant-level or identifiable data to this public repository.
2. Keep acquisition, reconstruction, filtering, event detection, metric calculation and statistical analysis as separate reproducible stages.
3. Retain marker trajectories and per-repetition quality-control outputs sufficient to audit every accepted or excluded repetition.
4. Implement Renner's thresholds as an initial candidate, not an unquestioned rule. Validate event detection against plotted trajectories and manual review before batch processing.
5. Define the Vicon trajectory/reference point to match the physical point measured by each comparator. Do not assume that one bar-end marker is automatically equivalent to the RepOne tether or LFTVBT measurement point.
6. Record all deviations from the Renner method and their rationale.

## Next step

Reconcile this baseline against the actual study setup and any lab notes or acquisition records. Then promote confirmed methods into the approved protocol and define the Vicon processing specification before importing or analysing study data.

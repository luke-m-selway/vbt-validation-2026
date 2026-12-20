# VBT validation study

Study materials for evaluating barbell-velocity measurements from LFTVBT and RepOne against a Vicon motion-capture reference.

Vicon is the criterion measurement system; RepOne is a comparator, not ground truth. This repository owns the study protocol, Vicon setup and processing, analysis, and study-specific results. Device implementation remains in [vbt-device](https://github.com/luke-m-selway/vbt-device).

## Working areas

- [`PROJECT_PLAN.md`](PROJECT_PLAN.md) — major work packages, current progress and known team contributions.
- `protocol/` — approved study procedures and acquisition details.
- `vicon/` — capture configuration, marker model, processing, and quality control.
- `analysis/` — analysis code and reproducible outputs.
- `data/` — local data only; participant-level or identifiable data must not be committed.

Start with the existing [Renner study examination](https://github.com/luke-m-selway/vbt-device/blob/main/docs/research/vicon/renner-2024/EXAMINATION.md) for a review of the published Vicon methods and released materials. It is a literature reference, not this study's protocol.

Do not put participant-level data, identifiable recordings, raw motion-capture files, or confidential study documents in this public repository. Use institution-approved storage and access controls.

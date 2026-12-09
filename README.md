[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001132-blue)](https://doi.org/10.82901/nemar.nm001132)

# Open data: EEG correlates of detection and identification awareness for digits and letters

## Overview

BIDS-EEG (`BIDS 1.10.0`, `DatasetType: raw`) conversion of the raw `24-bit` BioSemi `.bdf` recordings from **Open data: EEG correlates of detection and identification awareness for digits and letters** (`https://doi.org/10.17045/sthlmuni.26879077.v1`, `https://su.figshare.com/articles/dataset/Open_data_EEG_correlates_of_detection_and_identification_awareness_for_digits_and_letters/26879077`, `v1`, `CC-BY-4.0`), accompanying Wiens (2026, *Neuropsychologia*, `222`, `109371`, `https://doi.org/10.1016/j.neuropsychologia.2026.109371`).

## Cohort structure and subject/task label key (`60` participants, `26.47` hours)

The upstream Stockholm University Figshare `v1` release distributes two independent preregistered experiments that both numbered participants starting from `id01`. To ensure a strict one-to-one mapping between real human participants and BIDS `sub-*` directories (`60` distinct individuals across `60` continuous BDF recordings, `26.469985` hours total):

- **Experiment 1 (`sub-exp1s07` to `sub-exp1s39`, `31` participants, `31` BDFs from `Experiment_1.zip`):** `31` recruited healthy adults pseudo-randomly assigned upon arrival to either:
  - **`task-digit` (`16` participants, `data/digit/bdf/id<NN>_digit.bdf`):** Visual digit awareness staircase task.
  - **`task-letter` (`15` participants, `data/letter/bdf/id<NN>_letter.bdf`):** Visual letter/digit awareness staircase task.
- **Experiment 2 (`sub-exp2s01` to `sub-exp2s29`, `29` participants, `29` BDFs from `Experiment_2.zip`):** `29` recruited healthy adults (`data/bdf/id01.bdf`–`id29.bdf`; note `1` participant was excluded from downstream ERP analyses in Section 5.2 of Wiens 2026 due to response pattern, leaving `N = 28` analyzed while all `29` raw BDF recordings are deposited upstream and included here) performing:
  - **`task-digit` (`29` participants):** Visual small (`5x7 mm`) and big (`20x30 mm`) digit (`3, 4, 6, 7`) detection and identification awareness staircase task.

## Acquisition and channel configuration

- **Hardware (`512.0 Hz`, Stockholm, `50 Hz` mains):** Recorded with a **BioSemi ActiveTwo** system (`BioSemi, Amsterdam, Netherlands`) and **Electro-Cap International** cap at `512.0 Hz` using standard `CMS/DRL` active reference/ground and a hardware decimation low-pass filter (`-3 dB` at `102.4 Hz`, stored as `104.0 Hz` in BDF headers).
- **Channel types (`72` channels per BDF):** `64` scalp `EEG` electrodes (`A1`–`A32`, `B1`–`B32`, standard `10-20` positions, `units = uV`), `6` auxiliary `MISC` channels (`GSR1`, `GSR2`, `Plet`, `Temp`, plus `Erg1`/`Erg2` in `53` files or `Audio`/`Photo` in `7` files, including the corner-screen photodiode sensor), `1` `RESP` channel (`Resp`), and `1` `TRIG` channel (`Status`).
- **Header dates and repository scope:** All `60` BDF headers carry anonymized start dates (`01.01.85`) and `*_scans.tsv` records `acq_time = n/a`. All `60` raw BDF recordings across Experiment 1 (`31` BDFs) and Experiment 2 (`29` BDFs) are converted here; derived statistical outputs and MNE scripts (`CompleteResults`) are not part of this BIDS deposit and remain at the upstream Figshare record.

## Events

The `*_events.tsv` files contain the `25,520` BioSemi `Status` trigger transitions extracted from the recordings' own digital trigger channel (`bits 1–8`), and `task-digit_events.json` / `task-letter_events.json` document the columns.
<!-- enrich_events -->

## Source, citation, licence, and ethics (`2026-12-06`)

- **Upstream dataset (`SourceDatasets`):** Stefan Wiens (2025). *Open data: EEG correlates of detection and identification awareness for digits and letters* (`v1`). Stockholm University Figshare, `https://doi.org/10.17045/sthlmuni.26879077.v1`.
- **Associated publication:** Wiens, S. (2026). *Neuropsychologia*, `222`, `109371` (`https://doi.org/10.1016/j.neuropsychologia.2026.109371`).
- **Licence:** `CC-BY-4.0` (Creative Commons Attribution 4.0 International, matching Stockholm University Figshare `v1`; see `LICENSE`).
- **Ethics approval (`EthicsApprovals`):** `"The study was approved by the Swedish Ethical Review Authority (2022-06409-01)."` (verbatim from Wiens, 2026, Sections 2.1 and 5.2).

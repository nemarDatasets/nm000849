[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000849-blue)](https://doi.org/10.82901/nemar.nm000849)

# FlexElectronicsLab/fNIRS_rigid-arithmetic-3bank

BIDS-NIRS derivative (SNIRF) of preprocessed, epoched haemoglobin concentrations from a mental-arithmetic experiment with a wearable rigid three-bank forehead fNIRS device.

## Source

- https://github.com/FlexElectronicsLab/fNIRS_rigid-arithmetic-3bank (commit 2e4af51ec4dbb76185755b5dfc3084ebced51756)
- The author list credits the source repository owner, FlexElectronicsLab, followed by the six researchers in the citation requested by the laboratory.
- Paper: M. Victorio, J. Dieffenderfer, T. Songkakul, J. Willeke, A. Bozkurt, V. A. Pozdin, Biosensors 15(2), 92 (2025), https://doi.org/10.3390/bios15020092
- Licence: © 2026 Flexible Electronic Lab. CC-BY-NC-4.0, as stated in the [source licence](https://github.com/FlexElectronicsLab/fNIRS_rigid-arithmetic-3bank/blob/2e4af51ec4dbb76185755b5dfc3084ebced51756/LICENSE.md) and the [laboratory’s attribution notice](https://github.com/FlexElectronicsLab/fNIRS_rigid-arithmetic-3bank/blob/2e4af51ec4dbb76185755b5dfc3084ebced51756/README.md). LICENSE contains the standard licence text. Use is restricted to non-commercial purposes.

## Dataset type: derivative

The [CSV documentation](https://github.com/FlexElectronicsLab/fNIRS_rigid-arithmetic-3bank/blob/2e4af51ec4dbb76185755b5dfc3084ebced51756/CSV/README.md) gives a sampling rate of 10 Hz and defines the activity labels. The laboratory used HOMER to convert its measurements. The source CSV files contain oxygenated and deoxygenated haemoglobin concentrations, not raw continuous recordings. The paper states that the ADC data were low-pass filtered at 2 Hz before conversion with the modified Beer-Lambert law. Signal values were not filtered, resampled, cropped or rescaled during this conversion. The raw ADC values are not in the release.

## Scope

All ten participant CSV files in the [pinned GitHub release](https://github.com/FlexElectronicsLab/fNIRS_rigid-arithmetic-3bank/tree/2e4af51ec4dbb76185755b5dfc3084ebced51756) contributed data. The other five source files are documentation, licence text and a web page. Five participants contributed ten blocks each and five contributed six each. The release contains no raw ADC files in its RAW directory, only a README. The wrist occlusion and breath-holding tests described in the paper are outside this arithmetic dataset.

## Contents

- 10 subjects (sub-01 to sub-10), 80 SNIRF recordings, 5.558 hours of blocks in total; task label `mentalarithmetic`.
- Each released trial block is one run of 250.1 s: a baseline starting 10 s before the task, a 2-minute arithmetic segment and a 2-minute rest segment. The time column restarts in each block, so the intervals between blocks are unknown. Run numbers follow the order of the blocks in the source CSV files, where all `mod` blocks come before all `hard` blocks; the study protocol instead alternated three-digit addition, rest, two-digit addition and rest in each cycle.
- Each block contains 2,501 samples per channel at the acquisition rate of 10 Hz. Each of the three banks contributes one NIRSCWHBO and one NIRSCWHBR channel, for six channels per block. Wavelengths reported by the paper: 660 nm and 840 nm. The release states no channel units; SNIRF stores unknown 3D optode coordinates as NaN. The source README reports nominal separations of 20, 17.5 and 15 mm for banks 1, 2 and 3.
- In runs 1 to 5 of `sub-03`, the HbO series of banks 2 and 3 (`S2_D2 hbo` and `S3_D3 hbo`) are identical in every sample. The same columns are identical in the source file (`Participant_03.csv`), and the release does not explain it. Both channels keep the status `good`; do not treat them as independent measurements.
- Event labels `baseline`, `mod`, `hard` and `resting` are copied from the `label` column of the CSV files. The repository overview calls the two arithmetic conditions math2 and math3. The CSV documentation uses the labels in the files: `mod` is a 2-minute segment of moderate math (2-digit), `hard` is a 2-minute segment of hard math (3-digit), and `resting` is the 2-minute segment after each math segment.
- There are 40 moderate and 40 hard blocks. In the event tables, baseline includes the sample at source time zero, so arithmetic starts 10.1 s after the first sample and rest starts at 130.1 s.
- The paper and source README describe two protocols: participants 1-5 (5 cycles) and participants 6-10 (3 cycles, longer rest before and after). The released blocks do not contain the full pre-session or post-session rest periods.
- participants.tsv lists participant_id only. Subject numbers follow the participant numbers of the release.
- derivatives/neuralreport/: the QC summary covers all 80 recordings. The light-tier HTML report uses a subset of three participants.
- code/: conversion, processing and quality-control scripts and reports, kept for reference (see code/README). The channel summaries are in code/qc/.

## What is not included

This copy omits three generated plots, internal paper comparison notes and the conversion inventory. The source snapshot, participant label table and paper were removed on 2026-12-25. The links above lead to the original data and article.

## Ethics

The [Institutional Review Board Statement](https://pmc.ncbi.nlm.nih.gov/articles/PMC11853267/) reads, "The study was conducted in accordance with the Declaration of Helsinki and approved by the Institutional Review Board of Florida International University (FIU 22-0506)." The Informed Consent Statement reads, "Informed consent was obtained from all the subjects involved in the study."

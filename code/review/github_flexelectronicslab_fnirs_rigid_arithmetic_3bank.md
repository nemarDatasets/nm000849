VERDICT: PASS

# QA review: github_flexelectronicslab_fnirs_rigid_arithmetic_3bank (github:flexelectronicslab/fnirs_rigid-arithmetic-3bank), converter ca02b73ce3, epochs reader (csv_blocks)

Reviewer: lane 9 verify w2b, 2026-11-05 ~12:40Z. Tree R6/work/<ID>/bids (STATE gated_ok 12:13:23Z, fb-l9-l9-w2w-01-ca02b73ce3).

## Summary
There are 10 participant CSV files (HOMER-converted HbO/HbR, 3 optode banks, 10 Hz). Each file stacks 2501-row trial blocks
(10 s pre-segment, 120 s math, 120 s rest), and the time column restarts at -10 s in each block. The tree has 80 runs
(P1-5 10 blocks, P6-10 6 blocks), DatasetType derivative, RecordingType epoched and 240 events from the label column. I
compared data, channel mapping, wavelengths, licence and paper DOI with the downloaded release and the paper. All match.
There are no P0/P1 findings. One P2 is that the run index is file order, not acquisition order.

## Findings

### P2-1 Run numbers follow file order (all 2-digit blocks first), not the acquisition order
- Evidence: the label/trial sequence in CSV/Participant_06.csv is mod_1 resting_1 mod_2 ... mod_3 resting_3 hard_1 ... hard_3
  resting_3 (Participant_01: mod_1..5, then hard_1..5). The release README protocol says that each cycle is "2 minutes of 3-digit
  math, 2 minutes of rest, 2 minutes of 2-digit math, 2 minutes of rest". So run-1..3 of sub-06 are the three 2-digit (mod)
  blocks, and run-4..6 are the 3-digit (hard) blocks. They are not interleaved as they were recorded. known_gaps says "the runs
  are the released trial blocks in file order", but it does not say that this differs from the recording order.
- Fix (config known_gaps[0]): append "; the files list all 2-digit (mod) blocks first and then all 3-digit (hard) blocks,
  while the README protocol alternates 3-digit and 2-digit math in each cycle, so the run index is not the recording order
  (which the release does not give)".

### P3-1 README "Original description" is cut mid-sentence
- "... captured during mental" (repository description shortened by the converter). Cosmetic. Shorten at a word/sentence
  boundary or add "[...]".

### P3-2 Authors
- dataset_description Authors = ["FlexElectronicsLab"] (repository owner; validator TOO_FEW_AUTHORS). The release README names
  the paper authors (M. Victorio, J. Dieffenderfer, T. Songkakul, J. Willeke, A. Bozkurt, V.A. Pozdin). Optional `authors` key
  with that README quote as evidence.

### P3-3 Known issues item 2 is not an issue
- "The probe wavelengths (660, 840 nm) come from the release's RAW README and the paper; the converted files hold HbO/HbR
  only" is true, but it is provenance, not a problem. It could move to the Conversion notes. Optional.

## Checks performed
- Gate: validator 0 errors (252 warnings: SIDECAR_KEY_RECOMMENDED 251, TOO_FEW_AUTHORS 1); round trip 80/80 data_exact,
  time_equal, MNE 80/80; events expected 240 = tsv 240 (from the source label column, counted independently); privacy 0 findings
  in 346 files. tokens_checked 0 is plausible: subject codes are plain numbers 01-10 (subject_map 01->01 ...), and no names or
  dates are in the CSVs (columns Hbb_bk1-3, HbO_bk1-2, HOb_bk3, label, User = participant number, trial, time).
- Independent data check (python, h5py vs csv): Participant_06.csv has 6 blocks of 2501 rows. Blocks 1 and 6 equal
  sub-06 run-1 / run-6 exactly, with the measurementList mapping S<k> HbO = HbO_bk<k> (HOb_bk3 for bank 3) and S<k> HbR = Hbb_bk<k>.
  time -10.0 .. 240.0 as in the source. probe/wavelengths [660, 840].
- Wavelength provenance: RAW/README.md legend "LED_1 - Bank_1, 840nm", "LED_2 - Bank_1, 660nm" (banks 2, 3 the same) was read
  in the download. Paper PMC11853267 (Europe PMC full text) has "... at two different wavelengths, and the chosen values were
  660 nm and 840 nm". Both match the config evidence and the README note.
- Licence CC-BY-NC-4.0 and DOI 10.3390/bios15020092: README.md quotes match ("CC BY-NC 4.0 International License", "please
  cite it as https://doi.org/10.3390/bios15020092").
- fs 10 Hz: CSV/README.md "Data collected at 10 Hz", and the time column steps by 0.1 s.
- Events: sub-06 run-1/2/6 events.tsv = baseline 0.0 s (10.1 s), mod/hard 10.1 s (120 s), resting 130.1 s (120 s), matching the
  CSV labels. The label meanings in events_note match CSV/README.md. The participants_note (P1-5 5 cycles, P6-10 3 cycles)
  matches the README.
- DatasetType derivative + GeneratedBy "Depositor processing (as released)" with the HOMER quote. The sidecar has RecordingType
  "epoched" and EpochLength 250.1. Each block is its own run.
- dataset_type_note: "RAW/ holds only a README" and "SNIRF 'coming soon'" (README writes "SMIRF - coming soon") are true for
  the download.

## Not covered
- The index.html file in the release (listed as not converted). The full paper text beyond the wavelength sentence.

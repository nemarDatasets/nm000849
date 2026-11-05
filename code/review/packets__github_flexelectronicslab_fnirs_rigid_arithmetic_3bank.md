# Review packet: github_flexelectronicslab_fnirs_rigid_arithmetic_3bank

- cid: github:flexelectronicslab/fnirs_rigid-arithmetic-3bank | family: table | census format: generic:csv | device: unknown | licence: unknown | census hours unknown | census participants 10
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/github_flexelectronicslab_fnirs_rigid_arithmetic_3bank/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/ca02b73ce3/scripts/fnirs_bids (commit ca02b73ce3)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/ca02b73ce3/scripts/fnirs_bids/configs/github_flexelectronicslab_fnirs_rigid_arithmetic_3bank.json

## Gate report
```json
{
 "id": "github_flexelectronicslab_fnirs_rigid_arithmetic_3bank",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 252,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 251,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 80,
  "ok": 80,
  "data_exact": 80,
  "n_times_ok": 80,
  "time_equal": 80,
  "mne_ok": 80
 },
 "events": {
  "expected": 240,
  "tsv": 240,
  "src_stim_rows": 240,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0,
  "onsets_beyond_recording": 0,
  "onset_unparsable": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 346,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 346,
 "bytes": 14188637,
 "subjects": 10,
 "hours": 5.558,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 10, 'duplicates_by_fingerprint': 0}; selected 80; ok 80; fail 0; subjects 10 (census measured 10); hours 5.558; subject rules {'regex': 80}
- errors: 0
- first and last recordings (of 80):
  - {"bids": "sub-01/nirs/sub-01_task-mentalarithmetic_run-1_nirs.snirf", "n_times_src": 2501, "n_times_out": 2501, "n_ch_src": 6, "data_exact": true, "time_equal": true, "events_src": 3, "events_tsv": 3, "events_from": "reader_stim", "fs": 10.0, "duration_s": 250.1, "pos_dim": 0, "mne_ok": true, "notes": ["events from the label column: each run of equal labels is one event (onset = its first time stamp, duration = its sample count / sampling rate)", "one epoch per run: the table stacks the epochs and the time column restarts at each epoch; time as stated in that column (epochs are separate segments; the gaps between them are not in the release)", "probe wavelengths [660.0, 840.0] nm (hemoglobin-only source file) from source README: RAW/README.md legend 'LED_1 - Bank_1, 840nm', 'LED_2 - Bank_1, 660nm' (same for banks 2, 3); paper doi 10.3390/bios15020092 (PMC11853267) 2.1.1: 'the chosen valu
  - {"bids": "sub-01/nirs/sub-01_task-mentalarithmetic_run-2_nirs.snirf", "n_times_src": 2501, "n_times_out": 2501, "n_ch_src": 6, "data_exact": true, "time_equal": true, "events_src": 3, "events_tsv": 3, "events_from": "reader_stim", "fs": 10.0, "duration_s": 250.1, "pos_dim": 0, "mne_ok": true, "notes": ["events from the label column: each run of equal labels is one event (onset = its first time stamp, duration = its sample count / sampling rate)", "one epoch per run: the table stacks the epochs and the time column restarts at each epoch; time as stated in that column (epochs are separate segments; the gaps between them are not in the release)", "probe wavelengths [660.0, 840.0] nm (hemoglobin-only source file) from source README: RAW/README.md legend 'LED_1 - Bank_1, 840nm', 'LED_2 - Bank_1, 660nm' (same for banks 2, 3); paper doi 10.3390/bios15020092 (PMC11853267) 2.1.1: 'the chosen valu
  - {"bids": "sub-01/nirs/sub-01_task-mentalarithmetic_run-3_nirs.snirf", "n_times_src": 2501, "n_times_out": 2501, "n_ch_src": 6, "data_exact": true, "time_equal": true, "events_src": 3, "events_tsv": 3, "events_from": "reader_stim", "fs": 10.0, "duration_s": 250.1, "pos_dim": 0, "mne_ok": true, "notes": ["events from the label column: each run of equal labels is one event (onset = its first time stamp, duration = its sample count / sampling rate)", "one epoch per run: the table stacks the epochs and the time column restarts at each epoch; time as stated in that column (epochs are separate segments; the gaps between them are not in the release)", "probe wavelengths [660.0, 840.0] nm (hemoglobin-only source file) from source README: RAW/README.md legend 'LED_1 - Bank_1, 840nm', 'LED_2 - Bank_1, 660nm' (same for banks 2, 3); paper doi 10.3390/bios15020092 (PMC11853267) 2.1.1: 'the chosen valu
  - {"bids": "sub-10/nirs/sub-10_task-mentalarithmetic_run-5_nirs.snirf", "n_times_src": 2501, "n_times_out": 2501, "n_ch_src": 6, "data_exact": true, "time_equal": true, "events_src": 3, "events_tsv": 3, "events_from": "reader_stim", "fs": 10.0, "duration_s": 250.1, "pos_dim": 0, "mne_ok": true, "notes": ["events from the label column: each run of equal labels is one event (onset = its first time stamp, duration = its sample count / sampling rate)", "one epoch per run: the table stacks the epochs and the time column restarts at each epoch; time as stated in that column (epochs are separate segments; the gaps between them are not in the release)", "probe wavelengths [660.0, 840.0] nm (hemoglobin-only source file) from source README: RAW/README.md legend 'LED_1 - Bank_1, 840nm', 'LED_2 - Bank_1, 660nm' (same for banks 2, 3); paper doi 10.3390/bios15020092 (PMC11853267) 2.1.1: 'the chosen valu
  - {"bids": "sub-10/nirs/sub-10_task-mentalarithmetic_run-6_nirs.snirf", "n_times_src": 2501, "n_times_out": 2501, "n_ch_src": 6, "data_exact": true, "time_equal": true, "events_src": 3, "events_tsv": 3, "events_from": "reader_stim", "fs": 10.0, "duration_s": 250.1, "pos_dim": 0, "mne_ok": true, "notes": ["events from the label column: each run of equal labels is one event (onset = its first time stamp, duration = its sample count / sampling rate)", "one epoch per run: the table stacks the epochs and the time column restarts at each epoch; time as stated in that column (epochs are separate segments; the gaps between them are not in the release)", "probe wavelengths [660.0, 840.0] nm (hemoglobin-only source file) from source README: RAW/README.md legend 'LED_1 - Bank_1, 840nm', 'LED_2 - Bank_1, 660nm' (same for banks 2, 3); paper doi 10.3390/bios15020092 (PMC11853267) 2.1.1: 'the chosen valu
- aggregates over recordings: {'data_exact': 80, 'time_equal': 80, 'mne_ok': 80, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 80, 'events_from_reader_stim': 80}

## Tree (top level + first subject; tree total 346 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- task-mentalarithmetic_events.json
- sub-01/nirs/sub-01_task-mentalarithmetic_run-6_channels.tsv
- sub-01/nirs/sub-01_task-mentalarithmetic_run-5_events.tsv
- sub-01/nirs/sub-01_task-mentalarithmetic_run-1_channels.tsv
- sub-01/nirs/sub-01_task-mentalarithmetic_run-2_nirs.snirf
- sub-01/nirs/sub-01_task-mentalarithmetic_run-2_nirs.json
- sub-01/nirs/sub-01_task-mentalarithmetic_run-2_channels.tsv
- sub-01/nirs/sub-01_task-mentalarithmetic_run-7_events.tsv
- sub-01/nirs/sub-01_task-mentalarithmetic_run-6_events.tsv
- sub-01/nirs/sub-01_task-mentalarithmetic_run-10_nirs.snirf

## dataset_description.json
```
{
  "Name": "fNIRS during mental arithmetic with a rigid probe (FlexElectronicsLab 2026)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "derivative",
  "License": "CC-BY-NC-4.0",
  "Authors": [
    "FlexElectronicsLab"
  ],
  "ReferencesAndLinks": [
    "https://github.com/FlexElectronicsLab/fNIRS_rigid-arithmetic-3bank",
    "https://doi.org/10.3390/bios15020092"
  ],
  "GeneratedBy": [
    {
      "Name": "Depositor processing (as released)",
      "Description": "Preprocessed/epoched as released by the depositor: this copy converts the released derivative files, not a raw recording. CSV/README.md: 'Files converted to oxygenated and deoxygenated hemoglobin concentrations using HOMER'. Each participant file stacks trial blocks (a baseline from -10 s, a 2-minute math segment and a 2-minute resting segment) and the time column restarts in every block. The raw ADC files are not in the release (RAW/ holds only a README; SNIRF 'coming soon'), and the continuous session cannot be rebuilt from the blocks."
    },
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "ca02b73ce3",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "URL": "https://github.com/FlexElectronicsLab/fNIRS_rigid-arithmetic-3bank"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.3390/bios15020092)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-02
sub-03
sub-04
sub-05
sub-06
sub-07
sub-08
sub-09
sub-10

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# FlexElectronicsLab/fNIRS_rigid-arithmetic-3bank

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Dataset type: derivative

- Preprocessed/epoched as released by the depositor: this copy converts the released derivative files, not a raw recording. CSV/README.md: 'Files converted to oxygenated and deoxygenated hemoglobin concentrations using HOMER'. Each participant file stacks trial blocks (a baseline from -10 s, a 2-minute math segment and a 2-minute resting segment) and the time column restarts in every block. The raw ADC files are not in the release (RAW/ holds only a README; SNIRF 'coming soon'), and the continuous session cannot be rebuilt from the blocks.
- dataset_description.json therefore says DatasetType "derivative", with this statement in GeneratedBy.
- Each released epoch (trial segment) is its own run (sidecar RecordingType "epoched"); epochs are separate segments, they were not joined, and the time between them is not in the release.

## Original description (repository metadata, shortened)

fNIRS dataset collected using custom miniaturized rigid device with 3 banks on FP1, captured during mental

## Source

- Repository: github (github:flexelectronicslab/fnirs_rigid-arithmetic-3bank)
- URL: https://github.com/FlexElectronicsLab/fNIRS_rigid-arithmetic-3bank
- Creators (repository metadata): FlexElectronicsLab
- Publication year: 2026
- Licence stated by the source: CC-BY-NC-4.0
- Associated paper: doi:10.3390/bios15020092 (Wearable Wireless Functional Near-Infrared Spectroscopy System for Cognitive Activity Monitoring) [dataset config (reviewed)]

## Contents of this copy

- Recordings converted: 80 of 80 selected (table files in the release); subjects: 10; total duration: 5.558 h.
- fNIRS recording files found by the census, by format: {'table': 10}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'html': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): mentalarithmetic.
- Wavelengths (census, nm): 660; 840.
- Signal type (census): Hb concentration (table names/headers).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 240, 'NIRSCWHBR': 240}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 10 converted subjects. Only participant_id is given as a column; see the notes below for what the release states about the participants.
- README.md: 10 participants; participants 1-5 followed 5 cycles and participants 6-10 followed 3 cycles of math/rest (different baseline lengths).

## Conversion

- Epoch-only release files (each epoch written as its own run) were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR; BIDS types NIRSCWHBO/NIRSCWHBR); values are unchanged. Each optode bank is written as one source-detector pair, bank k = S<k>_D<k> (separations stated by the README: 20 mm bank 1, 17.5 mm bank 2, 15 mm bank 3); no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled by this conversion (the released files are already processed by the depositor, see Dataset type). The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 80 of 80 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: events from the label column: each run of equal labels is one event (onset = its first time stamp, duration = its sample count / sampling rate); one epoch per run: the table stacks the epochs and the time column restarts at each epoch; time as stated in that column (epochs are separate segments; the gaps between them are not in the release); probe wavelengths [660.0, 840.0] nm (hemoglobin-only source file) from source README: RAW/README.md legend 'LED_1 - Bank_1, 840nm', 'LED_2 - Bank_1, 660nm' (same for banks 2, 3); paper doi 10.3390/bios15020092 (PMC11853267) 2.1.1: 'the chosen values were 660 nm and 840 nm'.

## Known issues

- The Hb unit is not stated in the release (channels.tsv units n/a).
- The probe wavelengths (660, 840 nm) come from the release's RAW README and the paper; the converted files hold HbO/HbR only.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (e) none.

## Events

- 240 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- trial_type is the release's label column (baseline; mod = 2-minute moderate math, 2-digit; hard = 2-minute hard math, 3-digit; resting = 2-minute segment after each math segment, as defined in CSV/README.md); each run of equal labels is one event.

## Known gaps

- Epoch-only release: the runs are the released trial blocks in file order (run 1..N per participant); the release's trial column restarts for each math type, so the math type is given by the events; the long resting baselines of the protocol are not in the CSV files.


```
## sample sub-01/nirs/sub-01_task-mentalarithmetic_run-10_nirs.json
```
{
  "TaskName": "mentalarithmetic",
  "SamplingFrequency": 10.0,
  "NIRSChannelCount": 6,
  "NIRSSourceOptodeCount": 3,
  "NIRSDetectorOptodeCount": 3,
  "RecordingDuration": 250.1,
  "RecordingType": "epoched",
  "EpochLength": 250.1
}

```
## sample sub-01/nirs/sub-01_task-mentalarithmetic_run-10_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 hbo	NIRSCWHBO	S1	D1	n/a	n/a	good
S1_D1 hbr	NIRSCWHBR	S1	D1	n/a	n/a	good
S2_D2 hbo	NIRSCWHBO	S2	D2	n/a	n/a	good
S2_D2 hbr	NIRSCWHBR	S2	D2	n/a	n/a	good
S3_D3 hbo	NIRSCWHBO	S3	D3	n/a	n/a	good
S3_D3 hbr	NIRSCWHBR	S3	D3	n/a	n/a	good

```
## sample sub-01/nirs/sub-01_task-mentalarithmetic_run-10_events.tsv
```
onset	duration	trial_type	value
0.0	10.1	baseline	1.0
10.1	120.0	hard	1.0
130.1	120.0	resting	1.0

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
D1	detector	n/a	n/a	n/a	n/a	n/a	n/a
D2	detector	n/a	n/a	n/a	n/a	n/a	n/a
D3	detector	n/a	n/a	n/a	n/a	n/a	n/a

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```

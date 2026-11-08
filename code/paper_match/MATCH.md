# Paper/report match of this deposit

- Paper: Mauro Victorio (first author) (2025). Wearable Wireless Functional Near-Infrared Spectroscopy System for Cognitive Activity Monitoring. Biosensors. https://doi.org/10.3390/bios15020092
- Association: confirmed (data statement: GitHub README of FlexElectronicsLab/fNIRS_rigid-arithmetic-3bank (this release) describes the same rigid 3-bank device, FP1 placement and the tw [...]; N: two groups of 5 participants / deposit 10 sub-* folders; task: three-digit and two-digit additions with rest / deposit TaskName mentalarithmetic, 80 recordings; device: custom wearable wireless fNIRS, 660/840 nm, 3 LED banks, 10 Hz / deposit 10 Hz, 3 x 3 table layout, 3 pairs; authors: Victorio M. et al. (Biosensors 2025), FIU / deposit Authors: FlexElectronicsLab).
- Match made by the facts lane against commit 93e70463cb0631c2be2e3d2e6c5ee7ae7a5a3486; written into the deposit by the paperenrich writer lane (subagent 9150a19c).
- Licence of the copy used: CC-BY.
- Quotes are verbatim from the paper/report; quotes that the privacy screen flags are withheld (source/page kept).
- Verdicts: agree = same value; fill = stated by the paper/report, missing in the deposit; disagree = different value (the data are kept; see README Known issues).

| fact | deposit value | paper value | verdict | quote | source/page |
| --- | --- | --- | --- | --- | --- |
| device.make | not stated | custom (lab-built wearable wireless fNIRS device) | fill | "This dataset was collected using a custom miniaturized rigid device with 3 sets of optodes" | doi:10.3390/bios15020092, record > GitHub README, paragraph 1 |
| device.wavelengths_nm | not stated | 660, 840 | fill | "The calculation of both oxy- and deoxy-hemoglobin changes required readings at two different wavelengths, and the chosen values were 660 nm and 840 nm." | doi:10.3390/bios15020092, 2. Materials and Methods > 2.1. Hardware > 2.1.1. LED Characterization, paragraph 10 |
| device.sampling_rate_hz | 10 | 10 | agree | "All measurements were collected at 10 Hz." | doi:10.3390/bios15020092, 2. Materials and Methods > 2.3. Human Subject Testing, paragraph 20 |
| placement.n_sources | 3 | 3 | agree (note: three LED banks (660 + 840 nm LED in each)) | "LEDs were arranged in three banks at 20.2 mm, 17.7 mm, and 15.2 mm source–detector distances" | doi:10.3390/bios15020092, 2. Materials and Methods > 2.1. Hardware, paragraph 7 |
| placement.n_channels | 3 | 3 | agree | "There were no substantial differences between the three channels." | doi:10.3390/bios15020092, 3. Results > 3.1. Device Validation Studies, paragraph 24 |
| placement.sd_distance_mm | not stated | 20.2, 17.7, 15.2 | fill (note: the release README rounds these to 20, 17.5 and 15 mm) | "LEDs were arranged in three banks at 20.2 mm, 17.7 mm, and 15.2 mm source–detector distances" | doi:10.3390/bios15020092, 2. Materials and Methods > 2.1. Hardware, paragraph 7 |
| placement.holder | not stated | custom miniaturized rigid circuit-board probe | fill | "This dataset was collected using a custom miniaturized rigid device with 3 sets of optodes" | doi:10.3390/bios15020092, record > GitHub README, paragraph 1 |
| placement.anchors_10_20 | not stated | Fp1 | fill | "participants were asked to perform arithmetic calculations with our device placed on the FP1 region" | doi:10.3390/bios15020092, 3. Results > 3.2. Real-Time Assessment of Cognitive Activity in Group 1, paragraph 25 |
| placement.regions | not stated | prefrontal cortex | fill | "a custom miniaturized rigid device with 3 sets of optodes placed on the prefrontal cortex (e.g., FP1)" | doi:10.3390/bios15020092, record > GitHub README, paragraph 1 |
| participants.n | 10 | 10 | agree (note: two groups of 5 with different rest protocols) | "The dataset includes data from 10-participants. \|\| The second group of 5 participants had 20 min of rest before and 30 min of rest after the arithmetic tasks" | doi:10.3390/bios15020092, record > GitHub README ; 2. Materials and Methods > 2.3. Human Subject Testing, paragraph 2 |
| ethics (committee; protocol) | n/a | Institutional Review Board of Florida International University; FIU 22-0506 | stated | "approved by the Institutional Review Board of Florida International University (FIU 22-0506)" | doi:10.3390/bios15020092, back > Institutional Review Board Statement, paragraph 38 |
| ethics (consent) | n/a | written informed consent | stated | "Subjects gave written informed consent before participating in the study." | doi:10.3390/bios15020092, back > Institutional Review Board Statement, paragraph 38 |

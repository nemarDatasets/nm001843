[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001843-blue)](https://doi.org/10.82901/nemar.nm001843)

# Data for Petrichella, S, Johnson, N, He, B. The Influence of Corticospinal Activity on TMS-Evoked Activity and Connectivity in Healthy Subjects: A TMS-EEG Study PLOS ONE 2017

BIDS derivative of figshare:4757842 – TMS-evoked EEG dataset from Petrichella et al. 2017 (PLOS ONE).

## Dataset
- 11 healthy subjects, TMS at left and right primary motor cortex hotspot (0.2 Hz, 2 blocks of 100 trials per hotspot), threshold stimulation, EMG-based division into MEP (>=50uV) vs No-MEP.
- 64-channel TMS-compatible EEG caps (10-20 system: Fp1, Fp2, F3, F4, C3, C4, P3, P4, O1, O2, F7, F8, T7, T8, P7, P8, Fz, Cz, Pz, Iz, FC1, FC2, CP1, CP2, FC5, FC6, CP5, CP6, TP9, TP10, FT9, FT10, F1, F2, C1, C2, P1, P2, AF3, AF4, FC3, FC4, CP3, CP4, PO3, PO4, F5, F6, C5, C6, P5, P6, AF7, AF8, FT7, FT8, TP7, TP8, PO7, PO8, Fpz, CPz, Poz, Oz), ground AFz, reference FCz, online 0.1-500Hz bandpass, 5kHz sampling.
- Preprocessing by authors: visual trial rejection, segmentation 3s (-1 to 2s), stimulus artifact excluded, low-pass 80Hz, notch 60Hz, downsampled to 500Hz, baseline corrected (100ms prestimulus), average per condition, automatic rejection thresholds.
- This BIDS conversion contains the published averaged TEPs: 4 conditions x 11 subjects = 44 recordings, each 64 channels x 1500 timepoints (3s at 500Hz, -1 to 2s).
- Original MAT files contain NaN for rejected channels/subjects; these were replaced with 0 uV for BDF encoding and marked as bad in channels.tsv when all samples NaN.

## BIDS organization
- `sub-01` .. `sub-11`, task-tms, acq-LM1MEP / LM1NoMEP / RM1MEP / RM1NoMEP, datatype eeg, format BDF.
- Channels.tsv lists the 64 EEG channels, sampling_frequency 500Hz, status good/bad based on NaN presence.
- participants.tsv lists 11 participants.

## Source
- Figshare DOI: 10.6084/m9.figshare.4757842.v1 (files: EEG_MEP_Left_M1_11_Subjs.mat etc., README-3-2017.txt)
- Original paper: Petrichella et al. 2017 PLOS ONE, doi:10.1371/journal.pone.0174879
- Licence CC-BY-4.0
- Ethics: the original study was "The study was specifically approved by the Institutional Review Board of the University of Minnesota. All participants were recruited between May 2013 and March 2015 and provided written informed consent prior to participation." (Petrichella et al., PLOS ONE 2017, doi:10.1371/journal.pone.0174879). The same text is in `dataset_description.json` as `EthicsApprovals`.

## Events
- No `*_events.tsv` tables are included. Each recording is one trial-averaged, time-locked TEP (`TaskDescription` in `*_eeg.json`): the epoch runs -1 to 2 s around the TMS pulse, so time 0 in each file is the pulse. Trial-level event timing is not included.

## Counts
- 11 subjects, 0 sessions, 44 BDF recordings (4 acq per subject), 64 EEG channels per recording, 500 Hz sampling rate.

## Directory layout
- `CHANGES`, `LICENSE`, `README.md`, `dataset_description.json`, `participants.json`, `participants.tsv`
- `derivatives/neuralreport/` (`README.md`, `dataset_description.json`, `report.html`, `summary.json`)
- `sub-01` .. `sub-11`, each with `sub-XX_scans.tsv` and `eeg/` (per recording: `_eeg.bdf`, `_eeg.json`, `_channels.tsv`)

## Conversion
- Verified MATLAB MAT files containing 64 x (11 x 1500) float32 values.
- Each recording 64 EEG channels x 1500 samples @500Hz = 3s.
- Used MNE 1.13, mne_bids write_raw_bids to BDF, anonymized, line_freq 60Hz, physical range auto scaled from cleaned data.


References
----------
Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Höchenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896).https://doi.org/10.21105/joss.01896

Pernet, C. R., Appelhoff, S., Gorgolewski, K. J., Flandin, G., Phillips, C., Delorme, A., Oostenveld, R. (2019). EEG-BIDS, an extension to the brain imaging data structure for electroencephalography. Scientific Data, 6, 103.https://doi.org/10.1038/s41597-019-0104-8


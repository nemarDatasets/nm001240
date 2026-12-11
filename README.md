[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001240-blue)](https://doi.org/10.82901/nemar.nm001240)

# Harnessing New Frontiers in Art Therapy: An Interactive Installation Integrating EEG, VR, and AIGC for the Alleviation of Negative Emotions

## What this dataset is

BIDS (raw) EEG dataset: Harnessing New Frontiers in Art Therapy: An Interactive Installation Integrating EEG, VR, and AIGC for the Alleviation of Negative Emotions. This deposit contains 30 participant(s); 180 EEG recording(s); task(s): post, postdone, pre, predone. Source record: https://www.scidb.cn/detail?dataSetId=3a8d8eed07fc4494ab89d201059314f3.
This set of data is mainly divided into two parts. One part is the data that measured the subjects before and after the experiment using the PANAS scale. The other part is the data that measured the subjects before and after the experiment using the EEG equipment. SPSS was used for data analysis.

This BIDS dataset contains 180 recordings (60 EDF, 120 EEGLAB) from 30 subject labels, 8.1 h of data in total (measured from the file headers).


## Citation and contact

Chenghong, Cen, Kang, Li, Jing, Xu, Guanghui, Huang, Tan, Jiang. "Harnessing New Frontiers in Art Therapy: An Interactive Installation Integrating EEG, VR, and AIGC for the Alleviation of Negative Emotions". https://www.scidb.cn/detail?dataSetId=3a8d8eed07fc4494ab89d201059314f3. This deposit is a BIDS conversion of that release (EEGLAB signals rewritten as float32 BrainVision, see below).

## Source
Upstream record: Harnessing New Frontiers in Art Therapy: An Interactive Installation Integrating EEG, VR, and AIGC for the Alleviation of Negative Emotions, https://doi.org/10.57760/sciencedb.08758 (version 1, CC-BY-4.0), retrieved 2026-12-06.
Associated publication: https://doi.org/10.3389/fpsyg.2025.1665506
Participant count: the upstream record's description states no participant count (its other files or its paper may); the 30 subject labels come from the upstream file and folder names, and no mapping of labels to participants was added or inferred.

## What was converted
- Every EEG/physiological recording in EDF, EEGLAB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.

- The source recordings were EEGLAB `.set` files (120 converted). NEMAR does not distribute MATLAB containers, so each was rewritten as BrainVision (`.vhdr/.vmrk/.eeg`, IEEE float32) with MNE-Python and pybv. Sample values agree with the source to float32 precision (largest relative difference 6.0e-08) and the 0 event markers inside the recorded samples were preserved (60 marker(s) positioned beyond the last recorded sample cannot be stored in BrainVision and are omitted from the `.vmrk`).

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: 120 .set file(s); 8 .(no extension) file(s); 2 .xlsx file(s); 1 .sav file(s); 1 .m file(s). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with signal values preserved (EEGLAB sources to float32 precision). Sidecar sampling frequency: 128.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json (from Chenghong et al., Frontiers in Psychology 2025, doi:10.3389/fpsyg.2025.1665506): Approved by Research Ethics Committee (REC), University of Macau (PMC12702737, doi:10.3389/fpsyg.2025.1665506; written informed consent was waived per institutional and national legislation).

## At a glance

- 30 participant(s); 180 EEG recording(s); task(s): post, postdone, pre, predone; device (sidecar): n/a; sampling 128.0 Hz (signal values preserved, EEGLAB sources to float32 precision; details in Conversion above).

## Ethics

From Chenghong et al. (2025, Frontiers in Psychology, doi:10.3389/fpsyg.2025.1665506): The studies involving humans were approved by Research Ethics Committee (REC), University of Macau. The studies were conducted in accordance with the local legislation and institutional requirements. Written informed consent for participation was not required from the participants or the participants' legal guardians/next of kin in accordance with the national legislation and the institutional requirements.

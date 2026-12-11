[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001365-blue)](https://doi.org/10.82901/nemar.nm001365)

# A dataset of EEG and ECG recordings from infancy to adolescence at the onset of NREM sleep (Helsinki Kids 1K - HK1K).

## What this dataset is

EEG and ECG recordings from 1031 distinct recordings (the upstream archive holds 1032 files, one of which is a byte-identical copy of another; see "Duplicate upstream file" below), each a single excerpt of about 15 minutes around the onset of N2 (NREM) sleep, from infancy to adolescence (the paper reports an age range of 2 months to 16 years). All children had a normal clinical EEG report and typical neurodevelopment confirmed by medical-record review over the four years following the recording. The recordings were made clinically at Helsinki University Central Hospital between 2011 and 2016 and are deposited here as one BIDS EEG dataset (`DatasetType`: `raw`).

This BIDS dataset contains 1031 recordings (1031 EDF) from 1031 subject labels (`sub-0001` to `sub-1032`; label `sub-0805` is intentionally unused, see below), 257.2 h of data in total (measured from the file headers; individual files last about 10 to 16 minutes around the 15-minute definition below). There are no session or run entities: each subject contributes exactly one recording.


## Citation and contact

Nathan J. Stevenson, Kartik K. Iyer, James A. Roberts, Eero Ahtola, Leena Lauronen, Sampsa Vanhatalo. "A dataset of EEG and ECG recordings from infancy to adolescence at the onset of NREM sleep (Helsinki Kids 1K - HK1K).". https://doi.org/10.5281/zenodo.17138539. This deposit is a BIDS conversion of that release preserving all 16-bit EDF signal samples.

## Source

Upstream record: A dataset of EEG and ECG recordings from infancy to adolescence at the onset of NREM sleep (Helsinki Kids 1K - HK1K)., https://doi.org/10.5281/zenodo.17138539 (CC-BY-4.0), retrieved 2026-12-08. This DOI is the converted Zenodo version (record 17138539); the concept DOI is not cited as the source.
Associated publication: https://doi.org/10.1038/s41597-026-07356-3 (Scientific Data data descriptor for this release).

The Zenodo record lists QIMR Berghofer Medical Research Institute and Helsinki University Hospital as its creators (organisations), in that order. The `Authors` field of this deposit lists those two record creators in record order. The six authors of the associated publication are the article authors and are named in the Citation and contact section above. Cite the upstream release and the publication above.

## What was converted

- Every distinct recording in the upstream archive `edf_files.zip` was converted: the archive holds 1032 EDF files, of which 1031 are distinct recordings; these 1031 became 1031 BIDS recordings, one per distinct upstream file. The 1032nd upstream file is a byte-identical duplicate of one of them (see "Duplicate upstream file") and was not converted a second time.
- Upstream file names are random codes that carry no subject or task label. Subject labels (`sub-0001` to `sub-1032`, with `sub-0805` unused) were assigned file by file from the upstream codex `anon_codex_age_sex.csv`, which aligns one row with each EDF filename, in sorted filename order; the filename-to-label map is held by the builder and is not part of this deposit. The paper reports 1032 recordings from 1032 subjects; in the deposited archive the 1032 files contain 1031 distinct recordings (one duplicated pair, below), so each remaining label is one distinct recording and no recording appears twice in this deposit.
- Task key: `sleeponset` is the onset of N2 sleep. Each recording is the 15-minute segment the paper extracted from a longer clinical recording, spanning 5 minutes before to 10 minutes after N2 onset, with onset defined by the first occurrence of sleep spindles or K-complexes in the EEG according to AASM guidelines. The same definition applies to every recording, so a single task label is used and no run ordering is stated or implied.
- Each BIDS recording holds 19 EEG channels (Fp1, Fp2, F7, F3, Fz, F4, F8, T3, C3, Cz, C4, T4, T5, P3, Pz, P4, T6, O1, O2, as labelled in the files) and one ECG channel (labelled `EKG` in the files), all sampled at 250 Hz in microvolts, as the `channels.tsv` files show. The paper describes the acquisition (Waveguard cap, NicoletOne system, 19 standard 10-20 EEG electrodes plus a chest ECG channel at 250 Hz) and states that the deposited signals are in a referential montage; it notes that the reference location varies in practice and can be recognised as the channel with essentially zero EEG amplitude. No other reference is claimed here.
- EDF signal samples are copied without filtering, resampling or channel removal; only header date, patient and recording fields were anonymised. The deposited sampling rate equals the acquisition rate (250 Hz). The segment extraction and the exclusion of further polygraphic channels were done upstream, before deposit: respiratory effort, EMG and eye-movement channels that could be present in the clinical recordings are not in the upstream EDF files and therefore not here. No ECG-quality exclusion was applied upstream or here.

## What was left out

- The upstream codex file `anon_codex_age_sex.csv` is not deposited as a file. Its filenames defined the subject map above; its quantized age and sex columns were not carried into this deposit, so `participants.tsv` lists the subject labels only.
- Nothing else in the upstream record was omitted: the archive holds only the 1032 EDF files, and every distinct recording among them was converted (the second copy of the one duplicated pair was omitted). The upstream cohort flow is stated in the paper for context: 1056 clinical recordings were screened and 24 were removed upstream because of runs of zeros from impedance checks or acquisition changes, leaving the 1032 recordings in the release.

## Duplicate upstream file

- Verified against the exact upstream release (Zenodo record 17138539, `edf_files.zip` and `anon_codex_age_sex.csv`): the archive contains 1032 EDF files with 1032 distinct file names and 1032 codex rows, but two of those files have identical size and identical CRC-32 in the ZIP directory, and after conversion they produced the same recording checksum (1032 EDF paths, 1031 distinct checksums). The two codex rows carry the same quantized age and sex. This is therefore an upstream duplication (the same recording deposited under two anonymous file codes), not a conversion or subject-mapping error.
- Because one recording must not be listed as two subjects, only the first of the two files in sorted upstream filename order was converted (it keeps its sorted-order label); the second copy was left out, so label `sub-0805` is unused and the deposit has 1031 subjects, 1031 recordings and 257.2 h (measured from the file headers). The paper's count of 1032 recordings from 1032 subjects is quoted as upstream context only. No participant-level values are reproduced here.

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control summary (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation under the same CC-BY-4.0 licence; it is not part of the upstream Zenodo archive.

## Licence and ethics

Licence: CC-BY-4.0, as stated by the upstream record (the `License` field, this statement and the upstream rights agree).

Ethics approval recorded in `dataset_description.json` (verbatim from the associated publication):

> Data collection was approved by the Institutional Research Review Board at Helsinki and the New Children’s Hospital (HUS/244/2021), including waiver of consent due to secondary use (science) of retrospectively collected data that was initially collected as standard of care.

## Licence and ethics status (2026-12-08)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Data collection was approved by the Institutional Research Review Board at Helsinki and the New Children’s Hospital (HUS/244/2021), including waiver of consent due to secondary use (science) of retrospectively collected data that was initially collected as standard of care.

## At a glance

- 1031 participant(s); 1031 EEG recording(s); task(s): sleeponset; device (sidecar): n/a; sampling 250.0 Hz.

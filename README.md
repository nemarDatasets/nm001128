[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001128-blue)](https://doi.org/10.82901/nemar.nm001128)

# Parietal but not temporoparietal alpha-tACS modulates endogenous visuospatial attention

## What this dataset is

BIDS (raw) EEG dataset: Parietal but not temporoparietal alpha-tACS modulates endogenous visuospatial attention. This deposit contains 25 participant(s); 346 EEG recording(s); task(s): 1, li1, li1post, li1pre, li1task, li2post, li2pre, li2task, li3post, li3pre, li3task, li4post, li4pre, li4task, li5, li5post, li5pre, li5task, lt1, lt1post, lt1pre, lt1task, lt2, lt2post, lt2pre, lt2task, lt3post, lt3pre, lt3task, lt4post, lt4pre, lt4task, lt5post, lt5pre, lt5task, ri1, ri1post, ri1pre, ri1task, ri2post, ri2pre, ri2task, ri3, ri3post, ri3pre, ri3task, ri4post, ri4pre, ri4task, ri5post, ri5pre, ri5task, rt1, rt1post, rt1pre, rt1task, rt2, rt2post, rt2pre, rt2task, rt3post, rt3pre, rt3task, rt4, rt4post, rt4pre, rt4task, rt5post, rt5pre, rt5task. Source record: https://dataverse.nl/citation?persistentId=doi:10.34894/OUVYI5.
Recent research showed that dorsal parietal transcranial alternating current stimulation (tACS) at alpha frequency modulates the spatial attentional bias in an endogenous but not in an exogenous visuospatial attention task. Here, we tested whether this dissociation relates to the proposed differential role of the dorsal attention network (DAN) and ventral attention network (VAN) in endogenous and exogenous attention processes respectively. To that aim, we targeted the left and right dorsal parietal node of the DAN, as well as the left and right ventral temporoparietal node of the VAN using tACS at the individual alpha frequency. Every participant completed all four stimulation conditions and a sham condition in five separate sessions. During tACS, we assessed the behavioral visuospatial attention bias via an endogenous and exogenous visuospatial attention task. Additionally, we measured offline alpha power immediately before and after tACS using electroencephalography (EEG). The behavioral data revealed an effect of tACS on the endogenous but not exogenous attention bias, with a greater leftward bias during left than right hemispheric stimulation. In line with our hypothesis, this 

This BIDS dataset contains 346 recordings (346 BrainVision) from 25 subject labels, 88.6 h of data in total (measured from the file headers).


## Citation and contact

Kemmerer, Selma K., de Graaf, Tom A., Ten Oever, Sanne, Erkens, Mayke, De Weerd, Peter, Sack, Alexander T.. "Parietal but not temporoparietal alpha-tACS modulates endogenous visuospatial attention". https://dataverse.nl/citation?persistentId=doi:10.34894/OUVYI5. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream record: Parietal but not temporoparietal alpha-tACS modulates endogenous visuospatial attention, https://doi.org/10.34894/OUVYI5 (CC0-1.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1016/j.cortex.2022.01.021

## What was converted
- Every EEG/physiological recording in EDF, BDF, BrainVision or WFDB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- BrainVision files (header, marker and data file) are copied unmodified apart from file renaming and the references between the three files; the markers are also listed in `events.tsv`. In 3 header/marker file(s) the upstream data-file reference differed from the file name in letter case only and was corrected.

- The free-text `[Comment]` block of the BrainVision headers (amplifier set-up and impedance table, which the NEMAR identifier screen flags as possible names) was replaced by a one-line note in all 345 headers; channel table, markers and data are unchanged.

- The free-text `[Comment]` block of the BrainVision headers (amplifier set-up and impedance table, which the NEMAR identifier screen flags as possible names) was replaced by a one-line note in all 345 headers; channel table, markers and data are unchanged.

## What was left out
Everything that is not a raw recording: stimulus files, analysis code, derived or preprocessed data, documents, spreadsheets and archives. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC0-1.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: This experiment was carried out in accordance with the Declaration of Helsinki and was approved by the local Ethics Review Committee Psychology and Neuroscience (ERCPN) (ERCPN number: 177).

## At a glance

- 25 participant(s); 346 EEG recording(s); task(s): 1, li1, li1post, li1pre, li1task, li2post, li2pre, li2task, li3post, li3pre, li3task, li4post, li4pre, li4task, li5, li5post, li5pre, li5task, lt1, lt1post, lt1pre, lt1task, lt2, lt2post, lt2pre, lt2task, lt3post, lt3pre, lt3task, lt4post, lt4pre, lt4task, lt5post, lt5pre, lt5task, ri1, ri1post, ri1pre, ri1task, ri2post, ri2pre, ri2task, ri3, ri3post, ri3pre, ri3task, ri4post, ri4pre, ri4task, ri5post, ri5pre, ri5task, rt1, rt1post, rt1pre, rt1task, rt2, rt2post, rt2pre, rt2task, rt3post, rt3pre, rt3task, rt4, rt4post, rt4pre, rt4task, rt5post, rt5pre, rt5task; device (sidecar): Brain Products; sampling 1000.0 Hz (conversion is signal-identical; details in Conversion above).

---

## Correction for version 1.0.2 — contributor addition (not part of the original text above)

Everything above this section is the README text as published in version 1.0.1. It is kept verbatim in this version, including wording that this correction supersedes. This section was added by the contributors of version 1.0.2; it does not change any line above it. The same corrections are summarised in the `1.0.2` entry of `CHANGES`.

### What version 1.0.2 changes

Version 1.0.2 renames 23 of the 346 recording sets and fixes one marker-file reference. No recording was deleted, no signal file was changed, and the totals are unchanged: 346 BrainVision recordings from 25 participants, 88.6026 h in total (7 channels, 1000 Hz). Each `.eeg` data file is byte-identical to the file of the same recording in the upstream `EEG data.zip` (SHA-256 checked for all 346 recordings, each upstream file matched exactly once), and each renamed set keeps its `.eeg` bytes under its new name. In each of the 23 `scans.tsv` files exactly one row changed: the old `.vhdr` filename was replaced by the new filename of the same recording. The header row and the number of rows in every `scans.tsv` are unchanged, and `participants.tsv` is unchanged (25 rows).

### Rename map: the 23 renamed recordings

Each row gives the stem of the recording in the upstream `EEG data.zip`, its filename in version 1.0.1, and its filename in version 1.0.2. The `.vhdr`, `.vmrk`, `.eeg`, `_eeg.json`, `_channels.tsv` and, where present, `_events.tsv`/`_events.json` files of each set were renamed together, and the `DataFile=`/`MarkerFile=` lines, `TaskName` and the `scans.tsv` entry were updated to the new name. The 22 recordings whose upstream name ends in `_TASK_1` carried the placeholder task label `1` in version 1.0.1; the remaining row (`P1_LI5_1`) had lost the upstream `_1` suffix and gains it back as `run-1`. All other 323 recordings keep their version 1.0.1 names.

| Upstream file stem | Filename in 1.0.1 | Filename in 1.0.2 |
| --- | --- | --- |
| `P1_LI5_1` | `eeg/sub-01_task-li5_eeg.vhdr` | `eeg/sub-01_task-li5_run-1_eeg.vhdr` |
| `P2_LI2_TASK_1` | `eeg/sub-02_task-1_run-1_eeg.vhdr` | `eeg/sub-02_task-li2task_run-1_eeg.vhdr` |
| `P7_LT5_TASK_1` | `eeg/sub-07_task-1_run-1_eeg.vhdr` | `eeg/sub-07_task-lt5task_run-1_eeg.vhdr` |
| `P8_RI4_TASK_1` | `eeg/sub-08_task-1_run-1_eeg.vhdr` | `eeg/sub-08_task-ri4task_run-1_eeg.vhdr` |
| `P9_LT4_TASK_1` | `eeg/sub-09_task-1_run-1_eeg.vhdr` | `eeg/sub-09_task-lt4task_run-1_eeg.vhdr` |
| `P10_RI5_TASK_1` | `eeg/sub-10_task-1_run-1_eeg.vhdr` | `eeg/sub-10_task-ri5task_run-1_eeg.vhdr` |
| `P12_LT3_TASK_1` | `eeg/sub-12_task-1_run-1_eeg.vhdr` | `eeg/sub-12_task-lt3task_run-1_eeg.vhdr` |
| `P13_RT2_TASK_1` | `eeg/sub-13_task-1_run-1_eeg.vhdr` | `eeg/sub-13_task-rt2task_run-1_eeg.vhdr` |
| `P14_LI4_TASK_1` | `eeg/sub-14_task-1_run-1_eeg.vhdr` | `eeg/sub-14_task-li4task_run-1_eeg.vhdr` |
| `P16_RI5_TASK_1` | `eeg/sub-16_task-1_run-1_eeg.vhdr` | `eeg/sub-16_task-ri5task_run-1_eeg.vhdr` |
| `P19_LI4_TASK_1` | `eeg/sub-19_task-1_run-1_eeg.vhdr` | `eeg/sub-19_task-li4task_run-1_eeg.vhdr` |
| `P20_RI1_TASK_1` | `eeg/sub-20_task-1_run-1_eeg.vhdr` | `eeg/sub-20_task-ri1task_run-1_eeg.vhdr` |
| `P21_LT4_TASK_1` | `eeg/sub-21_task-1_run-1_eeg.vhdr` | `eeg/sub-21_task-lt4task_run-1_eeg.vhdr` |
| `P22_RI1_TASK_1` | `eeg/sub-22_task-1_run-1_eeg.vhdr` | `eeg/sub-22_task-ri1task_run-1_eeg.vhdr` |
| `P23_RI4_TASK_1` | `eeg/sub-23_task-1_run-1_eeg.vhdr` | `eeg/sub-23_task-ri4task_run-1_eeg.vhdr` |
| `P24_LI3_TASK_1` | `eeg/sub-24_task-1_run-1_eeg.vhdr` | `eeg/sub-24_task-li3task_run-1_eeg.vhdr` |
| `P25_LI3_TASK_1` | `eeg/sub-25_task-1_run-1_eeg.vhdr` | `eeg/sub-25_task-li3task_run-1_eeg.vhdr` |
| `P26_RT4_TASK_1` | `eeg/sub-26_task-1_run-1_eeg.vhdr` | `eeg/sub-26_task-rt4task_run-1_eeg.vhdr` |
| `P27_LI2_TASK_1` | `eeg/sub-27_task-1_run-1_eeg.vhdr` | `eeg/sub-27_task-li2task_run-1_eeg.vhdr` |
| `P28_LT5_TASK_1` | `eeg/sub-28_task-1_run-1_eeg.vhdr` | `eeg/sub-28_task-lt5task_run-1_eeg.vhdr` |
| `P29_LT1_TASK_1` | `eeg/sub-29_task-1_run-1_eeg.vhdr` | `eeg/sub-29_task-lt1task_run-1_eeg.vhdr` |
| `P31_RI1_TASK_1` | `eeg/sub-31_task-1_run-1_eeg.vhdr` | `eeg/sub-31_task-ri1task_run-1_eeg.vhdr` |
| `P32_LI5_TASK_1` | `eeg/sub-32_task-1_run-1_eeg.vhdr` | `eeg/sub-32_task-li5task_run-1_eeg.vhdr` |

The new label of every recording is derived from its upstream file name `P<n>_<code><k>[_<phase>][_<r>]` and nothing else: `task-<code><k><phase>` is the upstream code lower-cased (for example `P3_LI5_PRE` gives `task-li5pre` and `P3_LI5_TASK` gives `task-li5task`), the code is one of LI, LT, RI, RT followed by a digit 1 to 5, the phase word is PRE, POST or TASK, and a trailing `_1` is kept as the `run-1` entity. This gives 69 task labels. The upstream record does not define the code, the digit, the phase word or the `_1` suffix, and this deposit does not assign any code to a stimulation site or to sham. No `ses-` entity is used. The task lists in the original text above give the version 1.0.1 names, including the placeholder label `1`; in version 1.0.2 that label no longer occurs and the 23 names in the table above replace the corresponding entries. Subject labels are also as upstream: `sub-<nn>` is the participant number in the upstream file names (for example `P7_RT2_PRE` is `sub-07`); upstream numbers run from 1 to 32 and 25 of them have EEG files (1–4, 7–10, 12–14, 16, 19–29, 31 and 32), with one `sub-` label per upstream participant number and no numbers merged, split or renumbered.

### Corrections to statements in the original text above

The following sentences of the original text do not describe the files and are superseded by the statements here. The original lines themselves are left unchanged, as published.

- “BrainVision files … are copied unmodified apart from file renaming and the references between the three files” — the `.vhdr` and `.vmrk` files were changed further: line endings were converted from CRLF to LF in all 692 header and marker files, the free-text `[Comment]` block was emptied, and the date and time in each `New Segment` marker (347 markers in 346 files) was replaced by 1900-01-01 00:00:00 plus the original offset from the first segment of the same file. All other marker lines and the channel table, sampling interval and remaining header lines are unchanged, and the `.eeg` data files are byte-identical to upstream.
- “was replaced by a one-line note in all 345 headers” (stated twice) — the `[Comment]` block was emptied and no replacement text was written. It was emptied in 345 headers; one header (`sub-03_task-lt2_run-1`) has no such block.
- “In 3 header/marker file(s) the upstream data-file reference differed from the file name in letter case only and was corrected” — an audit of all 346 recordings found 345 header/marker references already matching their own file stem. The one exception is the upstream `P7_RT2_PRE.vmrk`, whose `DataFile=` line named `P7_RT2.eeg`, a file that does not exist (not a letter-case difference); version 1.0.1 kept that reference, and version 1.0.2 corrects it so that `sub-07_task-rt2pre_eeg.vmrk` names its own `.eeg` file.
- The upstream description quoted in the original text ends mid-sentence (“In line with our hypothesis, this ”). The sentence continues in the source record; see the upstream record (https://doi.org/10.34894/OUVYI5, version 2.0, published 2022-03-31) for the full text.

For completeness: `events.tsv` and `events.json` exist for 122 recordings (those whose marker file holds markers other than the first one), `scans.tsv` has no acquisition times (`n/a`), and nothing from `EEG data.zip` was left out — all 346 recording sets are present. The upstream files not converted are the two `attention tasks randomization` archives, `Behavioral data.zip`, `metadata.xlsx` and `Syntax_files_analysisDodi.zip`; see the upstream record for them.

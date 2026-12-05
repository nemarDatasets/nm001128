[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001128-blue)](https://doi.org/10.82901/nemar.nm001128)

# Parietal but not temporoparietal alpha-tACS modulates endogenous visuospatial attention

## What this dataset is

BIDS EEG dataset (`DatasetType`: `raw`) converted from the Dataverse.nl record "Parietal but not temporoparietal alpha-tACS modulates endogenous visuospatial attention" (https://doi.org/10.34894/OUVYI5, file `EEG data.zip`, CC0-1.0, retrieved 2026-12-05). The upstream description reads:

> Recent research showed that dorsal parietal transcranial alternating current stimulation (tACS) at alpha frequency modulates the spatial attentional bias in an endogenous but not in an exogenous visuospatial attention task. Here, we tested whether this dissociation relates to the proposed differential role of the dorsal attention network (DAN) and ventral attention network (VAN) in endogenous and exogenous attention processes respectively. To that aim, we targeted the left and right dorsal parietal node of the DAN, as well as the left and right ventral temporoparietal node of the VAN using tACS at the individual alpha frequency. Every participant completed all four stimulation conditions and a sham condition in five separate sessions. During tACS, we assessed the behavioral visuospatial attention bias via an endogenous and exogenous visuospatial attention task. Additionally, we measured offline alpha power immediately before and after tACS using electroencephalography (EEG).

(The upstream abstract continues with the behavioural results; see the source record.)

This tree holds 346 BrainVision recordings (7 channels, 1000 Hz, Brain Products) from 25 participants, 88.6 h in total (88.603 h, computed from the header values: data-file size divided by 7 channels x 2 bytes, times the 1 ms sampling interval).

## Participants and subject labels

`sub-<nn>` is the participant number in the upstream file names (`P<n>_...`, for example `P7_RT2_PRE` is `sub-07`). Upstream numbers run from 1 to 32 and 25 of them have EEG files: 1-4, 7-10, 12-14, 16, 19-29, 31 and 32. There is one `sub-` label per upstream participant number, and no participant numbers were merged, split or renumbered. `participants.tsv` lists the labels only; no age, sex or group information was added.

## Task and run labels

The label of every recording is derived from the upstream file name `P<n>_<code><k>[_<phase>][_<r>]` and nothing else:

- `task-<code><k><phase>` is the upstream code lower-cased, for example `P3_LI5_PRE` gives `task-li5pre`, `P3_LI5_TASK` gives `task-li5task`, and a name without a phase word such as `P1_LI1` gives `task-li1`. The code is one of LI, LT, RI, RT, followed by a digit 1 to 5; the phase word is PRE, POST or TASK. This gives 69 task labels. The upstream record does not define the code, the digit or the phase word (not in its description and not in the headings of its `metadata.xlsx` tables); its description mentions the four stimulation sites (left and right parietal, left and right temporoparietal), a sham condition, five sessions per participant and EEG before and after stimulation. Every participant has the digits 1 to 5 once each, and one of the four codes appears twice for each participant. This deposit does not assign any code to a stimulation site or to sham.
- A trailing `_1` in the upstream name is kept as the `run-1` entity. It occurs in 69 recordings (25 participants have exactly one affected session, covering its pre, task and post recordings, or its single recording), and never alongside a recording of the same session without the suffix. Upstream does not say what the `_1` means; it is not interpreted here.
- Recording phases are exactly as upstream has them: 110 sessions have PRE, TASK and POST recordings, 14 sessions (of participants 1-4 and 7-10) have a single recording without a phase word, and 1 session (`sub-12`, code LI2) has PRE and POST only.
- No `ses-` entity is used; the session digit is part of the task label.

## What was changed relative to the upstream files

- Files were renamed to BIDS names. The EEG data files (`.eeg`) are byte-identical to the upstream files (checked by SHA-256 against the original download).
- In every `.vhdr` and `.vmrk` the `DataFile=` and `MarkerFile=` lines point to the renamed files, and line endings were converted from CRLF to LF. In the upstream `P7_RT2_PRE.vmrk` the `DataFile=` line named `P7_RT2.eeg`, a file that does not exist; it now names the matching `.eeg`.
- The free-text `[Comment]` block of the `.vhdr` files (amplifier set-up, impedance table, serial numbers, time of day) was emptied in 345 headers; no replacement text was written. One header (`sub-03_task-lt2_run-1`) has no such block. Channel table, sampling interval and all other header lines are unchanged.
- The date and time stored in each `New Segment` marker of every `.vmrk` (347 markers in 346 files) was replaced by 1900-01-01 00:00:00 plus the original time offset from the first segment of the same file, so original recording dates are not present while the spacing between segments is kept. All other markers are unchanged.
- `events.tsv` and `events.json` exist for 122 recordings (those whose marker file holds markers other than the first one). `scans.tsv` has no acquisition times (`n/a`).

## What was left out

The other files of the upstream record: the two `attention tasks randomization` archives, `Behavioral data.zip`, `metadata.xlsx` and `Syntax_files_analysisDodi.zip`. See the upstream record for them. Nothing from `EEG data.zip` was left out: all 346 recording sets are present.

## Citation and source

Kemmerer, Selma K., de Graaf, Tom A., Ten Oever, Sanne, Erkens, Mayke, De Weerd, Peter, Sack, Alexander T. "Parietal but not temporoparietal alpha-tACS modulates endogenous visuospatial attention". https://doi.org/10.34894/OUVYI5 (version 2.0, published 2022-03-31).

Associated publication: Kemmerer SK, de Graaf TA, Ten Oever S, Erkens M, De Weerd P, Sack AT (2022). Parietal but not temporoparietal alpha-tACS modulates endogenous visuospatial attention. Cortex. https://doi.org/10.1016/j.cortex.2022.01.021

## Licence and ethics

- Licence: CC0-1.0, as stated by the source record.
- Ethics approval as recorded in `dataset_description.json`: "This experiment was carried out in accordance with the Declaration of Helsinki and was approved by the local Ethics Review Committee Psychology and Neuroscience (ERCPN) (ERCPN number: 177)."

## Version history

See `CHANGES`.

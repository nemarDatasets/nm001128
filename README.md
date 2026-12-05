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

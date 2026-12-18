[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001670-blue)](https://doi.org/10.82901/nemar.nm001670)

# Ensemble Empirical Mode Decomposition Analysis of EEG Data collected during a Contour Integration Task

This is a derivative EEG conversion of the cleaned recordings in version 7.5 of the Harvard Dataverse record “Ensemble Empirical Mode Decomposition Analysis of EEG Data collected during a Contour Integration Task.”

## Source, licence, paper, and ethics

The immutable source selection is Harvard Dataverse dataset DOI 10.7910/DVN/28432, version 7.5, released under CC0 1.0. The record directly links the paper DOI 10.1371/journal.pone.0119489. The record creators, in source order, are Karema Al-Subari, Saad Al-Baddai, Anna Maria Tomé, Gregor Volberg, Rainer Hammwöhner, and Elmar Lang.

The linked paper states exactly: “This study also was approved by the local ethics committee (study number 10-101-0035).”

## Conversion scope

All 18 participant archives in source version 7.5 were downloaded and recursively unpacked. Each archive contains cleaned EEGLAB data. Seventeen archives contain one `.set/.fdt` pair. The subject-9 archive contains two different processed alternatives of the same-duration acquisition with identical events; this conversion retains `ma_m_20_r_pre_cln_ccb_icap_corr.set/.fdt`, which is explicitly marked corrected upstream, and omits `ma_m_20_r_cln_ccb_ica_int.set/.fdt` to avoid duplicating one acquisition. Source archives and native EEGLAB files were excluded from the BIDS tree.

The tree contains one derivative recording for each of 18 people. BIDS subject numbers preserve the numeric source archive labels. Each recording has 62 EEG channels, one EOG channel, and one ECG channel. The paper describes a 64-channel BrainAmp MR plus system with 62 scalp electrodes plus EOG and ECG. It reports acquisition at 5,000 Hz with a 0.1–100 Hz acquisition passband and a 50 Hz notch filter. The deposited cleaned signals are sampled at 500 Hz. The paper later describes average referencing over 32 electrodes despite the 62 scalp EEG channels present in every released file; this conversion preserves all released channels and does not attempt to resolve that source discrepancy.

## Upstream processing and conversion

These are not raw acquisitions. The source README and linked paper report removal of MR-gradient and cardioballistic artifacts, downsampling to 500 Hz, cleaning of blink, eye-movement, and muscle artifacts, extended-INFOMAX ICA, removal of artifact-related components, and back-projection. This conversion changes the storage format from EEGLAB to BrainVision, corrects the EOG and ECG channel types, removes source filenames, and performs no additional filtering, resampling, re-referencing, interpolation, epoching, or artifact rejection.

## Task and event labels

`task-contourintegration` names the contour-integration task described by the record and paper. Experimental source event labels are retained in `events.tsv`. The source README documents `T` as target/contour, `D` as distractor/non-contour, and numbers 1–6 as the participant’s certainty response from “sure contour” to “sure non-contour.” T1–T3 are hits, T4–T6 misses, D1–D3 false alarms, and D4–D6 correct rejections. Other source labels are retained with the description “Raw source event label; meaning not documented upstream.” The very numerous `qrs` cardiac-peak processing annotations were omitted from the event tables and BrainVision marker files because they are preprocessing annotations rather than experimental events; no signal samples were changed. No HED meaning is inferred.

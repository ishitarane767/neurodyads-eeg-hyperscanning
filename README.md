# NeuroDyads — Brain-to-Brain EEG Embeddings with CEBRA

> Preprocessing and contrastive embedding of simultaneously recorded speaker–listener EEG (hyperscanning) to study inter-brain coordination during conversation.

## Overview
The NeuroDyads project studies how two brains coordinate during natural conversation. This repository contains my end-to-end analysis of one conversational dyad. Raw EEG from both participants is cleaned, segmented into a positive- and a negative-affect conversation, and embedded jointly with **CEBRA**. The goal is to test whether the learned structure reflects genuine *inter-brain* temporal coordination.

## Context & attribution
- Work for the [ML4SCI NeuroDyads](https://github.com/ML4SCI/NeuroDyads) project, carried out in connection with Google Summer of Code 2026.
- `docs/task_specification.pdf` is the pre-task specification written by the NeuroDyads project mentors, included for context.
- The EEG recordings were provided by the NeuroDyads project and are republished here with the organisers' permission.
- Methods used: CEBRA (Schneider et al., *Nature* 2023) and MNE-Python.
- All analysis code, interpretation and write-up in the notebook are my own.

## Data
`data/Speaker.edf` and `data/Listener.edf` hold one dyad recorded simultaneously on 64-channel EGI HydroCel nets (0.1–45 Hz, 250 Hz). Each file has three `DIN1` markers, and channel 65 is the vertex reference. The headers are de-identified.

## Method
1. **Segmentation:** DIN1 #1→#2 is the positive-affect conversation and DIN1 #3→end the negative-affect one. The speaker/listener marker mismatch is handled explicitly.
2. **Reference removal:** drop `VREF` (channel 65).
3. **Montage:** rename channels to the EGI convention and apply `GSN-HydroCel-64_1.0`.
4. **Filtering:** 1–40 Hz band-pass, with the choice justified in the notebook.
5. **Re-referencing:** common average reference.
6. **Bad channels:** marked by visual inspection, then repaired with spherical-spline interpolation.
7. **ICA:** blink and muscle components removed, with the reasoning documented per component. Power spectra are compared before and after ICA.
8. **Joint embedding:** speaker and listener EEG are concatenated into a T × 128 matrix and z-normalised per channel. CEBRA (`offset10-model`, 3-D output) is trained with affect labels.
9. **Controls:** independent speaker/listener time shuffle, label shuffle, speaker-only shuffle and listener-only shuffle.
10. **Evaluation:** KNN decoding and balanced accuracy, followed by an interpretation of the embedding geometry and a reflection.

## Results
From the notebook output:

| Condition | KNN accuracy | Balanced accuracy |
|---|---|---|
| Main model | **0.9991** | **0.9990** |
| Shuffled control | 0.5070 | 0.6530 |

Breaking the temporal alignment between the two brains destroys decoding. This suggests the embedding relies on inter-brain coordination rather than on each brain's activity alone.

## Broader project work
Beyond this analysis, my involvement in the NeuroDyads project covered scaling the CEBRA pipeline from 8 to 40+ dyads (memory-mapped processing, aligned artifact rejection), cross-entropy validation to compare embedding stability across labelling schemes and AQ-based neurotype splits, and electrode-permutation importance with frequency-band ablation. That code is not included in this repository.

## Repository structure
```
data/
  Listener.edf
  Speaker.edf
docs/
  task_specification.pdf
notebooks/
  neurodyads_cebra_pipeline.ipynb
README.md
```

## Getting started
```bash
pip install mne cebra torch scikit-learn matplotlib
jupyter notebook notebooks/neurodyads_cebra_pipeline.ipynb   # reads ../data/*.edf
```

## Limitations & next steps
- Only one dyad and two segments, so affect is confounded with time and recording drift.
- Decoding is evaluated on time-points from the same recording, and neighbouring samples are strongly autocorrelated. Block-wise or cross-dyad validation would be stricter.
- Next: multi-dyad analysis and distribution-level comparison of embeddings across groups.

## Tech stack
Python · MNE-Python · CEBRA · PyTorch · scikit-learn · NumPy/SciPy · Matplotlib

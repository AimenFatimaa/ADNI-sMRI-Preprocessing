# ADNI Structural MRI Preprocessing

## Overview

This repository presents a structural Magnetic Resonance Imaging (sMRI) preprocessing pipeline developed for Alzheimer's disease classification research using T1-weighted MRI scans obtained from the Alzheimer's Disease Neuroimaging Initiative (ADNI).

A unified preprocessing workflow was implemented and applied to four diagnostic groups:

- **Cognitively Normal (CN)**
- **Alzheimer's Disease (AD)**
- **Stable Mild Cognitive Impairment (sMCI)**
- **Progressive Mild Cognitive Impairment (pMCI)**

The primary objective was to prepare structurally consistent MRI volumes for subsequent regional feature extraction and deep learning-based Alzheimer's disease classification.

## Research Objective

Structural MRI scans may exhibit variations in spatial orientation, alignment, brain coverage, and non-brain tissue. These variations can affect the consistency of subsequent image analysis and feature extraction.

This project implements a common preprocessing pipeline across all four diagnostic groups to establish a consistent input representation for downstream Alzheimer's disease classification experiments.

## Dataset Description

The MRI scans were obtained from the **Alzheimer's Disease Neuroimaging Initiative (ADNI)**.

The dataset consists of four diagnostic categories:

| Diagnostic Group | Description | Number of Scans |
|---|---|---:|
| CN | Cognitively Normal | 451 |
| AD | Alzheimer's Disease | 397 |
| sMCI | Stable Mild Cognitive Impairment | 474 |
| pMCI | Progressive Mild Cognitive Impairment | 360 |
| **Total** | | **1,682** |

*Note: Counts should be verified against the final preprocessing dataset. Scan counts do not necessarily represent unique participants.*

### Diagnostic Group Definitions

- **CN:** Individuals classified as cognitively normal.
- **AD:** Individuals diagnosed with Alzheimer's disease.
- **sMCI:** Individuals with mild cognitive impairment who remain stable during the defined follow-up period.
- **pMCI:** Individuals with mild cognitive impairment who progress to Alzheimer's disease during the defined follow-up period.

## Preprocessing Pipeline

A unified preprocessing workflow was implemented and applied consistently to all four diagnostic groups. The same processing procedure was maintained across the groups to ensure methodological consistency.

The overall preprocessing workflow is illustrated below.

![Preprocessing Pipeline](figures/Preprocessing_pipeline.png)

### Preprocessing Implementation

The preprocessing pipeline was implemented using Python and medical image processing libraries.

The notebook contains the implementation of the common preprocessing procedure, including the loading of input MRI volumes, the preprocessing operations, and the generation of processed outputs.

The exact operations performed are documented in the accompanying notebook.

## Preprocessed MRI Examples

Representative preprocessed structural MRI scans from the four diagnostic groups are presented below.

### 1. Cognitively Normal (CN)

![CN Preprocessed MRI](figures/CN_Preprocessed.png)

### 2. Alzheimer's Disease (AD)

![AD Preprocessed MRI](Figures/AD_Preprocessed.png)

### 3. Stable Mild Cognitive Impairment (sMCI)

![sMCI Preprocessed MRI](figures/sMCI_Preprocessed.png)

### 4. Progressive Mild Cognitive Impairment (pMCI)

![pMCI Preprocessed MRI](figures/pMCI_Preprocessed.png)

These examples illustrate the output of the common preprocessing workflow across the four diagnostic categories.

## Repository Structure

```text
ADNI-sMRI-Preprocessing/
│
├── README.md
│
├── notebooks/
│   └── ADNI_sMRI_Preprocessing.ipynb
│
├── figures/
│   ├── preprocessing_pipeline.png
│   ├── CN_preprocessed.png
│   ├── AD_preprocessed.png
│   ├── sMCI_preprocessed.png
│   └── pMCI_preprocessed.png
│
├── requirements.txt
│
└── .gitignore
```

## Implementation

The preprocessing pipeline is implemented in a Jupyter Notebook using Python on Kaggle(NVIDIATeslaP100,16GBVRAM)
+PyTorch

The notebook includes:

- Loading of T1-weighted structural MRI volumes.
- Application of the common preprocessing workflow.
- Processing of all four diagnostic groups.
- Generation and saving of preprocessed MRI volumes.

**Notebook:** `notebooks/ADNI_sMRI_Preprocessing.ipynb`


## Data Availability

The ADNI dataset is subject to data access, usage, and redistribution restrictions. Therefore, raw and processed participant-level MRI volumes are not included in this repository.

Researchers interested in reproducing the preprocessing workflow must obtain the dataset through the official ADNI data access procedure and comply with the applicable data-use agreements.

**ADNI Website:** https://adni.loni.usc.edu/

## References

1. Alzheimer's Disease Neuroimaging Initiative (ADNI). https://adni.loni.usc.edu/

2. Jack, C. R., et al. (2008). The Alzheimer's Disease Neuroimaging Initiative (ADNI): MRI methods. *Journal of Magnetic Resonance Imaging*.

3.  Isensee, F.; Schell, M.; Pflueger, I.; Brugnara, G.; Bonekamp, D.; Neuberger, U.; Wick, A.; Schlemmer, H.P.; Heiland, S.; Wick, W.; et al. Automated brain extraction of multisequence MRI using artificial neural networks. Human brain mapping 2019, 749
40, 4952–4964.
## Disclaimer

This repository is intended for academic and research purposes. The preprocessing pipeline is not intended for clinical diagnosis or medical decision-making.

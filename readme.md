# Carotid Artery Atherosclerosis Dataset (Multimodal)

## Overview

This dataset contains synthetic clinical and imaging data designed for developing and validating **Multimodal Deep Learning** models for the diagnosis and risk stratification of carotid artery atherosclerosis.

## Dataset Characteristics

The dataset is engineered with **biologically-constrained logic**, ensuring realistic correlations between blood biomarkers and ultrasonic imaging features, which is essential for training robust clinical AI models.

### 1. Tabular Data (carotid_gold_ratio_300cases.csv)

Each row represents a unique patient with the following features:

* **Demographics:** Age, Sex.
* **Lipid Profile (mg/dL):** LDL-C, ApoB, Lp(a), Triglyceride, Total Cholesterol, Non-HDL.
* **Clinical Markers:** IMT (Intima-Media Thickness) measured in mm.
* **Target Label:** Plaque_present (0: Control, 1: Atherosclerotic plaque detected).
* **Risk Stratification:** Baseline_Risk_Score and Baseline_Risk_Category (calculated based on ESC/EAS guidelines).

### 2. Imaging Data (/CAROTID_IMAGES)

* **Control Subjects (100):** Each includes 1 standard IMT measurement image.
* **Target Patients (200):** Each includes 5 images (1 IMT measurement + 4 high-resolution carotid artery cross-sections).
* **Logic Correlation:** Plaque echogenicity (Low, Intermediate, High) is programmatically linked to Lp(a) levels, simulating high-risk lipid burden.

## Usage for Deep Learning

This dataset is optimized for a two-branch Multimodal Fusion Architecture:

1. **Branch 1 (CNN):** Processes carotid images for plaque segmentation and echogenicity classification.
2. **Branch 2 (MLP):** Processes clinical tabular data for risk calculation.
3. **Fusion Layer:** Combines both branches to overcome the "Discordance" limitation inherent in traditional lipid screening.
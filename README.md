# Hippocampus Segmentation in Brain MRI using U-Net

An end-to-end deep learning pipeline for automated hippocampus segmentation from 3D brain MRI scans. The project implements a U-Net architecture to identify hippocampal structures, estimate their volume, and simulate integration into a clinical imaging workflow for Alzheimer's disease assessment.

---

## Project Overview

This project demonstrates a complete medical imaging pipeline consisting of:

- MRI data preprocessing and quality analysis
- Semantic segmentation using a U-Net architecture
- Model training and evaluation
- Clinical deployment simulation using DICOM/PACS workflow

The objective is to automate hippocampal volume estimation, a clinically relevant biomarker for monitoring Alzheimer's disease progression.


![alt text](image.png)

![alt text](image-2.png)
---

## Project Pipeline

```text
MRI Dataset
     │
     ▼
Data Cleaning & Preprocessing
     │
     ▼
Exploratory Data Analysis
     │
     ▼
Train / Validation Split
     │
     ▼
U-Net Segmentation Model
     │
     ▼
Model Evaluation
     │
     ▼
Clinical Deployment Simulation
```

---

## Features

- Automated preprocessing of 3D MRI volumes
- Data quality analysis and visualization
- U-Net implementation using PyTorch
- Dice Similarity and Jaccard evaluation metrics
- DICOM report generation
- Simulated PACS integration for automated inference

---

## Results

| Metric | Score |
|---------|------:|
| Dice Similarity Coefficient | **0.906** |
| Jaccard Index | **0.830** |

The model exceeded the target performance requirements for hippocampus segmentation.

![alt text](image-1.png)
---

## Technologies

- Python
- PyTorch
- NumPy
- Scikit-learn
- NiBabel
- TensorBoard
- DICOM
- NIfTI
- Orthanc
- OHIF Viewer

---

## Repository Structure

```
├── Section 1 EDA
│   ├── Data exploration
│   └── Dataset curation
│
├── Section 2 Train_Eval_Model
│   ├── Data preprocessing
│   ├── U-Net implementation
│   ├── Training pipeline
│   └── Model evaluation
│
├── Section 3 Simulate DIMSE
│   ├── DICOM inference
│   ├── PACS simulation
│   └── Report generation
│
├── environment.yml
└── README.md
```

---

## Installation

```bash
git clone https://github.com/GUNNER2K/MRI_segmentation.git
cd MRI_segmentation

conda env create -f environment.yml
conda activate hippo-segmentation
```

Train the model:

```bash
python Section\ 2\ Train_Eval_Model/src/run_ml_pipeline.py
```

---

## Dataset

The project uses a modified version of the **Medical Segmentation Decathlon – Hippocampus** dataset provided through the Udacity AI for Healthcare Nanodegree.

The dataset is **not included** in this repository due to licensing restrictions.

---

## Skills Demonstrated

- Medical Image Analysis
- Deep Learning
- Semantic Segmentation
- U-Net
- Computer Vision
- PyTorch
- MRI Processing
- Model Evaluation
- DICOM Workflow
- Clinical AI Deployment

---

## References

- Ronneberger et al., **U-Net: Convolutional Networks for Biomedical Image Segmentation**, MICCAI 2015.
- Medical Segmentation Decathlon Dataset.